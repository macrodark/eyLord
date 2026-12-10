# Provider journey

What a verified provider does, from a first listing to conversations with members.

![Provider journey](diagrams/10-provider-journey.svg)

[PNG](diagrams/10-provider-journey.png) · [Mermaid source](diagrams/src/10-provider-journey.mmd)

## Facts
- The amount for a single listing, a package or a boost is set by the server from administrator-set prices.
- A submitted listing that is not paid waits for payment; a package with free slots can cover it.
- Visitors send inquiries about a listing; the provider tracks their status and talks with members in conversations.

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":30,"rankSpacing":45,"htmlLabels":true,"wrappingWidth":260},"sequence":{"actorFontSize":14,"messageFontSize":14,"noteFontSize":14,"width":140,"actorMargin":30,"wrap":false},"state":{"fontSize":14}}}%%
flowchart TB
  a["<b>1. Create listing</b><br/>saved as draft; address geocoded"]
  b["<b>2. Submit</b><br/>at least one photo"]
  c["<b>3. Property check</b><br/>claim lock and owner record (diagram 8)"]
  d["<b>4. Pay</b><br/>single listing, package or boost;<br/>amount set by the server"]
  e["<b>5. Review</b><br/>only if the property is not verified<br/>or approval is required"]
  f["<b>6. Published</b><br/>visible while the paid period lasts"]
  g["<b>7. Inquiries and conversations</b><br/>inquiry status; member conversations"]
  dup["<b>409</b><br/>property already claimed"]
  a --> b
  b --> c
  c -->|"claimed by another"| dup
  c -->|"checked"| d
  d -->|"needs review"| e
  d -->|"verified"| f
  e -->|"admin approves"| f
  f --> g
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class a,b,c,d,e,g sys; class f store; class dup fail;
```

</details>
