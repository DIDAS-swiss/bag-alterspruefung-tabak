---
id: life-insurance-gwg-family-relations
title: Verify entitlement to a life-insurance benefit
version: c43de0b1c286
contexts: []
sectors:
- '65'
- '84'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#life-insurance-gwg-family-relations
changed: '2026-11-23'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22life-insurance-gwg-family-relations%22
verifier: ''
verifier_question: ''
evidence: documented need
credentials:
- swiss-e-id
- family-relationship-attestation-from-familienauswe
- death-certificate
- certificate-of-inheritance
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

Before paying a death benefit, a life insurer must establish the claimant's identity, that the insured person has died, and that the claimant falls under the policy's beneficiary clause, which may name a person, relatives or the heirs. Civil-status attestations (death, family relationship) or a certificate of inheritance could support those checks. Which evidence is needed depends on the clause; applicable AML duties at payout have not been checked.
