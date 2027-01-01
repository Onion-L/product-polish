# Product Polish

A manually invoked skill for improving an existing product. Pick a page, component, user flow, or set of UX concerns. The agent records the starting behavior, proposes a fix, implements it, and compares the result under the same conditions.

## Install

Install in the current project with the [Skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add Onion-L/product-polish
```

To make it available across projects for your user account, add `-g`.

```sh
npx skills add Onion-L/product-polish -g
```

## Use in Codex

Invoke `$product-polish` on its own to choose one or more areas. The skill waits for your selection before scanning. You can also specify the scope directly.

```text
$product-polish Settings page, 3 + 4 + 7, review only.
```

```text
$product-polish Improve the export dialog. Check keyboard navigation, failed submissions, and whether the status text matches the actual job state.
```

| Choice | Area |
| --- | --- |
| 1 | Visual design and typography |
| 2 | User flows and information architecture |
| 3 | Control selection and interaction |
| 4 | Form input and feedback |
| 5 | Motion and gestures |
| 6 | Mobile and accessibility |
| 7 | Product copy and messaging |

With a clear scope, the agent proceeds through implementation and verification by default. Use **review only** for prioritized findings without file changes, or ask the agent to wait for approval after proposing a plan.

The report compares each issue before and after the change, explains the trade-off, and separates measurements from expected benefits. See the [skill instructions](skills/product-polish/SKILL.md) for the full workflow.
