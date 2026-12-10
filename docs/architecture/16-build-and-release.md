# Build and release identity

How the running build is tied to its sources.

![Build and release identity](diagrams/16-build-and-release.svg)

[PNG](diagrams/16-build-and-release.png) · [Mermaid source](diagrams/src/16-build-and-release.mmd)

## Facts
- The build id is a SHA-256 over the package sources, cut to 12 hex characters, so the same sources always give the same id.
- The public health endpoint reports the build id; this documentation describes build `958a72a7dea0`, which is the id the live site reported when it was written.

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":30,"rankSpacing":45,"htmlLabels":true,"wrappingWidth":260},"sequence":{"actorFontSize":14,"messageFontSize":14,"noteFontSize":14,"width":140,"actorMargin":30,"wrap":false},"state":{"fontSize":14}}}%%
flowchart TB
  src["<b>1. Package sources</b><br/>server, client, static files, config"]
  id["<b>2. Build id</b><br/>SHA-256 over the package sources,<br/>first 12 hex characters"]
  out["<b>3. Bundles</b><br/>one edge function, client app, styles"]
  h["<b>4. Health endpoint</b><br/>reports the build id"]
  v["<b>5. Live check</b><br/>live build id equals the<br/>documented package"]
  src --> id
  id --> out
  out --> h
  h --> v
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class src,id,out,h sys; class v store;
```

</details>
