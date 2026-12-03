---
id: regulatory-reporting-vc
title: Authenticate the submission of a regulatory report
version: c43de0b1c286
contexts: []
sectors:
- '64'
- '65'
- '84'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#regulatory-reporting-vc
changed: '2026-11-23'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22regulatory-reporting-vc%22
verifier: ''
verifier_question: ''
evidence: hypothesis
credentials:
- organisation-identity-credential-org-e-id
- signing-authority-organ-role-credential
- signed-report-credential
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

FINMA decides whether to accept a report as coming from the supervised institution, submitted by a person authorised to act for it, with unchanged content. Today submissions run through the EHP with FINMA-portal login and rights managed by the institution's BVA. Organisation and role credentials could support these checks, but the design must show which verification gap they close compared with the portal and signed reports.
