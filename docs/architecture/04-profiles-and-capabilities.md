# Profiles and capabilities

The six profiles, what each can do, and how a person moves from one profile to another.

![Profiles and capabilities](diagrams/04-profiles-and-capabilities.svg)

[PNG](diagrams/04-profiles-and-capabilities.png) · [Mermaid source](diagrams/src/04-profiles-and-capabilities.mmd)

## Facts
- Public sign-up always creates a Member; a role sent by the client is ignored.
- A Member becomes a verified provider only through an approved application, automatically or by an administrator.
- Invited professionals exist only by administrator invitation, and only for an open region.
- Tenants are created by the administrator for its own inventory, by a landlord or property manager, or when a Member accepts a landlord's invitation.
- Full matrix: [profiles and capabilities](../profiles-and-capabilities.md).

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":30,"rankSpacing":55,"htmlLabels":true,"wrappingWidth":260},"sequence":{"actorFontSize":14,"messageFontSize":14,"noteFontSize":14,"width":140,"actorMargin":30,"wrap":false},"state":{"fontSize":14}}}%%
flowchart TB
  anon["<b>Visitor</b> (no account)<br/>Searches and views listings;<br/>inquiry to the owner; contact form"]
  adm["<b>Administrator</b><br/>Own inventory and its tenants; review<br/>queues and decisions; settings, content,<br/>boosts, messages, repairs, documents"]
  mem["<b>Member</b><br/>Saved listings and likes; messages with<br/>listing owners; notifications; profile;<br/>one-time Member or Provider choice"]
  pro["<b>Invited professional</b><br/>Own listings (verified account,<br/>open region). Landlords and property<br/>managers: tenants, invitations, payments,<br/>repairs, documents, messages"]
  prov["<b>Verified provider</b><br/>Own listings; submit; pay for a listing,<br/>package or boost; inquiries; owner<br/>conversations; proofs; status"]
  ten["<b>Tenant</b><br/>Lease and payment ledger; rent and<br/>autopay; receipts; repairs;<br/>documents; messages"]
  anon -->|"signs up"| mem
  adm -->|"invites"| pro
  mem -->|"applies, verified"| prov
  mem -->|"accepts invitation"| ten
  pro -->|"creates or invites"| ten
  adm -->|"creates"| ten
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class anon,mem,prov,pro,ten,adm person;
```

</details>
