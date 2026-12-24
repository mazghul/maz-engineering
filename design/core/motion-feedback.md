# Motion, haptics and feedback

Timing, curves, materials and haptic choices are Maz's defaults, not universal laws. Follow project and platform conventions first. Interruption safety and correct final state apply regardless of style.

### Short and interruptible
**Do:** default to 0.1 to 0.5s and ease-out for entrances (for example cubic-bezier(.23,1,.32,1)); exits may ease-in. Animate transforms rather than collapsing layout dimensions. Use the project's starting scale; avoid a literal zero scale. Everything can be interrupted.
**Why:** slow or uninterruptible motion feels laggy.
**Example (defaults):** press scale 0.97 over 140ms; menus grow from their button in 220ms; sheets use a 420ms drawer curve and follow the finger; week-picker items enter 40ms apart.

### Reverse from the current frame
**Do:** on reversal or gesture takeover, continue from the displayed position and preserve velocity where supported. Cancel stale completion callbacks and timers when retargeting or leaving the screen. Animation completion must not decide whether a save or purchase succeeded.
**Why:** overlapping transitions can jump, reopen a dismissed panel or leave an invisible layer blocking taps.
**Verify (when changing motion):** close halfway through opening, rapidly reopen, reverse a drag, navigate away, and resize or change content mid-transition. Check the settled position, focus and hit areas; no stale overlay or callback survives. Also check Reduce Motion, including a setting change during motion. These are required checks, not claims of completed testing.

### Don't animate what people do 100 times a day
**Do:** tab switches and chip taps are instant.

### Move along curves
**Do:** use arcs or springs when they clarify spatial movement; keep axis-bound gestures and direct manipulation aligned with the user's movement.

### Reduce Motion
**Do:** with Reduce Motion on, drop scale, zoom and parallax; keep short fades only.

### Only a few things loop
**Do:** a looping or pulsing animation is allowed only for a small live dot or a timer that is up. Confetti only on a major completion.

### Haptics where they add feedback
**Do:** on supported native platforms, use the project's shared feedback helper for meaningful selections and results. Respect user settings; do not add a second haptic to a control that already supplies one. Normal navigation need not vibrate. Web and unsupported devices must work without haptics.
**Why:** one action should produce one appropriate response, not vibration on every interaction.

### Buttons tell you what happened
**Do:**
- favourite: the heart changes immediately; an optional pop or haptic follows the platform and motion settings;
- Join, Save, Add: spinner then tick, and ignore a second tap while working;
- hold-to-fill only when the project calls for deliberate confirmation; provide an accessible alternative;
- disabled buttons say why ("Starts 05/01/2027"), not just grey;
- a screen answers within 0.4s, using skeletons in place of spinners.

### No layout shift under a finger
**Do:** reserve the final layout from the first frame (buttons in their final place, disabled until ready); never move a tappable thing as data arrives.
**Why:** a tap that lands on a different button (a tap once started the wrong action) is a bug.

### Don't crossfade between loading and loaded layouts
**Do:** swap instantly when layout changes; fade only content that changes in place.
**Why:** crossfading two different layouts shows doubled titles and offset cards.

### Celebrate completions
**Do:** for a meaningful completion, use one brief celebration if the project calls for it; apply the motion and haptic settings above.

### Hover opens only after a pause
**Do:** a menu or panel that opens on hover waits until the pointer rests on its control for about 0.3s (0.5s felt slow in testing; much under 0.2s and a pointer passing over still triggers it); passing over does nothing. Once open, moving into the panel keeps it open, and it closes about 0.15s after the pointer leaves both. Clicking still opens it at once; touch keeps tap to open.
**Why:** a pointer crossing a rail or toolbar on its way somewhere else should not set off a pop-up in its path.
**Example:** moving from the first nav item to the fourth opens nothing; resting on the third for a moment (0.3s) opens its sub-menu.

### Things grow out of what opened them
**Do:** a menu, popover, panel or dialog grows from the control that opened it (transform origin at that control, starting small, about 20% scale) and shrinks back into it on close. Open in about 0.24s with a spring or strong ease-out, close faster (about 0.18s). Reduce Motion: fade only.
**Why:** the motion shows where the thing came from and where it goes back to.
**Example:** good: the brand panel starts beside its button and grows into the centre. Bad: it pops in at the centre from nowhere, or starts at 60% so it seems to come from halfway.

### Every click answers on the next frame
**Do:** a click that starts something slow (opening a page, switching a view) shows a change within one frame: the selection moves, the old content dims, a thin progress bar runs, or a skeleton appears. Keep that state until the result arrives; never give up on it after a fixed few seconds.
**Why:** a click with no visible answer reads as a dead click, and people click again.
**Example:** bad: tapping a nav item, then nothing for 3s. Good: the nav highlight moves at once, the page dims and a bar runs until the new page lands.

### Skeletons fill in gradually
**Do:** optional default: reveal rows top to bottom, about 40 to 60ms apart, in the exact place of their skeletons. Bound the total stagger for long lists; do not delay interaction with ready content. Reduce Motion: swap directly.
**Why:** everything swapping at once is a jolt; a gradual fill feels fast and calm.

### Sources
- Reels on motion timing, button feedback and UX laws.
- Lessons from the first reskin: an accidental tap on a button that moved, ghosting on first launch.
- Web dashboard review, 16 Dec 2026: hover pause, grow-from-trigger, dead clicks on slow navigation, all-at-once skeletons.
- Maz's repository review, 24 Dec 2026: interruption checks and scoped defaults; proposed verification, no new runtime measurements.
