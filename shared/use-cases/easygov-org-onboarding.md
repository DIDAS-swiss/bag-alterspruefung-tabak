---
id: easygov-org-onboarding
title: Verify representation of a business in EasyGov
version: c43de0b1c286
contexts: []
sectors:
- '84'
source: DIDAS-swiss/use-case-repository:intake/2026-11-didas-use-case-backlog-v2.csv#easygov-org-onboarding
changed: '2026-11-23'
kind: use-cases
stage: signal
link: https://github.com/DIDAS-swiss/use-case-repository/issues?q=is%3Aissue+label%3Ause-case+%22easygov-org-onboarding%22
verifier: ''
verifier_question: ''
evidence: hypothesis
credentials:
- swiss-e-id
- organisation-identity-credential-uid-commercial-re
- mandate-representation-credential
glossary: []
trust_flows: []
change_form: https://github.com/DIDAS-swiss/use-case-repository/issues/new?template=change-entry.yml
---

Before enabling a business's procedures, EasyGov must establish which registered business a user may represent. Today users connect to a company through an onboarding process that requires a UID listed in the UID register. Proposed: the acting person identifies with the e-ID and presents evidence of authority, such as commercial register signatory status or a mandate; a UID identifies the organisation but is neither a login nor a mandate.
