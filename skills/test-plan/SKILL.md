---
name: test-plan
description: Create the minimum sufficient test plan to verify that a feature works as intended, grounded in its implementation plan and branch changes. Use before implementation or as the planning phase of end-to-end verification.
---

# Test Plan

## Inputs

- `[IMPLEMENTATION_PLAN]`: the plan to implement, supplied directly, in the conversation, or through a referenced document.
- `[BRANCH]`: the target branch. Default to the conversation's checkout branch, or the main checkout's current branch when there is no separate conversation checkout.
- `[BASE]`: the base branch. Default to the repository's configured default branch, resolved from remote HEAD or available repository metadata.

Create only the tests necessary to determine whether the feature works as intended. Keep their number and nature proportional to the feature's observable behavior and acceptance criteria. Plan only; do not execute tests, implement changes, switch branches, or modify files or services. Write a plan artifact only when requested.

## Workflow

1. Read applicable `AGENTS.md` files and the documents they require. Resolve the implementation plan and extract its objective, acceptance criteria, affected workflows, and relevant failure cases. Ask focused questions if missing or contradictory information prevents defining expected results; do not invent product decisions.
2. Resolve `[BRANCH]` and `[BASE]` to commit SHAs and compute their merge base. Report the resolved refs. If a default cannot be determined unambiguously, ask for it. Inspect `git diff <merge-base> <branch-sha>` without changing checkouts. A missing implementation diff is valid before implementation: use the plan and current architecture, clearly distinguishing proposed changes from implemented behavior. If changes differ from the plan, make the discrepancy visible and clarify which behavior belongs to the feature; additional changed files do not automatically justify additional tests.
3. Trace the feature's workflows, directly involved dependencies, contracts, and relevant existing tests. Use CodeGraph first when the repository is indexed. Investigate shared code only as needed to understand whether the feature works. Include an existing behavior in regression coverage only when it is part of the feature's workflow or a concrete change could prevent or alter the feature's intended behavior. Sharing a component alone does not justify testing other features or expanding into a general regression audit.
4. Select the minimum sufficient set of tests covering the feature's acceptance criteria. Start with its primary user workflow; let one test cover multiple criteria when its observable results establish them. Add another test only for a distinct required behavior or a concrete failure that could make the feature work incorrectly and is not already covered. Include edge cases or failure paths only under that same criterion, rather than generating a checklist of hypothetical risks. Reuse existing tests and choose the simplest suitable layer; cover the same behavior at multiple layers only when each detects a distinct necessary failure. Keep performance, load, security, compatibility, and other specialized testing out of scope unless required by the feature's acceptance criteria or a concrete defect affecting its operation. When invoked by another skill, retain this minimal scope; for `e2e`, prioritize essential manual application workflows.
5. Describe each test with a stable ID, the criterion or regression risk it covers, prerequisites and test data, concrete steps or an existing test reference, and observable expected results. Identify the appropriate layer (manual end-to-end, unit, integration, or another existing layer). Name commands and paths only when verified in the repository; file-based commands must target one exact file each, and type checking must target one application or library per command. Record execution blockers without claiming the tests ran.
6. Check that every acceptance criterion has coverage. For each proposed test, ask whether removing it would leave a distinct required behavior or concrete feature failure unverified; if not, remove or combine it. Stop adding tests once the feature's required behavior is sufficiently covered. Use neither a fixed quota nor an exhaustive matrix of roles, inputs, browsers, or states without a feature-specific reason. Make essential coverage gaps and unresolved expectations explicit; limit conclusions to the feature behavior covered rather than claiming the application has no regressions.

## Deliverable

Return a concise, actionable test list with:

- The objective, scope, and resolved branch/base refs and merge base.
- The minimum necessary tests, with the details from step 5 and a brief reason each is needed to verify the feature. Separate essential regression checks only when any qualify.
- A compact mapping from the feature's acceptance criteria and any essential regression risks to test IDs; one test may cover several criteria.
- Prerequisites, blockers, and any coverage limitations or assumptions.

All listed tests are proposed, not executed. When called from `e2e`, hand this list back to that skill for execution and reporting.
