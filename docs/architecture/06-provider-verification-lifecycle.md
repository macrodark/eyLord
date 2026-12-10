# Provider verification lifecycle

The statuses a provider account moves through, and what moves it.

![Provider verification lifecycle](diagrams/06-provider-verification-lifecycle.svg)

[PNG](diagrams/06-provider-verification-lifecycle.png) · [Mermaid source](diagrams/src/06-provider-verification-lifecycle.mmd)

## Facts
- Triggers: the system (automatic check during the application), an administrator (decision in the review queue) and the license re-check.
- Only auto-verified and verified count as cleared.
- A license found not active suspends the account, hides its published listings, and notifies the provider and the administrators.
- When the license is active again, the account returns to verified and hidden listings with a paid period still running are published again.
- A lookup error during a re-check changes nothing.
- Animated version: [provider-verification.svg](animated/provider-verification.svg).

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":30,"rankSpacing":50,"htmlLabels":true,"wrappingWidth":260},"sequence":{"actorFontSize":14,"messageFontSize":14,"noteFontSize":14,"width":140,"actorMargin":30,"wrap":false},"state":{"fontSize":14}}}%%
stateDiagram-v2
  direction TB
  check: Automatic record check
  auto: Auto-verified
  review: Pending review
  verified: Verified
  rejected: Rejected
  suspended: Suspended
  [*] --> check: application submitted
  check --> auto: clean match
  check --> review: no match or source error
  review --> verified: admin approves
  review --> rejected: admin rejects with a note
  auto --> suspended: re-check, license not active
  verified --> suspended: re-check, license not active
  suspended --> verified: license active again
```

</details>
