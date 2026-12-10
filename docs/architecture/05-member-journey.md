# Member journey

From sign-up to the one-time choice between Member and Provider.

![Member journey](diagrams/05-member-journey.svg)

[PNG](diagrams/05-member-journey.png) · [Mermaid source](diagrams/src/05-member-journey.mmd)

## Facts
- Sign-up checks a rate limit, rejects disposable addresses, verifies the bot challenge and, today, an invitation list, before any account is created.
- The account is created with the Member role, a session starts and a confirmation code is emailed.
- The Member or Provider choice is made once. A Member can later ask the administrator for provider access; approval turns the choice into Provider.
- A provider application needs a confirmed email and the Provider choice. The automatic check runs in the same request ([diagram 6](06-provider-verification-lifecycle.md)).

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":30,"rankSpacing":45,"htmlLabels":true,"wrappingWidth":260},"sequence":{"actorFontSize":14,"messageFontSize":14,"noteFontSize":14,"width":140,"actorMargin":30,"wrap":false},"state":{"fontSize":14}}}%%
flowchart TB
  s1["<b>1. Sign up</b><br/>rate limit; disposable-address check;<br/>bot challenge; invitation list (today)"]
  s2["<b>2. Account created as Member</b><br/>role set by the server; session<br/>started; confirmation code emailed"]
  s3["<b>3. Confirm email</b><br/>until then (gate on by default):<br/>read, confirm, resend, sign out"]
  s4["<b>4. One-time choice</b><br/>Member or Provider"]
  m1["<b>Member</b><br/>saves and likes listings; messages<br/>listing owners; notifications; profile"]
  p1["<b>Provider application</b><br/>type, legal name, county, license<br/>or property; rules; confirmation word"]
  m2["<b>Provider access request</b><br/>admin approves: the choice<br/>becomes Provider"]
  inv["<b>Landlord invitation</b><br/>accepting makes the Member<br/>a Tenant (diagram 11)"]
  p2["<b>Automatic official-record check</b><br/>in the same request (diagram 6)"]
  ok["<b>Verified provider</b><br/>role granted by the server"]
  pend["<b>Pending admin review</b><br/>admin notified; a rejection<br/>keeps the Member role"]
  s1 --> s2
  s2 --> s3
  s3 --> s4
  s4 -->|"Member"| m1
  s4 -->|"Provider"| p1
  m1 -->|"asks admin"| m2
  m1 -->|"invitation code"| inv
  p1 --> p2
  p2 -->|"clean match"| ok
  p2 -->|"no match or source error"| pend
  pend -->|"admin approves"| ok
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class s1,s2,s3,s4,m1,m2,p1,p2,inv sys; class ok store; class pend sys;
```

</details>
