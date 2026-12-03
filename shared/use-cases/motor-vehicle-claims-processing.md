---
id: motor-vehicle-claims-processing
title: Verify a garage's repair assessment for a collision claim
version: c43de0b1c286
contexts: []
sectors:
- '65'
- '84'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#motor-vehicle-claims-processing
changed: '2026-11-23'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22motor-vehicle-claims-processing%22
verifier: ''
verifier_question: ''
evidence: hypothesis
credentials:
- repair-assessment
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

For a collision (own-damage) claim under a motor policy, the insurer already holds the policy and vehicle data but receives the repair cost from outside, typically as a garage's estimate. A garage could issue its repair assessment as a signed attestation that the insurer authenticates. The insurer would still decide coverage, liability and the settlement amount separately: the attestation proves origin, not that the damage arose as reported.
