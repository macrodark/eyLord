# Extensible by design; today it covers Florida

Which parts of verification are generic and which are tied to one state today.

![Extensible by design; today it covers Florida](diagrams/07-multi-state-extensibility.svg)

[PNG](diagrams/07-multi-state-extensibility.png) · [Mermaid source](diagrams/src/07-multi-state-extensibility.mmd)

## Facts
- Generic: the region gate (a list of US states and territories, with Florida open), the verification lifecycle, the rules per provider type, and the rule that any failure goes to human review.
- Florida-specific today: the record adapters, the county list and the county checks in forms.
- There is no per-state plugin interface yet; opening another state means writing its adapters and opening its region.
- The region gate applies to professional invitations and their listings.

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":30,"rankSpacing":50,"htmlLabels":true,"wrappingWidth":260},"sequence":{"actorFontSize":14,"messageFontSize":14,"noteFontSize":14,"width":140,"actorMargin":30,"wrap":false},"state":{"fontSize":14}}}%%
flowchart TB
  reg["<b>Region gate</b> (configuration)<br/>list of US states and territories;<br/>open today: Florida"]
  life["<b>Source-independent lifecycle</b><br/>same statuses, methods, results<br/>and log for any source"]
  lic["<b>License registry</b><br/>adapter<br/>(Florida today)"]
  ent["<b>Entity registry</b><br/>adapter<br/>(Florida today)"]
  own["<b>Owner-record adapters</b><br/>one per county<br/>(Florida today)"]
  rules["<b>Rules per provider type</b><br/>pure functions, no I/O"]
  auto["<b>Auto-verified</b>"]
  fb["<b>Human review</b><br/>no adapter, no match, or<br/>source down; never an approval"]
  reg -->|"professional invitations<br/>and their listings"| life
  life --> lic
  life --> ent
  life --> own
  lic --> rules
  ent --> rules
  own --> rules
  rules -->|"clean match"| auto
  rules -->|"anything else"| fb
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class reg,life,lic,ent,own,rules sys; class auto store; class fb fail;
```

</details>
