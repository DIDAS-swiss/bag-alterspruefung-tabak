---
id: kita-eligibility
title: Verify eligibility and amount for a childcare voucher
version: c43de0b1c286
contexts: []
sectors:
- '84'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#kita-eligibility
changed: '2026-11-23'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22kita-eligibility%22
verifier: ''
verifier_question: ''
evidence: documented need
credentials:
- swiss-e-id
- residence-confirmation
- household-composition-credential
- salary-employment-confirmation
- income-asset-bracket-tax
- childcare-contract-confirmation
- childcare-voucher-entitlement
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

A residence municipality deciding a childcare voucher needs household, income and asset, employment-level and childcare-contract information. In Bern (kiBon), household income must be below CHF 160,000 (CHF 170,000 from 1.8.2026), parents of pre-school children need minimum employment levels, and the income also sets the voucher amount. Parents enter and upload this today. Issuer-signed attestations could supply it, at the detail the scheme needs to calculate the amount.
