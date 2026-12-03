---
id: justitia-court-authentication
title: Verify identity and lawyer role for court-platform access
version: c43de0b1c286
contexts: []
sectors:
- '84'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#justitia-court-authentication
changed: '2026-11-23'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22justitia-court-authentication%22
verifier: ''
verifier_question: ''
evidence: hypothesis
credentials:
- swiss-e-id
- lawyer-register-entry
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

The justitia.swiss platform, through which court communication will run under the BEKJ, must identify each user and, for professional users such as lawyers, for whom electronic communication becomes mandatory, check the role claimed. DIDAS proposes the e-ID for identity verification, directly or through AGOV, and a lawyers' register credential for the role. Neither route is confirmed by the platform operator.
