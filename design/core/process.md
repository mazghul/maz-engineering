# Process for a redesign or reskin

### Start with an inventory
**Do:** list every screen, state and popup before changing any (sign-in, sign-up, paywalls, popups, empty and error states included). Screenshot the current app as the baseline.
**Why:** nothing may be missed or deleted. A reskin that forgets the paywall is a bug.

### Design first, get approval, then build
**Do:** make mockups (HTML or images) from the real photos, fonts and logo; show them; build only after a yes. Build one screen at a time and test each.
**Why:** the first reskin pass (colour change only) was rejected and cost a restart.

### Never touch the logo, brand font or brand colour values
**Do:** use the original files and exact hex values.

### Only real data
**Do:** each element lists the API field it uses; if there is no field, don't draw it.

### UI only
**Do:** no backend, API, package, bundle id, dependency or signing changes in a reskin. Keep every feature.

### Test like a user
**Do:** run the app on a simulator or device after every change, tap everything (without writing to production unless it's a test account), and screenshot before and after. Take frames at 0.1s steps for launch and transitions.
**Why:** many bugs only show in motion (ghosting, layout jumps, taps landing on the wrong button).

### Checklist before done
- Every screen from the inventory still reachable; every feature still works.
- Fonts: only display + one body family.
- Spacing on the 8-point scale; no big empty gaps; nothing overlapping.
- Text on photos readable (scrim).
- Sheets follow the theme and accessibility settings; draggable sheets have a grabber.
- Haptics appropriate to platform and settings; no double feedback.
- Large text size, Reduce Motion, and VoiceOver labels checked.
- Retest after each OS update: permission prompts, larger text sizes, buttons near rounded screen corners.
- Interruptions: a call mid-purchase, switching apps mid-upload, screen lock mid-video, Low Power Mode.
- Cold launch: no flicker or layout jump as data loads.
- Motion changes: run the reversal and stale-callback checks in `motion-feedback.md`.
- Request-driven UI: run the relevant race and rollback checks in `../../state.md`.

### Parallel agents: one owner per area
**Do:** give each area to one agent on its own branch; share tokens in one theme file; merge often; each agent uses its own simulator.

### Fix the pattern everywhere
**Do:** when a problem is reported on one component, find every component with the same problem and fix them all in the same change. List what you found.
**Why:** fixing only the named instance leaves the same bug one click away, and the reviewer has to report it again.

### Look before you say done
**Do:** before calling visual work done, check it at real resolution (zoomed in on a 2x screen), side by side with the reference, and check motion frame by frame. When a reviewer says it looks off, believe the eye over the numbers and look closer.
**Why:** measurements from a 1x export hid problems that were obvious to the reviewer's eye.

### Sources
- Retrospective from the first full app reskin, Dec 2026.
- Test-checklist reels (OS updates, interruptions).
- Web dashboard review, 16 Dec 2026: one-component fixes, issues missed at 1x.
