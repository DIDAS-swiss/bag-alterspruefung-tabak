---
id: age-pos-alcohol-tobacco
title: Check age before selling restricted goods
version: 90ef613adaaa
contexts:
- bag-alterspruefung-tabak
sectors:
- '47'
- '56'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#age-pos-alcohol-tobacco
changed: '2026-12-03'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22age-pos-alcohol-tobacco%22
verifier: ''
verifier_question: ''
evidence: design
credentials:
- swiss-e-id
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

A shop, bar or club must check the product's age threshold before selling or serving it: 16 for beer and wine, 18 for spirits and tobacco, or stricter local rules. An accepted age-over claim from the e-ID, checked for example with the federal swiyu Check app, could support the decision without disclosing the full ID document. Staff must still confirm the presentation belongs to the buyer.
