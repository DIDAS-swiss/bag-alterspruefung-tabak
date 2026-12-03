---
id: benefit-claims
title: Define one benefit-eligibility check using authority-issued facts
version: c43de0b1c286
contexts: []
sectors:
- '84'
- '65'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#benefit-claims
changed: '2026-11-23'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22benefit-claims%22
verifier: ''
verifier_question: ''
evidence: hypothesis
credentials:
- residence-confirmation
- swiss-e-id
- entitlement-benefit-decision
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

A benefit office deciding a social-benefit application needs eligibility facts such as residence in the competent municipality or an existing entitlement granted by another authority. DIDAS proposes that authorities issue such facts as revocable credentials the applicant presents. No particular benefit, deciding body or eligibility rule has been selected, so the exchange cannot yet be specified.
