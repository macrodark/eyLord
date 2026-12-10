# Payment flow

How a payment is created, confirmed and recorded.

![Payment flow](diagrams/12-payment-flow.svg)

[PNG](diagrams/12-payment-flow.png) · [Mermaid source](diagrams/src/12-payment-flow.mmd)

## Facts
- The client sends only what to pay and an idempotency key; the server computes the amount and requires accepted terms.
- Calls to the payment provider are limited to an allowlist of endpoints.
- A payment is recorded once per checkout: a second finalization is a no-op.
- In production, a payment is confirmed when the payer's browser, after the card form, asks the server to sync; the server then reads the payment back from the provider and checks status, amount and checkout.
- Signed provider events are accepted for test mode only in this build. Live events are refused, so in production they do not confirm payments and do not act as a backup ([known limitations](../../README.md#known-limitations)).
- Live payment volume is not claimed here.
- Animated version: [payment.svg](animated/payment.svg).

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":30,"rankSpacing":45,"htmlLabels":true,"wrappingWidth":260},"sequence":{"actorFontSize":14,"messageFontSize":14,"noteFontSize":14,"width":140,"actorMargin":30,"wrap":false},"state":{"fontSize":14}}}%%
flowchart TB
  p1["<b>1. Checkout request</b><br/>what to pay, idempotency key,<br/>terms accepted"]
  p2["<b>2. Server-side checks</b><br/>role per item; amount computed from<br/>admin-set prices or the lease ledger"]
  p3["<b>3. Rent rule</b><br/>platform account only for the operator's<br/>own inventory; other landlords' rent only<br/>through their connected account (off)"]
  no["<b>Refused</b><br/>403, 409, or 503 when<br/>payments are unavailable"]
  p4["<b>4. Payment created</b><br/>allowlisted provider call;<br/>checkout open for 30 minutes"]
  p5["<b>5. Card form</b><br/>in the browser, provider script"]
  p6["<b>6. Confirmation (production path)</b><br/>the browser asks the server to sync;<br/>the server reads the payment back:<br/>status, amount, checkout must match"]
  p7[("<b>7. Finalized once per checkout</b><br/>receipt; rent periods paid, listing<br/>window, package or boost")]
  ev["<b>Signed provider events</b><br/>test mode only: live events are<br/>refused, so they never confirm<br/>a live payment in this build"]
  p1 --> p2
  p2 --> p3
  p3 -->|"blocked"| no
  p3 -->|"allowed"| p4
  p4 --> p5
  p5 --> p6
  p6 --> p7
  ev -.->|"test mode only"| p7
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class p1,p2,p3,p4,p6 sys; class p5,ev ext; class p7 store; class no fail;
```

</details>
