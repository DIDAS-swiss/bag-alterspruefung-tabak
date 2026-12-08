---
id: fishing-licence
title: Verify a fishing permit during inspection
version: 90ef613adaaa
contexts: []
sectors:
- '84'
- R
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#fishing-licence
changed: '2026-12-03'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22fishing-licence%22
verifier: ''
verifier_question: ''
evidence: documented need
credentials:
- fishing-permit-fischerpatent
- proof-of-competence-sana
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

At the water, a fishery warden must check that the angler holds a valid permit for that water and period and, where the permit scheme requires it, a recognised proof of competence (SaNa). In Zurich anglers may already show both 'physically or digitally' (since 18.12.2025). Permit and SaNa attestations in a wallet could support this check; the warden must be able to judge validity and revocation when offline.
