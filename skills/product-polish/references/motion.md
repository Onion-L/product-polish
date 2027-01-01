# Motion, microinteractions, and gestures

Record the trigger, frequency, purpose, existing implementation, and observed problem before deciding whether to keep, shorten, remove, repair, or add motion.

## Decide whether to animate

- Favor immediate responses for shortcuts, focus changes, frequently switched tools, and list navigation. Keep live data readable. Avoid replaying an entrance on every refresh. Adding visual activity alone rarely justifies an animation.
- An occasional popover can show its origin. An asynchronous button can acknowledge input. A layout transition can help users track an object. If the purpose is unclear, try removing the transition. First check whether hidden initial styles, unmounting, scroll locks, or focus depend on completion callbacks.
- For a report of "nothing happens," distinguish missed input, delayed visual feedback, main-thread blocking, and slow requests. Measure input to first visible feedback separately from input to task completion. A shorter transition alone cannot establish a faster API response.

## Choose the motion

Reuse existing durations and easing curves. When the project lacks conventions, use the following ranges for local experiments and adjust after testing. Avoid imposing a new global set of constants.

| Context | Starting point | Check |
| --- | --- | --- |
| Press feedback | Immediate color change or subtle compression over 100 to 160ms | Try `scale(.97)` while preserving the hit area and focus. Acknowledge on press, then respect normal click and cancellation semantics. |
| Tooltips and small popovers | Subtle scale and opacity over 125 to 200ms | Briefly delay the first hover. Adjacent tooltips can skip the delay. Make essential information available on keyboard and touch. |
| Dropdowns | Start quickly and settle over 150 to 250ms | Anchor the transform origin to the actual trigger and update it when placement flips. Avoid starting at zero scale. |
| Centered dialogs and drawers | Start around 200 to 300ms and adjust for longer travel | Centered dialogs appear from the center. Drawers enter and leave along their edge. Exits can be faster. Respond to dismissal immediately. |
| Coordinated entrances | Aim for one entrance per container. Run independent changes together. | If the panel already enters, avoid making each row wait. Stagger only when causal or reading order matters. |

- Make entry and exit changes visible promptly. If the project lacks a curve, try `cubic-bezier(.23,1,.32,1)`. An object moving within the viewport may accelerate and then slow down. Show determinate progress according to its actual value. Avoid long pauses before visible movement.
- For repeatedly toggled states, prefer CSS transitions that can retarget from the current position. List the precise properties instead of `transition: all`. Use keyframes for fixed sequences, WAAPI for precise playback control, and existing project tools for gestures or momentum. Avoid new dependencies for a single fade.
- Let visual transitions follow logical state. On reversal, continue from the current visible value and clear stale timers and callbacks. Do not disable clicks, queue animations, or wait for `animationend` to commit state as a way to hide discontinuities. Exiting copies must release focus and pointer interaction.

## Touch, dragging, and performance

1. Distinguish scrolling, tapping, and dragging. Track the initiating pointer, use pointer capture when appropriate, and handle `pointercancel`, lost capture, and multiple touches. Preserve native scrolling on other axes. Provide an alternative to dragging.
2. During a drag, track the pointer directly within the valid range. Increase resistance near the edges if useful. On release, combine direction, distance, and velocity to choose snapping, returning, or dismissal. Allow a new press to take over mid-return. A quick flick in the opposite direction should not dismiss the surface.
3. Prefer local `transform` updates for frequent movement and `opacity` for fades. Inspect per-frame component renders, inherited variable changes on ancestors, and repeated layout reads and writes. Measure actual content when changing layout height is necessary. Use performance traces to identify bottlenecks. Property names alone cannot prove hardware acceleration or a frame rate gain.
4. Gate hover effects by device capabilities such as `(hover: hover) and (pointer: fine)`. Under `prefers-reduced-motion: reduce`, limit unnecessary travel, scaling, bounce, and stagger while preserving legible state changes. The flow must still work with motion disabled.

## Interrupt the interaction deliberately

Record the same gesture before and after editing. Check responsiveness at normal speed, then slow playback to inspect origins, overlapping states, and dropped frames. Test at least one reversal or rapid repeat for each changed behavior.

- Press Escape halfway through opening a panel, then reopen it immediately. Check the final panel count, focus, backdrop, page scrolling, and clickability.
- Switch rapidly from A to B and back to A, or switch while a request is pending. Check that content, active indicators, and the user's last choice agree.
- Drag to an edge and reverse direction. Grab the surface again during release. Compare a quick flick, slow drag, cancellation, and native scrolling.
- Retest stutter under the same load. Without a trace, report what you observed and what remains unmeasured. Distinguish emulation or mouse dragging from touch testing on physical hardware.
