---
id: agov-login-eid
title: Use the e-ID to verify identity and log in with AGOV
version: 90ef613adaaa
contexts: []
sectors:
- '84'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#agov-login-eid
changed: '2026-12-03'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22agov-login-eid%22
verifier: ''
verifier_question: ''
evidence: prototype
credentials:
- swiss-e-id
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

A federal, cantonal or municipal online service must decide whether a user may access it at the identity assurance it requires. AGOV can verify an account holder's identity with the e-ID, after which the account counts as substantially identity-verified, and can also accept the e-ID directly as a login factor. Each connected service still defines the assurance level and any further attributes it needs.
