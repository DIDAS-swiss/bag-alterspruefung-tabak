---
id: refugee-status-s-documents
title: Verify protection status S when applying for support
version: c43de0b1c286
contexts: []
sectors:
- '84'
- '64'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#refugee-status-s-documents
changed: '2026-11-23'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22refugee-status-s-documents%22
verifier: ''
verifier_question: ''
evidence: prototype
credentials:
- residence-confirmation
- swiss-e-id
- s-permit-ausweis-s-credential
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

When a person with protection status S applies for support, the cantonal or municipal social service (in Zurich e.g. AOZ) must establish that the applicant currently holds status S and, where relevant, is assigned to its canton or municipality. A status attestation issued by the competent authority could support that check, separate from identity assurance; a UZH/Ergon research prototype tested this. A fallback for people without a smartphone is needed.
