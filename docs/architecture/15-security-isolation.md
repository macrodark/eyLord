# Security and isolation

The layers every request passes, and how stored data is handled.

![Security and isolation](diagrams/15-security-isolation.svg)

[PNG](diagrams/15-security-isolation.png) · [Mermaid source](diagrams/src/15-security-isolation.mmd)

## Facts
- Details: [security](../security.md).
- A landlord's id comes from the session; another landlord's tenant answers 404.
- Government ID proofs are deleted in the same act as the approval or rejection.

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":30,"rankSpacing":45,"htmlLabels":true,"wrappingWidth":260},"sequence":{"actorFontSize":14,"messageFontSize":14,"noteFontSize":14,"width":140,"actorMargin":30,"wrap":false},"state":{"fontSize":14}}}%%
flowchart TB
  req["<b>Request</b> from the browser"]
  l1["<b>1. Session and origin</b><br/>__Host- cookie: HttpOnly, Secure,<br/>SameSite=Strict; writes need the same<br/>origin and a per-session CSRF token"]
  l2["<b>2. Tenant</b><br/>compiled into the build; a tenant<br/>field in a request is rejected"]
  l3["<b>3. Role guard</b><br/>each route names the roles it serves"]
  l4["<b>4. Ownership</b><br/>owner id taken from the session;<br/>another owner's object: 404"]
  subgraph data["Data handling"]
    direction LR
    d1[("<b>Database</b><br/>one per deployment")]
    d2[("<b>Proof storage</b><br/>private; ID proofs deleted<br/>at the decision")]
    d3["<b>Verification log</b><br/>no personal data"]
  end
  req --> l1
  l1 --> l2
  l2 --> l3
  l3 --> l4
  l4 --> data
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class req person; class l1,l2,l3,l4,d3 sys; class d1,d2 store;
```

</details>
