---
id: residence-confirmation
title: Issue residence evidence for an external check
version: c43de0b1c286
contexts: []
sectors:
- '84'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#residence-confirmation
changed: '2026-11-23'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22residence-confirmation%22
verifier: ''
verifier_question: attestation
evidence: prototype
credentials:
- swiss-e-id
- residence-confirmation
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

A municipal or cantonal residents' office could issue a dated residence attestation from the residents' register that a person presents to a bank, landlord, employer or authority. Today offices such as Basel-Stadt issue electronic residence certificates on request. Each relying party must state which facts (municipality, full address, residence since) and what freshness its decision requires; acceptance must be established per verifier.
