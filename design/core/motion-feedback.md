# Motion, haptics and feedback

### Short and interruptible
**Do:** most animations 0.1 to 0.5s. Ease-out (for example cubic-bezier(.23,1,.32,1)), never ease-in, never from zero size. Everything can be interrupted.
**Why:** slow or uninterruptible motion feels laggy.
**Example (defaults):** press scale 0.97 over 140ms; menus grow from their button in 220ms; sheets use a 420ms drawer curve and follow the finger; week-picker items enter 40ms apart.

### Don't animate what people do 100 times a day
**Do:** tab switches and chip taps are instant.

### Move along curves
**Do:** movement follows arcs and springs, not straight lines, when it spans distance.

### Reduce Motion
**Do:** with Reduce Motion on, drop scale, zoom and parallax; keep short fades only.

### Only a few things loop
**Do:** a looping or pulsing animation is allowed only for a small live dot or a timer that is up. Confetti only on a major completion.

### Haptics on every tap
**Do:** one global hook for button taps: light for normal, medium for primary buttons, selection for segmented controls, switches and chips; success/error for results. Use a single place so haptics never double up (de-duplicate calls within about 80ms).
**Why:** feel is part of quality; one hook means nothing is forgotten.

### Buttons tell you what happened
**Do:**
- favourite: the heart pops with a haptic;
- Join, Save, Add: spinner then tick, and ignore a second tap while working;
- a finish action that matters: hold-to-fill;
- disabled buttons say why ("Starts 05/01/2027"), not just grey;
- a screen answers within 0.4s, using skeletons in place of spinners.

### No layout shift under a finger
**Do:** reserve the final layout from the first frame (buttons in their final place, disabled until ready); never move a tappable thing as data arrives.
**Why:** a tap that lands on a different button (a tap once started the wrong action) is a bug.

### Don't crossfade between loading and loaded layouts
**Do:** swap instantly when layout changes; fade only content that changes in place.
**Why:** crossfading two different layouts shows doubled titles and offset cards.

### Celebrate completions
**Do:** one haptic and one pop for a finished task or a joined challenge.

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
**Do:** replace skeleton rows with real content one row at a time, top to bottom, about 40 to 60ms apart, each row taking the exact place of its skeleton.
**Why:** everything swapping at once is a jolt; a gradual fill feels fast and calm.

### Sources
- Reels on motion timing, button feedback and UX laws.
- Lessons from the first reskin: an accidental tap on a button that moved, ghosting on first launch.
- Web dashboard review, 16 Dec 2026: hover pause, grow-from-trigger, dead clicks on slow navigation, all-at-once skeletons.
