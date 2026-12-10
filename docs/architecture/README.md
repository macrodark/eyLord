# Architecture

Sixteen diagrams. Each has a page with the facts behind it, SVG and PNG exports, and its Mermaid source.

| # | Diagram | Question it answers |
|---|---|---|
| 1 | [System context](01-system-context.md) | Who uses eyLord and which outside services it calls |
| 2 | [Containers](02-containers.md) | What runs where |
| 3 | [Request pipeline](03-request-pipeline.md) | What every request passes, in order |
| 4 | [Profiles and capabilities](04-profiles-and-capabilities.md) | The six profiles and how a person moves between them |
| 5 | [Member journey](05-member-journey.md) | From sign-up to the Member or Provider choice |
| 6 | [Provider verification lifecycle](06-provider-verification-lifecycle.md) | Statuses of a provider account and their triggers |
| 7 | [Extensibility by state](07-multi-state-extensibility.md) | What is generic and what is Florida-specific today |
| 8 | [Property verification](08-property-verification.md) | How each property is checked and claimed once |
| 9 | [Listing lifecycle](09-listing-lifecycle.md) | Statuses of a provider's listing |
| 10 | [Provider journey](10-provider-journey.md) | From a first listing to conversations |
| 11 | [Landlord and tenant invitation](11-landlord-tenant-invitation.md) | How a tenant is connected and disconnected |
| 12 | [Payment flow](12-payment-flow.md) | How a payment is created, confirmed and recorded |
| 13 | [Sign-in and session](13-login-session.md) | Every step from sign-in to a usable session |
| 14 | [Administrator journey](14-admin-journey.md) | What the administrator reviews and runs |
| 15 | [Security and isolation](15-security-isolation.md) | The layers every request passes |
| 16 | [Build and release identity](16-build-and-release.md) | How the running build is tied to its sources |

## Animated explainers
SVG files with CSS animation. They respect `prefers-reduced-motion`: with motion reduced, the animation is off and the final state is shown.

| File | Shows |
|---|---|
| [provider-verification.svg](animated/provider-verification.svg) | Application, automatic check, review, decision and license re-check |
| [property-verification.svg](animated/property-verification.svg) | Owner record, claim lock, decision and publish gate |
| [tenant-invitation.svg](animated/tenant-invitation.svg) | A one-time code, preview, atomic accept and the tenant portal |
| [payment.svg](animated/payment.svg) | A server-set amount, the card form, the browser's sync with read-back, and a single finalization |

## Notation
| Element | Meaning |
|---|---|
| Gray box | Part of eyLord, or a step |
| White box, dark border | Person |
| White box, dashed border | Outside eyLord |
| Blue box or cylinder | Data store or stored result |
| Red dashed border | Refused request |
| Solid arrow | Call or transition |
| Dashed arrow | Error or asynchronous path |

Font: Arial. Rendering: Mermaid CLI 12.2.0 with one shared theme; PNG at 2x scale.
