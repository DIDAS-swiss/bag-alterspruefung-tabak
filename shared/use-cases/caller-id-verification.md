---
id: caller-id-verification
title: Verify an organisation's authority to place a call
version: 90ef613adaaa
contexts: []
sectors:
- K
- '84'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#caller-id-verification
changed: '2026-12-03'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22caller-id-verification%22
verifier: ''
verifier_question: ''
evidence: hypothesis
credentials:
- organisation-identity-number-authorisation-credent
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

A call recipient, or the terminating telecom provider, must decide whether a call that claims to come from an organisation such as a police corps is genuine. Existing measures mark and block foreign calls carrying Swiss numbers. DIDAS proposes a complementary organisational credential showing authority to use the number; it would need an issuer and a signed assertion bound to the live call through network integration.
