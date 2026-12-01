---
title: "Shared contract design"
description: "Weave defines each command, query and occurrence shape at its producing layer."
---

<a id="shared&#45;contract&#45;design"></a>

Weave defines each command, query and occurrence shape at its producing layer\. This directory will hold generated schemas, manifests, language types and conformance fixtures, under Apache\-2\.0 with their own `LICENSE` and `NOTICE` when the first exists\. Do not create a second handwritten semantic model here\.

These design notes describe what the producing implementation must establish, ahead of any released wire schema, supported endpoint or working connector:

- [Committed occurrences and Pale](/weave/contracts/pale-occurrences): identity, causal parents, delivery and independent settlement\.
- [Publication facts](/weave/contracts/publication-facts): exact permitted fields, source revisions and refusal before a publisher freezes its input\.

Publish versioned shapes and positive/negative consumer cases as their native semantics are implemented and proved\. A consumer pins that publication separately from enabling the live integration\. Generated projections must preserve variants, payloads, errors and uncertainty; decoding a shape never grants permission to use it\.

So that clients need compute nothing, every command answer carries the server\-held command digest and a recovery instruction \(look up, resend allowed or do not resend\), and whether a route permits an exact resend is contract data per route and caller\. The lookup by identity still needs three answers designed: an identity the server has never seen, how long an identity is kept, and a lookup answered after a restore\.
