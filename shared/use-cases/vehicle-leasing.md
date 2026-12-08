---
id: vehicle-leasing
title: Verify applicant evidence for a private vehicle lease
version: 90ef613adaaa
contexts: []
sectors:
- '64'
- '65'
- '84'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#vehicle-leasing
changed: '2026-12-03'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22vehicle-leasing%22
verifier: ''
verifier_question: ''
evidence: documented need
credentials:
- swiss-e-id
- residence-confirmation
- debt-enforcement-extract
- salary-employment-confirmation
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

A leasing company deciding on a private vehicle lease must check the lessee's creditworthiness before concluding the contract and may ask for a debt enforcement extract and proof of salary (KKG Art. 29, 31). Today applicants upload documents or self-declare. The applicant could present the e-ID and accepted residence, debt enforcement and income credentials; the creditworthiness assessment stays with the lessor, and insurance and registration follow as separate processes.
