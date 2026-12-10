# Administrator journey

What the administrator reviews and runs.

![Administrator journey](diagrams/14-admin-journey.svg)

[PNG](diagrams/14-admin-journey.png) · [Mermaid source](diagrams/src/14-admin-journey.mmd)

## Facts
- Review queues: provider applications, the verification queue for providers and properties, and listings waiting for review.
- Decisions notify the affected user and are written to the audit log.
- The administrator also runs the operator's own inventory and its tenants, invites professionals, and edits settings, content per language and boosts.
- Content pages are edited in an integrated page editor, open to administrators only.

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":30,"rankSpacing":50,"htmlLabels":true,"wrappingWidth":260},"sequence":{"actorFontSize":14,"messageFontSize":14,"noteFontSize":14,"width":140,"actorMargin":30,"wrap":false},"state":{"fontSize":14}}}%%
flowchart TB
  adm["<b>Administrator</b>"]
  subgraph q["Review queues"]
    direction LR
    q1["<b>Provider applications</b><br/>approve or reject"]
    q2["<b>Verification queue</b><br/>providers and properties;<br/>private proofs; re-check"]
    q3["<b>Listings</b><br/>publish, hide or reject"]
  end
  subgraph m["Operations"]
    direction LR
    o1["<b>Own inventory</b><br/>properties, tenants,<br/>ledger, payments"]
    o2["<b>Professionals</b><br/>invitations and<br/>listing approvals"]
    o3["<b>Site</b><br/>settings, content per<br/>language, boosts"]
  end
  out["<b>Every decision</b><br/>user notified; action audited"]
  adm --> q
  adm --> m
  q --> out
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class adm person; class q1,q2,q3,o1,o2,o3 sys; class out store;
```

</details>
