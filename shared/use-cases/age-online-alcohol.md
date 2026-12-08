---
id: age-online-alcohol
title: Check age at online alcohol checkout
version: 90ef613adaaa
contexts:
- bag-alterspruefung-tabak
sectors:
- '47'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#age-online-alcohol
changed: '2026-12-03'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22age-online-alcohol%22
verifier: ''
verifier_question: ''
evidence: documented need
credentials:
- swiss-e-id
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

An online shop selling alcohol must establish that the buyer meets the threshold for the products in the basket (16 for beer and wine, 18 for spirits) and run an effective age-control system; a checkbox or a credit-card payment is not enough (BLV letter 2025/2.1). An accepted e-ID age-over claim could support the checkout decision. The shop defines which proofs it accepts and documents the system for self-control.
