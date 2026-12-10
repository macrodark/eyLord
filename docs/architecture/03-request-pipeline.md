# Request pipeline

What every request passes, in order, and how each step can end it.

![Request pipeline](diagrams/03-request-pipeline.svg)

[PNG](diagrams/03-request-pipeline.png) · [Mermaid source](diagrams/src/03-request-pipeline.mmd)

## Facts
- A www request is redirected with a 301 to the apex domain before anything else runs.
- If the deployment's database binding is missing, the request ends with 503.
- For the API, signed payment events are handled first; every other write must come from the same origin and, when signed in, carry the session's CSRF token.
- A member with an unconfirmed email can only read, confirm, resend the code or sign out while the confirmation gate is on (the default).
- Routes check the caller's role; an unmatched API path answers 404. Errors return a JSON code for the API and the HTML shell for pages, without internal details.

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":40,"rankSpacing":45,"htmlLabels":true,"wrappingWidth":260},"sequence":{"actorFontSize":14,"messageFontSize":14,"noteFontSize":14,"width":140,"actorMargin":30,"wrap":false},"state":{"fontSize":14}}}%%
flowchart TB
  c["<b>1. Browser request</b><br/>page navigation or API call"]
  h["<b>2. Host check</b><br/>www host: 301 to the apex domain"]
  d["<b>3. Tenant database</b><br/>bound from the compiled config;<br/>binding missing: 503"]
  s["<b>4. Schema and settings</b><br/>idempotent migrations, then settings"]
  a["<b>5. API gate</b><br/>signed payment events first;<br/>writes: same origin, else 403;<br/>session, then per-session CSRF token;<br/>unconfirmed member (gate on by default):<br/>read, confirm, resend, sign out only"]
  pg["<b>5b. Pages</b><br/>GET or HEAD only;<br/>app shell or not-found page"]
  r["<b>6. Routes by role and flag</b><br/>public, signed-in, tenant, provider,<br/>professional, admin; no match: 404"]
  db[("<b>Tenant database</b>")]
  e["<b>7. Errors</b><br/>API: JSON error code;<br/>pages: HTML shell; no internals"]
  c --> h
  h --> d
  d --> s
  s -->|"/api/*"| a
  s -->|"other paths"| pg
  a -->|"passes"| r
  r -->|"reads, writes"| db
  r -.->|"throws"| e
  pg -.->|"throws"| e
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class c person; class h,d,s,a,pg,r sys; class db store; class e fail;
```

</details>
