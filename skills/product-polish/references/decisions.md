# Flows, navigation, and controls

Describe the user's intent with a verb. Are they going somewhere, switching content, setting a value, or performing an action? Check whether they need to keep context, go back, share a link, compare items side by side, or decide when changes take effect. Controls that look alike can have different semantics.

## Look for unnecessary steps

Trace the path from entry to a usable result as a sequence of actions, states, and next steps. Look for repeated input, reopening the same panel, leaving the task to look something up, and hunting for results after submitting. Remove intermediate screens that add no information and confirmations that merely repeat a button label. Preserve permission checks, required reviews, and confirmations that prevent real loss. Compare the required actions and cost of recovery for the same outcome. A shortcut that invites mistakes can cost more than it saves.

## Choose where content belongs

| What the task requires | Prefer | Verify |
| --- | --- | --- |
| Edit one local value while referring to nearby content | Inline editing or an expandable region | Editing, canceling, and saving preserve orientation and nearby actions. |
| Pick a few actions or parameters tied to a trigger | Action menu, selector, or anchored popover | Use menus for commands and form controls for values. Avoid viewport edges and restore focus on close. |
| Browse several records while keeping a list or reference visible | Side-by-side detail view or non-modal side panel on wide screens | Switching records keeps data separate, preserves filters and scroll position, and supports a clear return path on narrow screens. |
| Resolve a short decision before continuing | Modal dialog | The title, affected object, confirm action, and cancel action are clear. Focus moves inside, stays within the dialog, and returns on exit. Avoid stacked dialogs. |
| Work through a long task, multiple steps, drafts, refresh recovery, sharing, or independent history | Dedicated route or existing step-by-step flow | Deep links and refresh restore the right content. Back, cancel, and completion lead somewhere sensible. Check unsaved changes. |
| View one of several peer panels for the same object | In-page tabs | Switching panels does not submit data. Each tab is associated with its panel. Use side-by-side views or sections when comparison matters. |
| Visit an independent destination | A link with a real address or equivalent router link | Back, refresh, copying the address, and opening a new tab work. Preserve link semantics even if the design looks like tabs. |

A drawer determines placement. If the background must remain interactive, consider a non-modal panel. If background interaction must stop, provide full modal behavior. Give long forms enough room. Navigation links can use `aria-current="page"` for the active destination. In-page tabs can also sync to a URL. Choose semantics based on whether the user switches panels or navigates.

## Match the control to the intent

| User intent | Preferred control | Details |
| --- | --- | --- |
| Save, run a command, generate a file, or open a dialog | Button | Set `type="button"` on non-submit actions in a form. Use a link for a direct download of an existing file. |
| Switch the visible panel on the same page | Tabs with associated panels | Support left and right arrows in horizontal tab lists. Tab moves to subsequent content. Prefer manual activation with Enter or Space when switching triggers a slow request. |
| Choose one mutually exclusive value, such as an export format | Radio group, native select for many options, or combobox for search | A segmented visual style is fine. Keep options visible when comparison matters. Avoid checkboxes that deselect one another. |
| Make independent selections, accept terms, or choose values for later submission | Checkbox | For bulk selection, distinguish the current page from all results. Show a mixed state for partial selection. |
| Turn a setting on or off, usually with immediate effect | Switch | Keep its label stable. Restore the old state on failure and explain why. When a separate save is required, make pending edits clear. |
| Keep a toolbar mode active, such as bold formatting | Toggle button | Use a stable label and expose `aria-pressed`. Ordinary action buttons do not need this state. |
| Filter or sort one dataset | Single- or multi-select filters, sort buttons, or selectors | A filter changes query criteria. Horizontal placement alone does not justify tab semantics or tab keyboard behavior. |

Prefer the project's accessible components and native HTML. Verify the rendered role, name, selected state, keyboard behavior, and focus. A role alone cannot supply the interaction model. Confirm that the data model and API support selection, hiding, and deletion. Preserve the number of allowed selections and when changes take effect.

## Exercise every changed control

Try the original control first, then repeat the same checks after editing.

| Try this | Look for | Adjustment |
| --- | --- | --- |
| Click the edge of an icon, then its neighbor | Reliable hits without overlap or clipping by a parent | Keep the icon size and enlarge the button with padding. Aim for 44 by 44 CSS pixels for touch. Check spacing and accessibility separately in dense desktop UI. |
| Click a checkbox, its label, and the gap between them | Each click toggles once. An independent link in the row does not toggle the box. | Cover the selectable area with an associated `label`. Keep other actions outside it. Avoid double handling by the parent and input. |
| Use only the keyboard to enter, operate, exit, and return in reverse | Visible focus and appropriate behavior for Enter, Space, arrows, and Escape | Preserve native behavior and a visible `:focus-visible` outline. Return focus to the trigger or a sensible next target if the trigger is gone. |
| Open a form dialog on touch, close it, then reopen it | The keyboard leaves critical instructions and actions visible. Hidden panels cannot receive focus. | Focus the heading if reading comes first. Consider the first field for immediate typing. Use the component's built-in focus and dismissal options. |
| Switch rapidly or click again during a request | One action, stable neighboring buttons, and recovery after failure | Check actual event handling and element dimensions. For submission, repeat the [form checks](io.md). |

When wrapping components, verify that the underlying element still receives its accessible name, events, focus reference, form attributes, and state markers. Avoid nested buttons and duplicate keyboard or focus handling. Test desktop and narrow layouts. State when you used emulation instead of physical hardware.

## Example workflow

For a report export, link to export history if it has its own destination. Offer CSV and XLSX as radio options when only one format is supported. Use an independent checkbox for "Include headers" and a button for "Start export." Two options that depend on the current filters may fit inline or in a short dialog. A workflow with dozens of column mappings, previews, and drafts may deserve a dedicated page. Test cancellation, back navigation, and failure to confirm filters and configuration survive.

See the WAI-ARIA Authoring Practices for [dialogs](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/), [tabs](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/), [buttons](https://www.w3.org/WAI/ARIA/apg/patterns/button/), [radio groups](https://www.w3.org/WAI/ARIA/apg/patterns/radio/), [checkboxes](https://www.w3.org/WAI/ARIA/apg/patterns/checkbox/), and [switches](https://www.w3.org/WAI/ARIA/apg/patterns/switch/).
