---
id: sbb-disability-card-fares
title: Verify entitlement to a reduced transport fare
version: 90ef613adaaa
contexts: []
sectors:
- H
- '84'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#sbb-disability-card-fares
changed: '2026-12-03'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22sbb-disability-card-fares%22
verifier: ''
verifier_question: ''
evidence: hypothesis
credentials:
- swiss-e-id
- disability-fare-entitlement-iv-card
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

When a traveller orders the reduced General Abonnement for travellers with a disability, SBB or another public transport sales point must establish that the traveller meets the fare's eligibility rule (SBB names holders of an «IV-Ausweis» and wheelchair users). A minimal attestation from an accepted body could disclose only that entitlement, without diagnosis details. The current rule, the accepted proof and its issuer are not yet confirmed.
