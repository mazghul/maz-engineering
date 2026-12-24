# Spacing, type and shape (core defaults; a theme may override the numbers)

### One spacing scale
**Do:** default to 4, 8, 16, 24, 32 (add 12 and 20 if needed). Use 8-point steps for major spacing, with 4-point subdivisions for small gaps.
**Why:** consistent rhythm reads as polished; random gaps read as "AI-made".
**Example:** 8 inside a card, 16 between cards, 24 between sections, 16 screen margin.

### At most three gap sizes per screen
**Do:** pick three gap sizes for the screen and reuse them.
**Why:** more sizes mean the eye can't tell what belongs together.

### Keep related things close; give big text room
**Do:** group related items tightly; leave extra space above big titles and hero text.
**Why:** proximity tells people what belongs together.

### No big empty gaps
**Do:** if a section has no data, hide it or show one clear action; never an empty header over a blank box.
**Why:** an empty block next to a full one looks broken ("there is a long gap, it looks ugly").

### One type scale
**Do:** Display font only for screen titles and hero titles (never above 40pt). Body in one system family with Dynamic Type. Max one accent/italic line per screen.
**Why:** mixed fonts look accidental. Old storyboard fonts (Aktiv, Roboto, Poppins and the like) leak in through reused controls: sweep for them.
**Example (default scale):** Display 40 / 28 / 22, Title 17 semibold, Body 15, Subhead 13 medium, Tag 11 bold caps. A theme sets the real fonts.

### Sentence case for body
**Do:** all-caps only for the display font (if the theme's display font is caps) and small tags.
**Why:** ALL CAPS body text is slow to read.

### Squarer, consistent corners
**Do:** cards 16, images inside cards 10 (outer minus padding), buttons 14 and 50pt tall, chips capsule 30pt, sheet top 26.
**Why:** nested corners must line up; very round (28+) feels toy-like.

### Minimum sizes
**Do:** native touch targets at least 44x44pt on iOS and 48x48dp on Android; use at least 44x44 CSS px for web touch targets as Maz's default. These are interactive bounds, not glyph sizes. Default text that matters to at least 13pt on iOS; follow platform text scaling elsewhere.
**Why:** accessibility and thumb accuracy.

### Rows fill their container
**Do:** every row in a menu, list or panel spans the full width; its hover highlight and click area cover the whole row, not only the label.
**Why:** a click just right of the label that does nothing feels broken.

### Icon and close buttons are standard size
**Do:** use the project's standard icon button. Its visible circle may be about 40 logical units; expand its hit area to the minimum above without overlapping neighbouring controls. Never mix pt, dp and CSS px as physical pixels.
**Why:** small close buttons are hard to hit and look out of place beside standard buttons.

### Controls never select as text
**Do:** double-clicking a button, row, menu or nav item never highlights its text; only typing fields (and content meant to be copied) allow selection.
**Why:** a stray highlight after a quick double-click looks like a glitch.

### Sources
- Spacing reel (Dg…, 2026): one 8-point scale, three gap sizes, related things close.
- Maz's feedback on gaps and overlapping text in the first reskin project.
- Web dashboard review, 16 Dec 2026: half-width hover rows, a tiny close button, double-click highlights.
