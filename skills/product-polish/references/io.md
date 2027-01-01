# Input and feedback

Follow a real task through input, validation, submission, waiting, results, and recovery. Compare what the interface shows with client state and actual API behavior. Prioritize problems that force people to retype information, guess whether an action succeeded, hunt for an output, or start over after an error.

## Make input easier

- Determine which values the product already knows and which the user must supply. Reuse reliable context and expose editable defaults. Leave authorization, purchases, and irreversible choices to the user. Keep labels visible and show units, formats, and size limits near the relevant fields.
- Handle identifiers, postal codes, and verification codes as text to preserve leading zeros. Reserve number inputs for quantities that can be incremented or decremented. For numeric verification codes, consider `inputmode="numeric"` and `autocomplete="one-time-code"`. Match email and phone input types and autofill hints to their purpose. Test the on-screen keyboard, paste, clear, undo, and cursor position.
- Accept pasted text before normalizing it according to field rules. If a code allows grouping spaces, paste `048 291` and verify that the submitted value is `048291`. Avoid silently editing passwords, names, or tokens. Validate actual input rather than relying on keystroke filters.
- Enter may select a candidate during Chinese input method composition. Check `isComposing` and composition events to prevent early submission, duplicate searches, or truncated input. Preserve the project's multiline and send shortcuts and make them discoverable.
- Usually wait until blur or submission for the first error. Once an error appears, recheck during correction and clear it promptly. For remote validation, wait for a typing pause, ignore stale responses, and verify again on submit. Associate help and error messages with their fields using appropriate attributes such as `aria-describedby` and `aria-invalid`.
- Choose realistic test values based on actual constraints. Include empty values, zero, boundary lengths, duplicate names, long filenames, mixed scripts, missing optional fields, and relevant permissions. Pass data through normal validation, fixtures, or a mock API. Avoid fabricating outcomes by editing the DOM.

## Put results where people can use them

| Situation | Feedback | Retest |
| --- | --- | --- |
| Invalid input | Identify the problem and the next step beside the field. | Keyboard users can find the error. Correcting the value removes the stale message. |
| Search, filtering, or preview | Show active criteria and results in place. Make it clear when older data is still visible during an update. | Send A then B and let A finish last. The view should still match B. |
| No records yet or no filter matches | Give eligible users a creation action for the first case. Explain active filters and let users clear them for the second. | Clearing affects only relevant filters. Users without permission see no unusable action. |
| Quick success | Show the outcome in place. Add a short status message or toast if extra confirmation helps. | Focus stays stable and one event produces no duplicate notifications. |
| Long-running task | Keep task status discoverable. Show percentages only when measurable. Distinguish acceptance from completion. | Leave and return. Check the supported path to the task result. |
| Partial success or failure | Keep successful and failed items and the next step visible. Corrective information must outlast a transient toast. | Retry only failed items when supported. Avoid repeating successful operations. |
| Cancellation, connection loss, or timeout | Distinguish confirmed cancellation, failure, and an unknown outcome. Explain how to check, resume, or resubmit. | Disconnect and reconnect. Verify server state separately from whether the client stopped waiting. |
| Export, copy, generation, or streaming | Show the output, its completeness, and available actions such as download, copy, stop, or resume. | Open downloads and check copied text. Preserve partial output after interruption. Avoid forcing scroll to the bottom while the user reads earlier content. |

## Submit and recover

- An empty form should reveal what is missing. Usually allow a submission attempt and focus the first invalid field. If a button must be disabled, explain why and how to enable it. Check that clicks, Enter, and programmatic submissions share validation and submission logic. Prefer `requestSubmit()` for programmatic submission.
- Test desktop and a narrow screen such as 375px. Enter an invalid value and click submit directly. Check whether blur validation moves the button between pointer down and release. Help and errors can share reserved space. Allow long corrections to wrap. Keep border widths stable across states.
- Compare button position, size, and focus before submission, while pending, and after failure. Preserve the space and accessible name of a loading button so a spinner does not displace adjacent actions. When using `aria-disabled` to keep focus, guard the event handler against repeat activation.
- Acknowledge input immediately. Test double-clicks, repeated Enter presses, slow requests, and leaving and returning. Prevent duplicate writes while keeping unrelated actions available. Client-side guards alone cannot guarantee server idempotency. Check the status of a write with an unknown outcome before retrying.
- Roll back failed optimistic updates and preserve the user's edits. During rapid changes, an earlier failure must not overwrite a later success. Compare visible state, request counts, and persisted values after reload.
- Brief notifications work when the durable result is visible elsewhere. Keep anything users must choose, copy, or correct near the task. Announce meaningful status changes without stealing focus or reading every token. Update one notification per task when appropriate. Keep essential actions accessible after a countdown ends.
- For irreversible actions, name the object, count, and consequences. Make cancellation and execution unambiguous. Offer undo only when it works. Use local test doubles to verify that cancellation sends no write request.

## Compare outcomes

Use the same data for empty submission, rapid double-clicks or Enter presses, simulated failure, correction, and retry. Compare where focus lands, button movement, fields to re-enter, request counts, and results. If you verified only the request payload, leave the final server outcome unverified.

See [W3C form notifications](https://www.w3.org/WAI/tutorials/forms/notifications/), [status messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html), and [MDN on composition events](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/isComposing).
