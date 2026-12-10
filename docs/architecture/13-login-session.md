# Sign-in and session

Every step between a sign-in request and a usable session.

![Sign-in and session](diagrams/13-login-session.svg)

[PNG](diagrams/13-login-session.png) · [Mermaid source](diagrams/src/13-login-session.mmd)

## Facts
- An unknown account costs the same password work as a known one.
- Repeated failures lock the account for a period; a locked account answers 423 with a retry time.
- The session cookie carries a random token; the database keeps only its hash. Sessions last 12 hours.
- A disabled account, or a corporate-email session whose provider stopped being active, loses its session on the next request.

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":30,"rankSpacing":45,"htmlLabels":true,"wrappingWidth":260},"sequence":{"actorFontSize":14,"messageFontSize":14,"noteFontSize":14,"width":140,"actorMargin":30,"wrap":false},"state":{"fontSize":14}}}%%
flowchart TB
  b1["<b>1. Sign-in request</b><br/>username or email, and password"]
  b2["<b>2. Rate limit</b>"]
  b3["<b>3. Find account</b><br/>username, email, or the verified<br/>corporate email of an active provider"]
  lk["<b>423 locked</b><br/>retry time returned"]
  b4["<b>4. Password check</b><br/>PBKDF2; same work for unknown accounts"]
  bad["<b>401</b><br/>failure counted; repeated<br/>failures lock the account"]
  b5[("<b>5. Session stored</b><br/>token hash only, 12 h,<br/>own CSRF token")]
  b6["<b>6. Cookie</b><br/>__Host- prefix, HttpOnly,<br/>Secure, SameSite=Strict"]
  b7["<b>7. Every later request</b><br/>session expiry and account status<br/>checked; writes need the CSRF token"]
  b1 --> b2
  b2 --> b3
  b3 -->|"locked"| lk
  b3 --> b4
  b4 -->|"wrong"| bad
  b4 -->|"correct"| b5
  b5 --> b6
  b6 --> b7
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class b1 person; class b2,b3,b4,b6,b7 sys; class b5 store; class lk,bad fail;
```

</details>
