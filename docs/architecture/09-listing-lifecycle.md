# Listing lifecycle

The statuses of a provider's listing.

![Listing lifecycle](diagrams/09-listing-lifecycle.svg)

[PNG](diagrams/09-listing-lifecycle.png) · [Mermaid source](diagrams/src/09-listing-lifecycle.mmd)

## Facts
- Submitting needs at least one photo and is allowed from draft or rejected.
- A paid listing whose property is not verified waits in pending review; otherwise it is published.
- Changing the address of a listing re-checks the property; a published listing that is no longer verified returns to review.
- A published listing is visible only while its paid period lasts; listings of the operator's own inventory do not need one.
- Listings created by the administrator are published directly. A listing with a lease cannot be deleted.

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":30,"rankSpacing":50,"htmlLabels":true,"wrappingWidth":260},"sequence":{"actorFontSize":14,"messageFontSize":14,"noteFontSize":14,"width":140,"actorMargin":30,"wrap":false},"state":{"fontSize":14}}}%%
stateDiagram-v2
  direction TB
  draft: Draft
  submit: Submit checks
  payment: Pending payment
  review: Pending review
  published: Published
  hidden: Hidden
  rejected: Rejected
  state submit <<choice>>
  [*] --> draft: provider creates
  draft --> submit: submit, at least one photo
  rejected --> submit: resubmit
  submit --> payment: not paid
  submit --> review: paid, property not verified
  submit --> published: paid, property verified
  payment --> published: paid, verified
  payment --> review: paid, not verified
  review --> published: admin approves
  review --> rejected: admin rejects
  published --> review: address changed, not verified
  published --> hidden: license suspended
  hidden --> published: license active, paid
```

</details>
