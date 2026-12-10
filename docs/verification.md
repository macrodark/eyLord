# Verification against official state records

eyLord checks providers against official state records at two levels: the provider account, and each property the provider lists. This page describes what is checked and what happens. It does not describe how the matching works.

## Level 1: the provider account
![Provider verification lifecycle](architecture/diagrams/06-provider-verification-lifecycle.svg)

1. A Member with a confirmed email who chose Provider submits an application: provider type, legal name, county, and a license number or a property. They accept the listing rules and type a confirmation word. Well-formed submissions are rate limited per account per day.
2. In the same request, the system checks official records: the professional license registry for licensed types, the business entity registry when an entity number is given, and county property-owner records for landlords and FSBO sellers.
3. A clean match approves the application at once, and the account becomes a verified provider. Anything else (no match, missing data, a source that does not answer) leaves the application pending, and the administrators are notified.
4. An administrator approves or rejects. A rejection needs a note, and the person stays a Member. Both outcomes notify the person and are written to the audit log.
5. License re-check: a license that the registry reports as not active suspends the account and hides its published listings. When the license is active again, the account returns to verified and the hidden listings with a paid period still running are published again. A lookup error never suspends anyone.

| Status | Meaning |
|---|---|
| Auto-verified | Cleared by the automatic check |
| Pending review | Waiting for an administrator |
| Verified | Cleared by an administrator, or restored after a re-check |
| Suspended | License not active; listings hidden |
| Rejected | Refused by an administrator, with a note |

Only auto-verified and verified count as cleared.

## Level 2: every property
![Property verification](architecture/diagrams/08-property-verification.svg)

- Each listing's property is checked when the listing is submitted and again when its address changes.
- **One property, one active claim:** if another provider already holds an active claim on the same property, the submission ends with 409.
- A licensed agent with an active license is cleared. Owners, companies and FSBO sellers are cleared when the record's owner matches them. Otherwise the property waits for review with a requested proof (deed, tax bill, management agreement or listing agreement).
- A listing is published only while its property is verified. The operator's own inventory is not gated.

## Fail toward a person
No source failure approves anything: lookup errors, timeouts and unsupported counties all end in human review.

## Privacy
- Proofs are stored in private object storage, under a retention policy.
- A government ID proof is deleted in the same act as the approval or rejection.
- The verification log stores no personal data.

## Extensible by design; today it covers Florida
![Multi-state extensibility](architecture/diagrams/07-multi-state-extensibility.svg)

- The region gate is configuration: a list of US states and territories, with Florida open today. It applies to professional invitations and their listings.
- The lifecycle, its statuses and the rules per provider type do not depend on the record source.
- The record adapters, the county list and the county checks in forms are Florida-specific today. There is no per-state plugin interface yet.
