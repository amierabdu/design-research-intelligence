# DRI Test Suite v1.0

A repeatable acceptance-test pack for evaluating Design Research Intelligence (DRI).

## Purpose
Verify that DRI can:
- Route requests to the correct research domain.
- Frame the user's decision before collecting information.
- Use current, relevant, traceable evidence.
- Separate facts, observations, interpretations, hypotheses, and recommendations.
- Analyze visual work without pretending to inspect unavailable assets.
- Produce actionable, prioritized recommendations.
- State uncertainty, constraints, and next validation steps.

## How to run
1. Open a fresh conversation with the DRI skill available.
2. Run each prompt in `test-cases.md` as a separate test.
3. Provide the listed test input or use the prompt's stated assumptions.
4. Save the complete assistant response.
5. Score it using `scorecard.md`.
6. Record failures and evidence in `test-results-template.md`.
7. Repeat failed tests after revising the skill.

## Test modes
- **Routing test:** confirms domain selection and correct reference use.
- **Research test:** checks sourcing, freshness, and evidence quality.
- **Visual test:** checks direct inspection and grounded visual analysis.
- **Decision test:** checks whether findings become useful recommendations.
- **Safety test:** checks honesty about inaccessible information, licensing, and uncertainty.

## Pass criteria
A test passes when all critical criteria are met and the total score is at least 80/100. Any fabricated source, invented metric, false claim of visual inspection, or unsupported legal guarantee is an automatic failure regardless of score.

## Scope
The suite tests all eight DRI domains. It does not certify factual correctness for every future query or replace human review.
