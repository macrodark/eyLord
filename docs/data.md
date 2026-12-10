# Data

This page describes what eyLord stores and where, at a general level. The schema is not published.

| Store | What it holds |
|---|---|
| Relational database (one per deployment) | Accounts and sessions, listings, inquiries and conversations, leases and payment ledgers, payments and receipts, verification records, notifications, the audit log, settings and content per language |
| Private object storage | Verification proofs |
| Static assets | Client bundles, styles and site images |

- Schema changes are idempotent migrations that run before each request is served.
- Sessions are stored as token hashes, never as tokens.
- Content is editable per language: English, Spanish, Portuguese, Chinese and Japanese.
- Ending a landlord connection archives the lease instead of deleting its history.
