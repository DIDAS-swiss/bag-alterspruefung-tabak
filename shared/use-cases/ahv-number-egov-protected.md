---
id: ahv-number-egov-protected
title: Use an authorised AHV claim for record matching
version: c43de0b1c286
contexts: []
sectors:
- '84'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#ahv-number-egov-protected
changed: '2026-11-23'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22ahv-number-egov-protected%22
verifier: ''
verifier_question: ''
evidence: design
credentials:
- swiss-e-id
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

An authority entitled to use the AHV number systematically (AHVG Art. 153c) could request the protected AHV claim from a person's e-ID to match that person to its records in one defined procedure. The wallet releases the claim only to verifiers holding a protected-verification authorisation (swiyu Trust Protocol 2.0). No specific authority procedure has yet been named; this entry describes the enabling pattern.
