---
id: carsharing-learner-permit
title: Verify eligibility for learner-driver carsharing
version: c43de0b1c286
contexts: []
sectors:
- H
- '84'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#carsharing-learner-permit
changed: '2026-11-23'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22carsharing-learner-permit%22
verifier: ''
verifier_question: ''
evidence: hypothesis
credentials:
- swiss-e-id
- learner-permit-elfa
- digital-driving-licence
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

A carsharing provider that admits learner drivers must check at registration a valid category B learner's permit, its own contractual conditions and, for customers under 18, representative consent. Cantonal road traffic offices already issue the electronic learner's permit (eLFA) to the swiyu wallet in an ASTRA pilot. The provider could verify it directly; the accompanying-driver requirement (SVG Art. 15) needs separate evidence.
