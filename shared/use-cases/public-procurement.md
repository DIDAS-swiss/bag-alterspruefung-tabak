---
id: public-procurement
title: Verify supplier evidence for a public tender
version: c43de0b1c286
contexts: []
sectors:
- '84'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#public-procurement
changed: '2026-11-23'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22public-procurement%22
verifier: ''
verifier_question: ''
evidence: documented need
credentials:
- debt-enforcement-extract
- tax-and-social-insurance-payment-confirmations
- organisation-identity
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

A contracting authority decides whether a supplier meets the participation conditions of one tender. It needs current confirmations from the tax, VAT and social-insurance bodies and a detailed debt enforcement extract, today collected as signed documents per tender and checked by hand. The supplier could present them as verifiable credentials; the authority would still apply the tender's own freshness rule and check the content against its conditions.
