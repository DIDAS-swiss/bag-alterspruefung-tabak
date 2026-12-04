---
title: Test plan
---

# Test plan

Each participant documents its test in a test plan (Annex A to the participation
terms), completed with DIDAS and confirmed by both before the test starts. The host
organisation receives it for information. Template:
[Test plan](templates/test-plan.html).

| Part | Content | Completed by |
|---|---|---|
| Table 1 | 13 areas: subject and procedure, period and stages, principles, parties, processes and operation, test group, metrics, risks, exit plan, communication, joint review, deviations from current law, next steps | participant |
| Table 1a | industry standard or sector governance framework, if one is developed | participant |
| Table 1b | assessment per principle of the host organisation | participant |
| Metrics | baseline, target and result per metric, delivered weekly in aggregated form | participant |
| Joint review | cadence and form of the reviews with DIDAS | participant |
| Trust flow mapping | iterative, with governance swimlane | participant |
| Review checkpoints | requested and stored data, deletion, verifier governance, trust and status, binding and keys, wallet, data flows to third parties, onboarding, components, integrity of the flow | DIDAS, in the joint review |

1. A test is registered with the form "Test plan".
2. Tests with real personal data require an approved
   [test concept for personal data](templates/test-concept-personal-data.html).
3. After the test, the tables are updated with the result. Results that justify a
   higher stage of a use case are stored as evidence under `contributions/evidence/`
   (spec §6a.3).

## Principles of the host organisation

The test plan assesses each procedure against the principles and guardrails of the
FOPH (Table 1b of the [test plan](templates/test-plan.html)): reliable; choice of
procedure by the industry; e-ID recommended, private credentials allowed;
data-minimising, only «age_over_18»; no one is excluded; future-proof. Guardrail: no
biometric face matching, except locally in a vending machine without cloud and
without storage.

Test phase planned until 19.2.2027.

## Registered tests

[Open test registrations](https://github.com/{{ site.data.gen_instance.instance.repository }}/issues?q=is%3Aissue+label%3Atest)
