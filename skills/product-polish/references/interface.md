# Interface, layout, and devices

## Information architecture and layout

Identify what people need to see together to make a decision. Preserve the order and proximity of those elements. On narrow screens, try rearranging them before collapsing infrequently used information.

| Context | Prioritize | When space is tight |
| --- | --- | --- |
| Settings form | Name, current value, scope of effect, and control | Let descriptions wrap. Move actions to the next line while keeping them beside their field. |
| Search and lists | Current scope, active filters, results, and actions | Collapse secondary filters while keeping a summary and a way to clear filters visible. |
| Data table | Row identifiers, key metrics, units, and sort order | Move secondary details into a detail view. Keep columns that require direct comparison in one scrollable region. |
| Articles and documentation | Reading order, section anchors, and body column | Collapse the table of contents where needed. Constrain prose width and handle wide examples separately. |
| Product introduction | Specific use case, credible product demonstration, and next action | Preserve key content and actions. Reduce decoration that crowds the first screen. Avoid invented metrics or testimonials. |

Narrow the container gradually in a browser. Find the first width where a heading crowds an action, a column becomes too narrow, or text clips. Choose a nearby existing project breakpoint. Compare DOM order, reading order, and keyboard order.

## Theme, color, and icons

- Inspect the closest existing screen for semantic tokens covering text, backgrounds, interactions, danger, focus, and spacing. Equal values may serve different purposes. A warning color and a brand accent may evolve independently. Keep one-off adjustments local and consider shared tokens for recurring roles.
- Locate the most prominent color on the screen. If it competes across secondary tags, decorative icons, and primary actions, reduce the visual weight of secondary elements first. Check every supported theme, especially the effective background under translucent layers.
- Reuse the current icon family, stroke weight, and optical size. Align the visual centers of icons and text. Place small icons in larger buttons when needed. Hide decorative icons from assistive technologies. Give icon-only buttons accessible names and include the target object in repeated row actions.
- Use [WCAG 2.2 AA text contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) as a reference. Aim for at least 4.5:1 for regular text and 3:1 for large text. Essential [non-text cues](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) for controls and their states generally need at least 3:1 contrast. Give errors, selection, and increases or decreases a cue beyond hue alone.

## Visual hierarchy

- Zoom out to inspect major gaps and the most prominent elements. Do they correspond to the current task? Check which content each heading and description belongs to. If the hierarchy is unclear, adjust distance, alignment, and order before weight, size, and color. Keep related items close and leave more space between groups. Keep useful row lines when readers must track across dense tables.
- Test the shortest, longest, and missing values found in the product. Allow text containers to shrink and wrap. Truncate only when the full value remains accessible. Make essential information available without hover. Actions should remain identifiable with missing images, longer numbers, or a different language.
- Avoid adding a container, tag, and decoration to every row. Remove a layer temporarily. If the relationships remain clear, leave it out. Each color, border, and icon should solve a specific problem.

## Layout shifts and mobile behavior

- Replay a cold start and slow requests. Watch fonts, images, numbers, pending buttons, banners, and empty states as content arrives. Check whether a target moves just before a tap. Address the cause with explicit dimensions or aspect ratios, representative placeholders, stable digit widths, or matched fallback fonts. Avoid hiding or delaying the whole page to mask a shift.
- Compare the same viewport, cache, and network conditions. Record the displacement of specific elements, an additional wrapped line, or a missed tap. Distinguish deliberate expansion from unexpected movement caused by late data. A single button's displacement does not determine the page's CLS.
- Focus the last input on a narrow screen. Check the virtual keyboard, fixed bars, scrolling containers, and safe areas. Users must be able to scroll to errors and submit long forms. Restore page scrolling after closing an overlay. Preserve zoom. Report emulated and physical device tests separately.
- Confirm that all important actions are reachable in a sensible keyboard order. Focus must be visible and unobscured by fixed regions. Test accidental taps on adjacent icons. Use [WCAG target size guidance](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) to check whether a target contains a 24 by 24 CSS pixel square. Evaluate spacing and applicable exceptions for smaller targets.
- For ordinary vertically scrolling pages, check reflow at [320 CSS pixels](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html), then separately check [text resized to 200%](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html). Keep necessary horizontal scrolling local to elements such as wide data tables.
