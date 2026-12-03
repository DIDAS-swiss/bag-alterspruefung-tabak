---
id: death-certificate-digital
title: Submit a medical death notification
version: c43de0b1c286
contexts: []
sectors:
- '84'
- '86'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#death-certificate-digital
changed: '2026-11-23'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22death-certificate-digital%22
verifier: ''
verifier_question: ''
evidence: documented need
credentials:
- swiss-e-id
- medical-death-certificate
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

When a death is reported, the civil registry office must check the doctor's medical certificate submitted by the institution or person obliged to report it within two days. A doctor-issued digital attestation could support that handover, disclosing only the fact, date and place of death. A direct transmission to the registry may be simpler; the later civil-status death record is a separate attestation.
