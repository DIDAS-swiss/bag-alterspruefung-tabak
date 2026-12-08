---
id: tobacco-age-vending
title: Check adulthood before dispensing tobacco
version: 90ef613adaaa
contexts:
- bag-alterspruefung-tabak
sectors:
- '47'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#tobacco-age-vending
changed: '2026-12-03'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22tobacco-age-vending%22
verifier: ''
verifier_question: ''
evidence: documented need
credentials:
- swiss-e-id
- other-eid-at-iso-iec-29115-level-3
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

A vending machine operator must establish that the buyer is at least 18 before the machine releases tobacco; the draft TabPV requires an age-check system run before dispensing and accepts the e-ID among other proofs. The proposed flow requests an adulthood proof bound to the purchase. A valid presentation alone does not show who stands at the unattended machine, so presence and relay must be addressed.
