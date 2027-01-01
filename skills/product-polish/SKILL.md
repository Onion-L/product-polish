---
name: product-polish
description: "Manual invocation only. Review selected parts of a product, propose improvements, implement them, and verify the results with before-and-after comparisons. Also supports review-only requests."
disable-model-invocation: true
---

# Product Polish

Make the selected task easier to complete. Preserve the product's identity, design system, and business rules. Explain the benefit through observable changes in the user's experience. The skill is self-contained and requires no network access or additional skills.

## Manual invocation and scope

Start only when the user explicitly invokes `product-polish`. Ordinary UI requests, mentions of this skill, and requests to explain or edit the skill do not start this workflow. Treat a reply to the scope question as part of the same invocation.

**If the user specifies a scope**, start directly. A project, page, flow, component, or area of improvement is enough. Examples include "member management," "all dialogs in this project," "from search to export," and "motion only." Honor the requested mode and exclusions.

**If the user gives no scope**, ask the question below and wait. This includes invoking the skill alone, saying "polish this" without a target, or specifying only "review mode." Never preselect an area from open files, the current page, or a previous task. Do not scan the project, run tests, or edit files before the user replies.

> What would you like to improve? Select all that apply.
>
> 1. **Visual design and typography** — Layout, spacing, hierarchy, type, and color
> 2. **User flows and information architecture** — Navigation, steps, dialogs, drawers, pages, and return paths
> 3. **Control selection and interaction** — Buttons, tabs, radio groups, checkboxes, switches, and hit areas
> 4. **Form input and feedback** — Validation, submission, loading, errors, and recovery
> 5. **Motion and gestures** — Transitions, press feedback, dragging, interruption, and smoothness
> 6. **Mobile and accessibility** — Narrow screens, touch, keyboard navigation, focus, and legibility
> 7. **Product copy and messaging** — Action labels, confirmations, errors, and consistent terminology
>
> Reply with `1, 3, 7`, `all`, or a description. Numbers alone apply those areas to the current project. You can narrow the scope further, for example, "Settings, 2+4, review only."

Use a native multi-select control with room for comments when available. If the interface allows only one choice or cannot show all seven, present the numbered list. Combine the selected areas and retain any earlier constraints. Never assume "all" without an explicit choice. Ask for the project location only if the target project is unclear.

## Scope and boundaries

- With a clear scope, complete the workflow by default. Respect instructions to review only, wait for approval after a proposal, or fix only named issues.
- When the user specifies both a location and an area, work at their intersection. "All dialogs in the project" covers the dialogs at every entry point. Leave unrelated page typography alone. Trace dependencies as needed. Prefer a local fix when changing a shared component would affect unrelated pages.
- With only screenshots or a read-only live page, analyze what is visible. If implementation is requested, look for the relevant source and a runnable environment. State what remains unverified.

Read the relevant sections before scanning. Use their checks to capture the baseline. Combine checks that follow the same path. References do not expand the user's scope.

| Area | Reference and focus |
| --- | --- |
| 1 | [Interface and devices](references/interface.md) and [typography](references/typography.md). Identify the reading context first. |
| 2, 3 | [Flows, navigation, and controls](references/decisions.md). For 2, examine steps and context. For 3, check semantics, hit areas, and keyboard behavior. |
| 4 | [Input and feedback](references/io.md). Trace values, requests, pending states, and recovery. |
| 5 | [Motion and gestures](references/motion.md). Check frequency, feedback, interruption, and performance. |
| 6 | [Interface and devices](references/interface.md) and [control behavior](references/decisions.md). Check narrow screens, touch, focus, and accessibility. |
| 7 | [Product copy](references/wording.md). Check handlers, states, and terminology. For copy-only work, preserve business logic and interactions. |

## 1. Scan and capture the baseline

1. Read project conventions, existing changes, and run and test instructions. Trace routes, navigation, components, events, and data to their uses. Identify design tokens, reusable controls, and existing motion patterns.
2. Define the user's starting point and success condition in one sentence. For a project-wide review, map entry points and key paths, then group them by shared implementation. Track which paths you inspected in source, exercised, or left untested. Sample typical and high-risk uses in each group. Expand coverage when behavior diverges. For a local task, follow only related paths.
3. **Before editing**, run the task with local or test data. Record the environment, initial and final states, steps, and reproducible issues. Capture matching screenshots for visual problems, short recordings, event sequences, or traces for motion, and failing cases for functional issues. Measure what matters, such as duplicate requests, fields to re-enter, overflow width, or where focus lands. Preserve existing workspace changes.
4. Select relevant edge cases such as narrow screens, keyboard input, slow requests, empty values, long content, repeated actions, and back navigation. Feed data through real component inputs. Use test doubles for destructive actions, payments, and outgoing messages. Keep private data and credentials out of evidence.

## 2. Choose and explain the approach

For each finding, identify the location, trigger, evidence, user impact, proposed fix, and acceptance check. Cite the file and line or symbol plus the call path for code issues. Give the page, viewport, and state for visual issues. Mark uncertain observations as unverified. Separate stylistic preferences from defects. Merge related findings by root cause and prioritize by impact.

- **P0** blocks a core task, loses data, or causes a serious unintended action.
- **P1** covers verified problems with functionality, accessibility, feedback, or frequent actions.
- **P2** covers local improvements that leave successful task completion intact.

Before implementing, send a brief progress update with the most consequential issue, chosen approach, and verification plan. If two options are viable, name the deciding factor and choose one. **Continue without waiting for routine approval** unless the user requested a pause. In review-only mode, stop here with prioritized recommendations, evidence, expected benefits, and checks. Leave files untouched and label expected outcomes as predictions.

## 3. Implement and review the changes

Make the supported, feasible improvements in scope. Reuse existing components, styles, and tests. Preserve data contracts, permissions, shortcuts, deep links, analytics, and unsaved input. Check callers when changing routes or shared controls. Flag work that requires a business rule change and continue with independent fixes.

After each group of changes, compare against the original workspace. **Review only your changes and their effects** in three passes. Keep these checks internal to the workflow.

1. **Correctness.** Check the user's goal against real call paths. Examine mutually exclusive states, response ordering, stale closures, rollback, and cancellation. Verify that updated copy matches actual behavior.
2. **Conventions and efficiency.** Compare with project rules and adjacent implementations. Check component boundaries, state ownership, duplicate requests, and redundant renders. Ground performance claims in an execution path or measurements.
3. **Reuse and simplicity.** Find existing components, functions, and translations. Identify reusable code by path and symbol. Remove duplication, needless wrappers, and unjustified caching introduced by the change. Avoid abstractions for one-off uses.

Fix regressions you introduced and recheck the affected paths. If a change cannot safely remain, revert your own affected edits and explain why. Leave unrelated pre-existing issues alone.

## 4. Check interactions and retest

- Check focus, pending states, and failures. For animation work, use [motion and gestures](references/motion.md) to decide whether motion helps. Test mid-flight reversal, rapid retriggering, and reduced motion. When motion is outside scope, check only for related regressions.
- Repeat the original browser task with the same starting point, data, viewport, and network conditions. Operate every changed control through its primary path and relevant failure paths. Look for counterexamples. Does removing a confirmation invite accidental actions? Does replacing a dialog with a page lose filters on return? Run the project's relevant type checks, lint, and tests.
- If an issue persists or the fix adds a new cost, adjust and retest. Revert your ineffective edits when necessary. Remove temporary mocks and debug controls. Inspect the final diff. Finish when the reproducible issues are resolved and related regressions have been checked. Leave the product unchanged if nothing warrants a fix.
- If the app cannot run, try existing examples, component previews, or targeted tests. If still blocked, make only changes supported by available evidence and specify the missing verification. Never fabricate baseline screenshots or measurements.

## 5. Report the comparison

Lead with how the task changed. Compare findings by severity and fold user-facing consequences of the three review passes into the relevant rows. A single small change can take one sentence. Follow the user's preferred format.

| Location or task | Before | Decision and reason | After | User benefit and evidence |
| --- | --- | --- | --- | --- |
| A specific step on a page | Trigger and observable behavior | Trade-off and chosen fix | Result under the same conditions | Step saved, error avoided, or other benefit, with the measurement or check |

Link available screenshots, recordings, or test records alongside the relevant finding. Distinguish **measured**, **confirmed in code**, and **expected** outcomes. Define measurement boundaries and conditions. A CSS duration describes a setting. A UI change alone cannot establish a conversion lift. Close with actual coverage, unverified items, trade-offs, and reasons for incomplete work where relevant. State sampling limits for project-wide reviews.
