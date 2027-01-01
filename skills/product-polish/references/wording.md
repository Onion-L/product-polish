# Product copy and messaging

Fix wording that can lead to a wrong decision before tightening prose. For copy-only work, preserve flows, interactions, API contracts, and business meaning. Report mismatches between requirements and behavior separately. Never hide a defect by changing its description.

## Trace one action

1. Find the source of the displayed text. Check neighboring screens, locale files, and callers of shared messages. Use the product's existing name for the same object. A local edit must not inadvertently change shared strings elsewhere.
2. Follow the handler, request, and response. Confirm the affected object, scope, timing, reversibility, and final outcome. Distinguish "Submit job," "Job accepted," and "Job complete." With only a screenshot, qualify recommendations that depend on unseen behavior.
3. Read the entry point, title, buttons, pending message, result, failure, and recovery instructions together. Use consistent verbs for the same action. At each step, ask what the user can do next.

## Choose precise words

| Current wording or problem | Verify first | Possible wording |
| --- | --- | --- |
| "Delete user" | Does this end membership in one project while leaving the account intact? | "Remove from project." Reserve "Delete account" for actual account deletion. Use "Archive" when items move to recoverable storage. |
| "OK" | Does it save changes, send an invitation, or close an autosaved view? | "Save changes," "Send invitation," or "Done," respectively. |
| A switch label contains a double negative | What actually happens in the on state? | "Renew automatically" if on enables renewal. Removing a negative from an inverted setting can reverse its meaning. |
| "Cancel" beside "Cancel subscription" | Does closing preserve the current subscription? | "Keep subscription" and "Cancel subscription." Explain when access ends under the actual policy. |
| "Learn more" or an unlabeled icon | Check the destination, action, and row object. | "Compare plans" for a link. Give an icon button an accessible action name such as "Rename quarterly report." |
| Field name appears only as a placeholder | Can people identify the field and unit after typing? | Keep the label visible and use the placeholder for an example. Report structural changes separately when the scope is copy only. |
| "Invalid input" | Does validation identify a specific constraint? | "Names can contain up to 30 characters. Shorten the name and save again." Use the actual limit. |
| "Upload failed" | Which items succeeded or definitely failed? Is a partial retry supported? | "9 photos uploaded, 3 failed." Show "Retry 3 photos" only if that action exists. |

## Keep results trustworthy

- Carry the action verb through the sequence, such as "Save changes" to "Saving..." to "Saved." A job ID alone supports a submission message. Offer progress tracking, undo, or retry only through working actions.
- Name the failed step and give a safe, available next step. Avoid guessing at network or permission problems. If a write timed out with an unknown outcome, direct the user to check the record before submitting again. Keep stack traces, internal identifiers, and sensitive data out of user-facing errors.
- For permanent deletion, bulk changes, or actions visible to others, name the object, count, and actual loss. Label both possible outcomes. Consider immediate action with undo for low-risk, reversible operations. Change confirmation behavior only when the flow is in scope and the system supports it.

## Chinese and multilingual copy

Retain object names when they remove ambiguity. Cut repeated headings, unnecessary honorifics, and redundant uses of "successfully." Use short phrases for labels and natural sentences for explanations. Follow the project's conventions for address, punctuation, and terminology in each language. Reuse the existing translation system. Keep messages whole, use named parameters, and preserve interpolation, plural forms, dates, and currency formats. Avoid new dependencies for copy changes.

## Verify

Read buttons and links in isolation. Can you predict the result? Compare the messages with one successful and one failed action. Test long names, longer translations, and zero, one, and multiple items. Check truncation, ambiguity, and duplicate announcements. Report the scenario, original text, revision, and rationale. Shorter wording alone cannot establish faster comprehension.
