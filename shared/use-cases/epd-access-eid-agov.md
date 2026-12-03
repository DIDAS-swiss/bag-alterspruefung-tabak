---
id: epd-access-eid-agov
title: Verify identity when opening an electronic patient record
version: c43de0b1c286
contexts: []
sectors:
- '86'
- '84'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#epd-access-eid-agov
changed: '2026-11-23'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22epd-access-eid-agov%22
verifier: ''
verifier_question: ''
evidence: design
credentials:
- swiss-e-id
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

An EPD reference community (later the national E-GD community) must establish that the person opening a record is the patient or an authorised representative, and link them to the right record. BAG describes record opening as costly today. An e-ID presentation through AGOV could support the identity verification; record matching and the authentication used for later access are separate questions that the EGDG ordinances settle.
