# Landlord and tenant invitation

How a landlord connects a tenant, and how the connection ends.

![Landlord and tenant invitation](diagrams/11-landlord-tenant-invitation.svg)

[PNG](diagrams/11-landlord-tenant-invitation.png) · [Mermaid source](diagrams/src/11-landlord-tenant-invitation.mmd)

## Facts
- Only landlords and property managers among the invited professionals have tenant tools.
- The invitation code is returned once and only its hash is stored; the link carries it after the #, so it is not sent to servers.
- Accepting writes the lease, the Tenant role and the used invitation in one batch; if any part fails, the request undoes its own writes and answers 409.
- Rent for a landlord's tenants is paid only through the landlord's connected payment account, which is switched off in code today.
- Animated version: [tenant-invitation.svg](animated/tenant-invitation.svg).

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":30,"rankSpacing":45,"htmlLabels":true,"wrappingWidth":260},"sequence":{"actorFontSize":14,"messageFontSize":14,"noteFontSize":14,"width":140,"actorMargin":30,"wrap":false},"state":{"fontSize":14}}}%%
flowchart TB
  l1["<b>1. Landlord creates an invitation</b><br/>lease terms; optional email and property;<br/>expires in 1 to 30 days"]
  l2["<b>2. Code shown once</b><br/>only its hash is stored; the link<br/>carries the code after the #"]
  op["<b>3. Invitee opens the link</b><br/>the app keeps the code for this tab<br/>and clears it from the address bar"]
  m1["<b>4. Member previews</b><br/>signed in; open, unexpired,<br/>email matches, landlord active"]
  no["<b>Refused</b><br/>invalid 404, used 409,<br/>expired 410, email 403"]
  ck["<b>5. Can accept?</b><br/>confirmed email, Member role,<br/>no landlord, no lease"]
  ac["<b>6. Accept: one atomic batch</b><br/>lease created; role becomes Tenant;<br/>invitation marked used"]
  tp["<b>7. Tenant portal</b><br/>lease and ledger, repairs,<br/>documents, messages"]
  dc["<b>8. Landlord disconnects</b><br/>lease archived; open checkouts<br/>canceled; back to Member"]
  l1 --> l2
  l2 --> op
  op --> m1
  m1 -->|"fails"| no
  m1 -->|"valid"| ck
  ck -->|"yes"| ac
  ac --> tp
  tp -->|"landlord ends it"| dc
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class l1,l2,op,m1,ck,ac,tp,dc sys; class no fail;
```

</details>
