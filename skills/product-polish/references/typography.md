# Typography diagnostics and CSS examples

Start with the closest existing project styles and actual content. Treat the numbers as starting points for comparison. Scope example CSS to the relevant component.

## Identify the reading context

| Context | Starting point | Check |
| --- | --- | --- |
| Dashboards, tables, and settings | Prioritize scanning across rows and columns. Distinguish labels, supporting text, and key values. Try 1.5 to 1.6 line height for short Chinese descriptions. | Readers can compare rows without losing their column. Short headers do not stack vertically on narrow screens. |
| Documentation, articles, and long replies | Try 1.5 to 1.65 line height for English prose and 1.7 to 1.85 for Chinese prose. Adjust for the primary language and column width. | Compare the same long passage for line breaks, heading placement, mixed-script spacing, and inline code. |
| Marketing pages and display headlines | Break phrases by meaning before adjusting size and tracking. Check Chinese and Latin glyphs separately. | Test phrases and primary actions just above and below wrapping thresholds. Avoid hard breaks tailored to a single screenshot. |

## Diagnose the problem

| Symptom | First experiment | Success looks like |
| --- | --- | --- |
| A heading looks like the last line of the previous paragraph | Keep size and weight fixed. Add space above and reduce the gap below. | The heading clearly belongs to the following text when zoomed out. |
| Every settings row competes for attention | Temporarily remove decorative rules. Try `4px` between label and description and `24px` between settings. | Each description clearly belongs to one switch. |
| Readers lose their place in long paragraphs | Narrow the column, then test a taller line height separately. | The eye finds the next line easily. |
| A paragraph looks heavy | Keep text color fixed and compare line height, tracking, and weight. | The block has even density and small text stays legible. |
| Inline code dominates at the same nominal size | Compare x-height, glyph width, and strokes, then reduce only the code size. | Code remains recognizable without overpowering the sentence. |
| A line has large gaps between words | Try aligning left. Check long words at the previous line ending and forced breaks. | Word spacing stays reasonable as the width changes. |
| Text moves vertically as the page loads | Compare heading line counts with fallback and final fonts. | Wrapping and the position of following content remain stable during the swap. |

## Reading columns and headings

Limit the width of the text column. Give images, tables, and code blocks room appropriate to their content. The `ch` unit uses the advance width of the digit zero. The `ic` unit uses the advance width of the ideograph for water (U+6C34). An English line at `65ch` can contain more than 65 letters. The Chinese rule below relies on correct language metadata such as `lang="zh-CN"`.

```css
.reading {
  min-inline-size: 0;
  max-inline-size: 65ch;
  margin-inline: auto;
  line-height: 1.6;
}
.reading:lang(zh) {
  max-inline-size: 40em;
  max-inline-size: 40ic;
  line-height: 1.8;
  text-autospace: normal;
}
.reading :is(h1, h2, h3) {
  line-height: 1.25;
  text-wrap: balance;
}
.reading p {
  text-wrap: pretty;
}
.reading a,
.reading :is(p, li) > code {
  overflow-wrap: anywhere;
}
```

- Choose the column width before the line height. Try `45ch` to `65ch` for English prose and about 40 ideographs per line for Chinese. Allow columns to shrink on narrow screens. Reconsider justification if it produces conspicuous gaps across multiple lines.
- Try `balance` on short headings and `pretty` on prose where a lone final word is distracting. Browser algorithms vary. Ensure the text remains readable without either property. Avoid expensive wrapping across every row of large lists. For fixed headlines, preserve the meaning of phrases before balancing line lengths.
- Large English headings usually need tighter leading than body text. For a `48px` heading, try `1.06` line height and `-0.03em` tracking. Check Chinese, accents, and small controls independently. Small uppercase Latin labels may benefit from extra tracking. If one letter pair looks wrong, check kerning first.
- For clipped glyphs, inspect fixed heights, `overflow`, line height, and vertical padding. Test descenders with "typography" and accents with "résumé." Include real text from the target locale. Give buttons room to grow with `min-block-size` and padding.

## Chinese, numbers, and code

Test the product's Chinese translation of "Exported 3 reports as PDF, 128 MB total" alongside long names from the actual product.

- Preserve copyable text. To add visual space between Chinese characters and Latin letters or digits, try `text-autospace: normal` locally. Check strings with existing spaces. Avoid bulk edits to user input, commands, filenames, and identifiers.
- Keep numbers and units together with `128&nbsp;MB` in HTML or a nonbreaking space (U+00A0) in plain text. For fixed headings, apply `white-space: nowrap` only to essential short phrases. Work from the start and recheck subsequent lines after each change. Allow natural wrapping for dynamic Chinese text.
- If a long link, hash, or filename widens the layout, first let flex or grid children shrink. Then apply `overflow-wrap: anywhere` to the long token. Preserve indentation and local scrolling for preformatted code. Avoid page-wide overflow hiding or global `break-all`.
- Compare the apparent size, baseline, and stroke weight of real Chinese text, Latin letters, and numbers together. Adjust only the script that appears too small or heavy. For a centered heading ending in full-width punctuation, compare its visual center with and without the mark. Apply optical correction only to fixed copy.

## Type size and weight in product UI

Map each text role to size, line height, and weight. Reuse existing roles before adding a distinct one. In a desktop tool, try `13px/18px` for event logs and `15px/24px` for long replies. A `14px` panel title with a deliberate weight can sit between them. Dense interfaces may benefit from `1px` steps. Test mobile and long-form reading separately.

- Equal CSS sizes can produce different apparent sizes. Compare candidate fonts in the full interface. At the smallest menu size, check `I l 1`, `rn m`, and similar digits. Start with project fonts. If the product lacks a Latin typeface, try system fonts, Inter, or Geist.
- If `400` looks too light and `500` too heavy, try `450` when the variable font supports it. Verify the loaded face and available weights. Avoid global font smoothing changes to compensate for a single platform.
- Monospace works well for code. If inline code draws too much attention, start around `0.875em` and check that it remains legible in small text.

## Preserve identifying details in tight spaces

- Align monetary values consistently and use consistent decimal precision and units. Try `font-variant-numeric: tabular-nums` when only digits need equal widths. Test different numbers of the same length, then transitions such as `99` to `100`. Reserve space for changing values where needed.
- For paths, preserve the filename and extension and collapse intermediate directories. For duplicate filenames, retain enough parent directories to distinguish them. Provide keyboard and touch access to the full path. Copy the original value. Test filenames that overflow on their own.
- If short navigation items, tags, or column headings stack one character per line, reduce side padding, let the container wrap, or adjust column widths. Prevent wrapping only for short, inseparable items. Keep content accessible on narrow screens and at increased zoom.

## Font loading

1. Compare the same text before and after loading with cache disabled or network throttled. Check for extra lines, then inspect baselines, line boxes, and reserved space. Verify that the page still works when fonts fail to load.
2. If wrapping changes significantly, define a separate `@font-face` for the chosen local fallback. Calculate `size-adjust` from measured widths. Use `ascent-override` and `descent-override` when needed for vertical metrics. Remeasure for each face instead of assuming a universal percentage.
3. For large Chinese fonts and fixed copy, subset when the license permits and regenerate subsets when the copy changes. For dynamic content, use existing font segments with `unicode-range`. Inspect network requests, especially when a single character in a language switcher triggers an entire segment.

For CSS behavior, see MDN on [text-wrap](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-wrap), [text-autospace](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-autospace), and [size-adjust](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@font-face/size-adjust).
