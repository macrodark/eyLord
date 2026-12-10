# eyLord

**eyLord is a real-estate platform for finding a home to rent or buy. Verified providers publish listings, landlords run their rentals, and tenants manage their lease, all in one place.**

eyLord brings six profiles together: visitors and members looking for a home, verified providers (realtors, brokers, landlords, companies and FSBO sellers), professionals invited by the operator, tenants, and the administrator. Before a provider can publish, eyLord checks the provider and each listed property against official state records.

**Status: live at [eylord.com](https://eylord.com).** This repository describes build `958a72a7dea0`, the id that the site's public health endpoint reported when it was written. Public sign-up is limited to invited addresses today. Coverage today: Florida. No user or customer numbers are claimed.

This repository documents the architecture, the verification lifecycle and the security controls. It does not contain the product source.

## Table of contents
- [Profiles](#profiles)
- [Verification against official state records](#verification-against-official-state-records)
- [Rental portal](#rental-portal)
- [Architecture](#architecture)
- [Stack](#stack)
- [Security](#security)
- [What's not in this repo](#whats-not-in-this-repo)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Repository layout](#repository-layout)
- [License](#license)

## Profiles
| Profile | How they get in | What they do |
|---|---|---|
| Visitor | No account | Search listings, send an inquiry, use the contact form |
| Member | Public sign-up (invited addresses today) | Save and like listings, message listing owners, choose once between Member and Provider |
| Verified provider | Approved application, automatic or by the administrator | Publish and pay for listings, packages and boosts; answer inquiries and conversations |
| Invited professional | Administrator invitation, open region only | Own listings; landlords and property managers also run tenants, invitations, repairs, documents and messages |
| Tenant | Created by the administrator or a landlord, or by accepting an invitation | Lease and payment ledger, rent and autopay, receipts, repairs, documents, messages |
| Administrator | Operator account | Review queues and decisions, the operator's own inventory, settings and content |

Details and the full capability matrix: [docs/profiles-and-capabilities.md](docs/profiles-and-capabilities.md).

![Profiles and capabilities](docs/architecture/diagrams/04-profiles-and-capabilities.svg)

## Verification against official state records
- **Two levels:** the provider account, and every property the provider lists.
- **Automatic first, a person when unclear:** a clean match against official records clears the provider in the same request. Anything else goes to the administrator's review queue. No source failure approves anything.
- **One property, one active claim:** a property already claimed by another provider cannot be submitted again (409).
- **License status follows the registry:** a license reported as not active suspends the account and hides its listings. When the license is active again, the account and its paid listings are restored automatically.
- **Private proofs:** proofs are kept in private storage, government ID proofs are deleted at the decision, and the verification log stores no personal data.
- **Extensible by design; today it covers Florida.** The region gate and the verification lifecycle are generic. The record adapters are Florida-specific today.

![Provider verification, animated](docs/architecture/animated/provider-verification.svg)

More: [docs/verification.md](docs/verification.md).

## Rental portal
- Landlords invite tenants with a one-time code. Only a hash of the code is stored, and accepting creates the lease and the Tenant role in one atomic write.
- Tenants see their lease and payment ledger, open repair requests, read documents and message their landlord or the administrator.
- Rent for the operator's own inventory is paid through the platform. Rent for other landlords' properties goes only through the landlord's connected payment account, which is switched off in code today.

![Tenant invitation, animated](docs/architecture/animated/tenant-invitation.svg)

## Architecture
One edge function per deployment serves the JSON API and the page shell, with its own relational database and private proof storage. Sixteen diagrams cover context, containers, the request pipeline, the profiles, every lifecycle and the release identity: [docs/architecture](docs/architecture/README.md).

![System context](docs/architecture/diagrams/01-system-context.svg)

## Stack
Checked against the source of build `958a72a7dea0`.

| Part | Stack |
|---|---|
| Language | TypeScript for the server and the browser code, type-checked in `strict` mode (target ES2022). The private mail worker and the content editor's scripts are plain JavaScript |
| Build | esbuild 0.28.2: one server bundle (ES module) and separate browser bundles, all minified; type-checking with the TypeScript 7.0.2 compiler |
| Runtime | Cloudflare Pages Functions: one edge function per deployment |
| Data | Cloudflare D1 relational database for application data; a private Cloudflare R2 bucket for verification proofs |
| Payments | Stripe, called through its REST API with `fetch` (no Stripe SDK); amounts are computed on the server |
| Browser | No UI framework and no npm package in the browser bundles |
| Languages | 5 interface languages: English, Spanish, Portuguese, Chinese and Japanese (see [Known limitations](#known-limitations) for the screens that are not translated yet) |
| Dependencies | 1 production npm package, bundled into the server only: zod 4.6.7 (MIT). Build tools that are not shipped: esbuild 0.28.2 (MIT) and TypeScript 7.0.2 (Apache-2.0) |

## Security
Session cookies use the `__Host-` prefix and SameSite=Strict, writes need the same origin and a CSRF token, the tenant is compiled into the build, another owner's object answers 404, and payment amounts are computed on the server. Details: [docs/security.md](docs/security.md).

## What's not in this repo
- The product source code and the database schema.
- Which record sources are used, how matching works, matching thresholds, rate-limit values and re-check intervals.
- Credentials, internal routes and internal service names.
- Features that are built but switched off are not presented as working.

## Known limitations
What eyLord does not do today, stated plainly. Every point describes build `958a72a7dea0`.
- **Florida only.** Verification against official state records, and the open region for professionals and their listings, cover Florida only.
- **Sign-up by invitation, for now.** Public sign-up is temporarily limited to invited addresses.
- **Built but switched off.** Automatic translation of listings, an in-app chat assistant, organic featured placement, per-listing fees, connected payout accounts for landlords and a platform commission on rent exist in the code but are switched off. None of them is offered to users.
- **Some screens in two languages.** Part of the landlord and professional screens is available in English and Spanish only; in Portuguese, Chinese and Japanese those texts appear in English until reviewed versions exist.
- **Online rent for independent landlords.** Rent is paid online only for the operator's own inventory. Tenants of other landlords cannot pay rent online yet.
- **Payments made outside the platform.** Landlords cannot record rent received outside the platform; only the administrator can record such a payment.
- **Payment confirmation in production.** A live payment is confirmed when the payer's browser, after the card form, asks the server to sync and the server reads the payment back. Live signed events from the payment provider are refused in this build, so there is no server-side backup confirmation in production.
- **License re-check has no schedule of its own.** It runs when an administrator requests it or opens the verification queue; nothing runs it on a timer.

## Roadmap
Planned work, without dates. Nothing in this section is live in build `958a72a7dea0`.
- Payment confirmation also through signed notifications sent directly by the payment provider, as a backup to the browser sync.
- License re-check on a schedule chosen by the administrator: every day or every seven days.
- Secure internal access for an operations assistant to validate licenses and run manual checks.
- Automatic translation of each listing into every language the site offers.
- Verification coverage for more states beyond Florida.

## Repository layout
```
README.md            this file
GLOSSARY.md          terms used in the docs
LICENSE, NOTICE      legal
docs/
  profiles-and-capabilities.md
  verification.md
  security.md
  data.md
  deployment.md
  architecture/      16 diagram pages, diagrams/ (SVG, PNG, Mermaid), animated/
```

## License
Copyright (c) 2026 MACRODARK LLC. All rights reserved. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
