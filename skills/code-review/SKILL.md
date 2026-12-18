---
name: code-review
description: Review a diff, PR, stack, or work in progress against project standards and feature requirements independently. Use for /code-review, security and performance reviews of changes, or a product-aware review with a REFERENCE guide.
---

# Code review

Review first. Keep the checkout, index, commits and external comments unchanged. Only apply fixes the user later selects.

## Inputs and scope

Use `/code-review <scope> REFERENCE=[REFERENCE] [-- paths...]`. Replace `[REFERENCE]` with the project guide's path or supplied document. For example, `/code-review working REFERENCE=docs/product-knowledge.md`. Accept a separate ticket or specification in the request.

- Resolve paths relative to the repository root. Read the guide before assessing behavior. Extract vocabulary, constraints, design criteria and recovery rules. If omitted, use a guide explicitly designated by the project. If missing or inaccessible, request it and continue independent checks, naming the gap. Never assume the example path exists.
- Ask for a comparison point if the request or PR leaves it unclear. Verify Git context, refs, merge base where required, and path filters before dispatch. Report invalid inputs and stop. Use the same scope for the patch and file inventory, including renames and deletions.

| Scope | Evidence |
| --- | --- |
| Base ref | Compare its merge base with HEAD to the working tree using `git diff --merge-base <base>`. |
| PR or named branch with base | Compare the merge base to the exact head SHA. Exclude local edits. |
| A..B | Compare the two resolved commits directly. |
| staged | Use `git diff --cached` and read the index. |
| working | Use `git diff HEAD` for staged and unstaged edits. |
| stack | Inspect each open layer's recorded base and head, trunk first. Note stale bases. Never rebase. |

Apply path filters after `--`. For working tree comparisons include matching untracked files from `git ls-files --others --exclude-standard`. Skip empty layers. If nothing remains, report the empty scope and stop.

## Establish evidence

Read applicable repository instructions, coding standards, area conventions and nearby READMEs at the reviewed revision. Follow the project's code discovery rules. For each new or changed component, helper, schema, service, state or pattern, record the closest existing implementation and differences in ownership, defaults, failure behavior and consumers. Search both the owning module and shared code before recording no match. Trace affected callers, other writers, background jobs and repair paths, including unchanged ones.

Use the user's explicit specification first. Otherwise follow issue links in the PR or commits, then look for a matching feature document in the repository. Ask about ambiguous or missing requirements. A guide counts as a specification only where it explicitly defines the requested behavior. Never derive intent from the implementation.

## Independent reviews

Keep Standards and Spec independent. When delegation is supported and permitted, assign a fresh read-only reviewer to each available axis. Otherwise run separate passes yourself. Supply the original request, scope, diff, file list, reference comparisons, guide, applicable sources and the relevant instructions below. Exclude author conclusions and other reviewers' findings. Reviewers must inspect evidence directly, return findings only, and never invoke this skill recursively, delegate further, edit files or run automated checks. Complete a failed pass locally or disclose the gap.

### Standards

Start with the diff. For every added or modified behavior, including new files, changed defaults and removed checks, verify both security and resource limits even when the request mentions neither. Complete each applicable pass regardless of findings elsewhere.

1. Anchor the review to the changed line. Identify the protection or resource bound the behavior requires. Compare the previous and current implementations. For entirely new behavior, use the owning contract and comparable paths.
2. Check the effective control in code and the regression assertions that protect it. Include changes that make an unchanged operation reachable from a new caller. A missing local check may be enforced upstream. A passing happy-path test alone leaves denial and limit handling unverified.
3. Record each applicable control as preserved, introduced, weakened, missing or unverified. For example, if a new list operation accepts a page size, verify that the server enforces the documented maximum before fetching records and that a boundary test checks the resulting work.
4. Report confirmed regressions and missing required protections at the line that introduced them. Cite the expected guarantee, observed difference, affected behavior and smallest corrective test. Keep unsupported concerns under open questions and unrelated existing defects outside the diff review.

Run the following passes against that inventory.

1. **Shared code and DRY.** Identify every edit to reused code and list affected consumers. Block it as **Must-fix** unless evidence shows either a meaningful reduction in coupling for a concrete reason or that the shared change is the best way to deliver the feature. Compare a local implementation, composition and the shared change against actual contracts, cost and regression risk. Record which exception applies and why. Convenience alone fails. Check defaults and existing callers even when an exception applies. Trace equivalent business rules, validation, queries and transformations across files. Reuse a single owner for the same invariant. Similar syntax with different semantics does not justify coupling features.
2. **Correctness and edge cases.** Trace inputs to stored state, output and side effects. Derive boundary cases from reachable states, including empty input, permission changes, concurrent updates, duplicate delivery, cancellation, partial success and recovery after timeouts. Check transaction boundaries and swallowed errors. For each material risk record the trigger, expected outcome, actual path and consequence.
3. **Security.** Apply the security review below to each affected trust boundary.
4. **Performance and resource use.** Apply the optimization review below to each affected execution path.
5. **Project conventions and simplicity.** Compare contracts, types, naming, module boundaries, dependencies and error handling with documented rules and nearby implementations. Audit changed prose and any instructions made stale. Flag unnecessary states, speculative options, forwarding wrappers and abstractions that obscure ownership. Cite the rule or label the concern as a judgment with a concrete cost. Project conventions take precedence over generic preferences. Skip purely mechanical lint issues.
6. **Test coverage.** Map changed outcomes and edge cases to actual assertions. Check that tests would detect regressions in observable results, side effects and recovery. For each gap give a failing scenario and the assertion needed. Distinguish absent coverage from tests that were never run.
7. **UI and design.** Compare affected screens with supplied designs, tokens, components and analogous flows. Check hierarchy, spacing, typography, contrast, responsive layouts, keyboard navigation, focus, long content and loading, empty, error and success states. Inspect rendered evidence at relevant viewport sizes when available and authorized. State which visual or interaction checks remain unverified when only source is available.

#### Security review

For each changed entry point, identify the actor, trusted identity source, controlled inputs, protected data or operation and required permission. Trace the path through middleware, services, storage and downstream jobs. Verify existing controls before reporting a gap.

- Check authentication, session lifetime and server-side authorization for the action, object, fields and tenant. Include indirect relationships, bulk operations, exports and background work. Confirm that denied operations leave sensitive state unchanged.
- Check input schemas, parameterized queries, output encoding and safe handling of files, paths, commands and outbound URLs. For browser changes inspect cookie settings, cross-origin access and protections for state-changing requests.
- Trace secrets and personal data through responses, client bundles, logs, exceptions, telemetry and caches. Redact values in all evidence. Review changed permissions, configuration and dependencies. Verify version-specific claims against the resolved version and an authoritative advisory.
- Check webhook authenticity, payload integrity and duplicate delivery. Verify that ownership, prices, quotas, approvals and transitions remain authoritative on the server under concurrent requests, stale state, retries and partial failures. Check limits on input size and work triggered per request.

For each finding, identify the violated invariant, required privileges, affected asset, evidence that existing controls are insufficient and a regression assertion covering both allowed and denied behavior where applicable. Distinguish integrity failures from unauthorized access. Keep verification local and non-destructive. Never probe live systems or expose credentials.

#### Optimization review

Compare the base and reviewed revision under the same representative workload. State assumptions about input size, frequency, concurrency and limits. For a new operation, compare with the closest existing implementation or a concrete alternative with equivalent behavior.

- **Database.** Trace ORM calls to SQL where available. Count round trips and rows read or returned as cardinality grows. Inspect N+1 queries, joins, filters, projections, pagination, redundant writes and transaction duration. Check existing indexes and available query plans before recommending an index. Account for write and storage costs.
- **Application and workers.** Check repeated scans, allocations, blocking work, retained resources and redundant network calls. Bound memory, batch size, queue growth, concurrency, timeouts and retry amplification. Compare throughput with downstream capacity. Verify backpressure, cancellation, idempotency and recovery.
- **Frontend.** Trace initial load and frequent interactions. Check request waterfalls, duplicate fetches, transferred bytes, unnecessary renders, large lists and cleanup of listeners or timers. Use available traces or profiles to identify the expensive step.
- **Trade-offs.** Recheck authorization scope, freshness and invalidation for caches. Verify that batching or parallelism preserves ordering, isolation, failure handling and resource limits.

For each recommendation, show the cost driver, baseline, changed cost, expected benefit and a repeatable check. For example, derive query counts for a page of N records and propose a query-count assertion. Label estimates separately from measurements. When impact depends on missing runtime data, identify the trace, plan or benchmark needed and keep the claim open. Skip speculative micro-optimizations.

### Spec

Map each explicit acceptance criterion to its source location, implementation path and observable evidence. Classify it as met, partial, missing, incorrect or unverified. Trace the complete user journey across layers, including specified failure and design states. Identify behavior outside the agreed scope with evidence of the boundary. Cite the requirement and the conflicting code or expected integration point. If no specification is available, mark Spec unassessed and complete Standards.

## Verify findings and fixes

Recheck each claim against the exact revision. Keep introduced or worsened problems and omissions attributable to the change. Sweep related paths for repeated instances. Assign stack findings to the earliest responsible layer. Deduplicate within each axis, cross-link related issues across axes and preserve all substantiated findings. Separate open questions from defects.

Give each finding a stable ID. Design the smallest exact candidate patch in memory, grouping inseparable fixes. Review each resulting diff alone and then together against the same passes, callers and requirements. Revise unresolved fixes or regressions for up to three rounds per group. Keep unsafe or uncertain fixes visible as **Needs investigation** and exclude them from selection. Never claim an unexecuted patch passed tests.

## Report and follow-up

Lead with findings in separate `## Standards` and `## Spec` sections. Within each, order by impact as **Must-fix**, **Should-fix** or **Optional**. Include ID, layer if applicable, file and line, rule or requirement evidence, trigger, impact, proposed fix and selection status. Within Standards, summarize security and performance coverage separately, even when clean. Name the paths checked, available evidence and gaps, or explain why a pass does not apply. State when a reviewed axis has no findings. Close with the highest-impact issue per axis separately, scope, checks performed, missing evidence and selectable IDs. Never combine the two verdicts.

Apply only explicitly selected groups. Recheck the actual diff and run the narrow relevant checks under project rules, sequentially, one exact test file or one typecheck project per command. Report failures and remaining uncertainty. Seek approval before expanding scope, committing or publishing.
