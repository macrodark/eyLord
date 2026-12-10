# Containers

What runs where. eyLord is one edge function with its own database per deployment.

![Containers](diagrams/02-containers.svg)

[PNG](diagrams/02-containers.png) · [Mermaid source](diagrams/src/02-containers.mmd)

## Facts
- One request handler serves both the JSON API and the page shell; the browser app is a single-page app served as static assets.
- Each deployment has its own relational database. The tenant is compiled into the build and never read from a request.
- Verification proofs are kept in private object storage, never in the public media path.
- The two mail workers have no public route: the handler reaches them only through service bindings.

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":30,"rankSpacing":60,"htmlLabels":true,"wrappingWidth":260},"sequence":{"actorFontSize":14,"messageFontSize":14,"noteFontSize":14,"width":140,"actorMargin":30,"wrap":false},"state":{"fontSize":14}}}%%
flowchart TB
  browser["<b>Browser app</b><br/>[Single-page app]<br/>Public site and the six<br/>profile portals"]
  fn["<b>Request handler</b><br/>[Edge function, single-tenant]<br/>Host check, API gate, role routes,<br/>flag-gated modules, page shell"]
  st["<b>Static assets</b><br/>[same deployment]<br/>client bundles and styles"]
  db[("<b>Relational database</b><br/>[one per deployment]<br/>accounts, listings, leases,<br/>payments, verification")]
  obj[("<b>Private object</b><br/><b>storage</b><br/>verification proofs")]
  mail["<b>Mail workers (2)</b><br/>[service bindings]<br/>notices, codes, resets"]
  ext["<b>External services</b><br/>payments, bot challenge,<br/>geocoder, state records"]
  browser -->|"JSON API, pages"| fn
  browser -->|"loads"| st
  fn -->|"reads, writes"| db
  fn -->|"stores proofs"| obj
  fn -->|"binding only"| mail
  fn -->|"HTTPS"| ext
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class browser person; class fn,st,mail sys; class db,obj store; class ext ext;
```

</details>
