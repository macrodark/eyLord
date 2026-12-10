# Profiles and capabilities

eyLord serves six kinds of people. Each has its own portal, and every API route checks the caller's role on the server. A role is never taken from what the browser sends.

![Profiles and capabilities](architecture/diagrams/04-profiles-and-capabilities.svg)

## Capability map
| Capability | Visitor | Member | Verified provider | Invited professional | Tenant | Administrator |
|---|---|---|---|---|---|---|
| Search and view published listings | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Send an inquiry about a listing | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Save listings | | ✓ | ✓ | ✓ | ✓ | ✓ |
| Like listings | | ✓ | | | ✓ | |
| Conversation with a listing's owner | | starts (confirmed email) | answers | answers | | answers for own inventory |
| Apply to become a provider | | ✓ | | | | |
| Publish listings | | | ✓ (verified property) | ✓ (verified account, open region) | | ✓ (directly) |
| Pay for a listing, package or boost | | | ✓ | | | |
| Tenants, leases and invitations | | accepts an invitation | | ✓ (landlords, property managers) | | ✓ (own inventory) |
| Rent, autopay, receipts | | | | | ✓ | records payments |
| Repairs and documents | | | | ✓ (own tenants) | ✓ | ✓ |
| Review and decide verifications | | | | | | ✓ |
| Settings, content and boosts | | | | | | ✓ |

## Visitor (no account)
- **How they get in:** directly, without an account.
- **What they do:** browse the home page, the listing search and listing details; read content and legal pages; send an inquiry about a listing (bot challenge, hidden trap field, rate limit); use the contact form.
- **What they see:** only published listings that are either the operator's own inventory or have a paid period running.

## Member
- **How they get in:** public sign-up. Today sign-up is limited to invited addresses. The server always creates the Member role.
- **What they do:** edit the profile and photo, change the password, delete the account, read notifications, save and like listings, start conversations with listing owners, reset a forgotten password.
- **One-time choice:** Member or Provider. A Member who wants to publish later asks the administrator for provider access.
- **Next steps:** apply to become a provider ([verification](verification.md)), or accept a landlord's invitation and become a tenant.
- **Until the email is confirmed** (gate on by default): read, confirm, resend the code, or sign out.

## Verified provider
- **How they get in:** only through an approved provider application, either automatically after the official-record check or by an administrator. Provider types: realtor, broker, landlord, company and FSBO (for sale by owner).
- **What they do:** create and edit own listings (new ones start as drafts), submit them for publication, pay for a single listing, a package of listing slots or a boost, follow billing and quota, read and update inquiries, answer conversations, upload proofs for the account or a property, and see their verification status.
- **Sign-in:** a verified corporate email can also be used to sign in, only while the provider stays active.
- **Isolation:** another provider's listing answers 404.

## Invited professional
- **How they get in:** only by administrator invitation, and only for an open region. Kinds: landlord, realtor, FSBO, broker, property manager, other.
- **What they do:** run a dashboard and own listings. Listings need a verified account; editing a published listing sends it back to the administrator for approval.
- **Landlords and property managers** also get tenant tools: tenants, invitations with a one-time code, payment views and statements, messages with their tenants, repairs and documents, disconnecting a tenant, and ended leases.
- **Switched off in code today:** the professional listing fee and the connected payment account for rent.
- **Isolation:** the landlord id is always taken from the session; another landlord's tenant answers 404.

## Tenant
- **How they get in:** created by the administrator for the operator's own inventory, created by a landlord, or by accepting a landlord's invitation.
- **What they do:** see the lease and the payment ledger, pay rent for one or more periods, turn on autopay (no overdue periods allowed) or cancel it, get receipts and monthly receipts, open repair requests, read documents, and message the administrator or their landlord.
- **Payments:** rent for the operator's own inventory goes to the platform account. Rent for another landlord's property goes only through that landlord's connected account, which is switched off in code today.

## Administrator
- **What they do:** run properties of the operator's own inventory (published on creation) and their tenants, ledgers, late fees and payment records; reset passwords and enable or disable users; manage advertisers, payments, messages, repairs, contacts, inquiries and documents; edit settings and content per language; run boosts.
- **Reviews:** provider applications, provider access requests, professional invitations and their listing approvals, and the verification queue with private proofs and the license re-check.
- **Boundary:** a landlord's tenants are not reachable from the administrator's tenant views; they answer 404.
