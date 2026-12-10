# Property verification

How each listing's property is checked, and why one property cannot be claimed twice.

![Property verification](diagrams/08-property-verification.svg)

[PNG](diagrams/08-property-verification.png) · [Mermaid source](diagrams/src/08-property-verification.mmd)

## Facts
- Each property is checked on its own, for the first and every later listing of a provider.
- Another provider's active claim on the same property ends the submission with 409.
- A licensed agent with an active license is cleared; owners, companies and FSBO sellers are cleared when the record's owner matches them. Otherwise the property waits for review with a requested proof.
- Before an administrator approves, the claim lock is checked again. A rejection rejects the listing.
- Animated version: [property-verification.svg](animated/property-verification.svg).

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":30,"rankSpacing":45,"htmlLabels":true,"wrappingWidth":260},"sequence":{"actorFontSize":14,"messageFontSize":14,"noteFontSize":14,"width":140,"actorMargin":30,"wrap":false},"state":{"fontSize":14}}}%%
flowchart TB
  s["<b>1. Listing submitted</b><br/>or its address changed"]
  look["<b>2. Owner-record lookup</b><br/>county property records"]
  keys["<b>3. Claim lock</b><br/>parcel and normalized address"]
  dup["<b>409: already claimed</b><br/>another provider holds an<br/>active claim on this property"]
  dec["<b>4. Decision by provider type</b><br/>licensed agent with an active license;<br/>owner, company or FSBO: record<br/>owner must match the provider"]
  auto["<b>Auto-verified</b>"]
  rev["<b>Pending review</b><br/>proof requested; admin notified"]
  adm["<b>5. Admin decision</b><br/>approve: lock checked again;<br/>reject: listing rejected"]
  gate["<b>6. Publish gate</b><br/>published only while the<br/>property is verified"]
  s --> look
  look --> keys
  keys -->|"claim exists"| dup
  keys -->|"free"| dec
  dec -->|"match"| auto
  dec -->|"no match or<br/>lookup failed"| rev
  rev --> adm
  auto --> gate
  adm -->|"approved"| gate
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class s,look,keys,dec,adm,gate sys; class auto store; class rev sys; class dup fail;
```

</details>
