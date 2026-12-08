---
id: salary-statement-lohnausweis
title: Verify salary figures for a specified year
version: 90ef613adaaa
contexts: []
sectors:
- '84'
- N
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#salary-statement-lohnausweis
changed: '2026-12-03'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22salary-statement-lohnausweis%22
verifier: ''
verifier_question: ''
evidence: documented need
credentials:
- lohnausweis-salary-statement-credential
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

A tax authority, or a lender assessing creditworthiness, needs the salary an employer paid in a given year. Every employer must issue the annual salary statement (Form 11), today on paper or as PDF. The employer could issue it as a credential the recipient authenticates. It covers one tax year, may be corrected later, and does not show current employment or disposable income, which need separate evidence.
