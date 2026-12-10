# Context: eyLord and its neighbors

Who uses eyLord and which outside services it calls. Every later diagram zooms into one part of this one.

![Context: eyLord and its neighbors](diagrams/01-system-context.svg)

[PNG](diagrams/01-system-context.png) · [Mermaid source](diagrams/src/01-system-context.mmd)

## Facts
- Six kinds of people use eyLord: visitors without an account, members, verified providers, invited professionals, tenants and administrators ([profiles](../profiles-and-capabilities.md)).
- Payments go through an external payment provider; the server creates each payment and reads it back before recording it ([diagram 12](12-payment-flow.md)).
- Sign-up, listing inquiries and password reset are protected by a bot challenge that the server verifies; the contact form uses a hidden trap field, a signed time token and a per-IP limit instead.
- Mail leaves through two internal mail workers reached only through service bindings.
- Listing addresses are geocoded through a public geocoder; listing maps load tiles from an external map service.
- Providers and properties are checked against official state records ([verification](../verification.md)).

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":25,"rankSpacing":50,"htmlLabels":true,"wrappingWidth":260},"sequence":{"actorFontSize":14,"messageFontSize":14,"noteFontSize":14,"width":140,"actorMargin":30,"wrap":false},"state":{"fontSize":14}}}%%
flowchart LR
  anon["<b>Visitor</b><br/>[Person, no account]<br/>Searches listings,<br/>sends inquiries"]
  member["<b>Member</b><br/>[Person]<br/>Saves listings,<br/>messages owners"]
  provider["<b>Verified provider</b><br/>[Person]<br/>Publishes and pays<br/>for listings"]
  pro["<b>Invited professional</b><br/>[Person]<br/>Own listings; landlords<br/>manage tenants"]
  tenant["<b>Tenant</b><br/>[Person]<br/>Lease, rent, repairs,<br/>documents"]
  admin["<b>Administrator</b><br/>[Person]<br/>Reviews, decides,<br/>manages content"]
  platform["<b>eyLord</b><br/>[Software system]<br/>Rental and sale<br/>listings with a<br/>rental portal"]
  pay["<b>Payment provider</b><br/>[External system]<br/>Card payments,<br/>signed events"]
  cap["<b>Bot challenge</b><br/>[External system]<br/>Human check on<br/>public forms"]
  mail["<b>Mail workers</b><br/>[Internal service]<br/>Codes and notices"]
  geo["<b>Public geocoder</b><br/>[External system]<br/>Address to<br/>coordinates"]
  maps["<b>Map tiles</b><br/>[External system]<br/>Listing maps"]
  rec["<b>Official state records</b><br/>[External system]<br/>Licenses, entities,<br/>property owners"]
  anon --> platform
  member --> platform
  provider --> platform
  pro --> platform
  tenant --> platform
  admin --> platform
  platform -->|"payments"| pay
  platform -->|"verifies tokens"| cap
  platform -->|"sends mail"| mail
  platform -->|"geocodes"| geo
  platform -->|"pages load"| maps
  platform -->|"verifies"| rec
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class anon,member,provider,pro,tenant,admin person; class platform sys; class pay,cap,geo,maps,rec ext; class mail sys;
```

</details>
