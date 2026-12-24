# Colour principles (core; the actual palette comes from the project theme)

Material and palette choices below are Maz's defaults; project and platform rules override them. High-contrast and reduced-transparency modes may need opaque surfaces.

### Colour has roles, not decorations
**Do:** name roles: background, card, text, secondary text, accent (the one action), secondary accent (info/rest), success, destructive. Every colour in the app maps to a role. Dark mode later = swap one set of values.
**Why:** easy theming, and screens stay consistent.

### No pure black
**Do:** text, icons and borders use a deep tinted dark (the theme's ink colour), never `#000`.
**Why:** black looks harsh next to a brand colour.

### Don't strip the brand colour in a redesign
**Do:** keep the brand colours on hero moments. A redesign that only makes everything plain is worse than the original.

### One accent action per screen
**Do:** colour goes on the one main action; secondary actions are quiet.
**Why:** when everything is bright, nothing is.

### Photos need a scrim
**Do:** text on a photo gets a bottom (and top, for the clock) gradient so it reads on light photos too.

### Contrast
**Do:** keep button text bold and large where the fill is light; check about 4.5:1 for small text.

### Glass only where things float
**Do:** strong glass/blur only for floating things (tab bar, sheets, round buttons on photos). Content cards use a quieter material.
**Why:** glass over glass is unreadable.

### Sheets follow the theme's surface treatment
**Do:** default to the theme's frosted material for floating sheets, with a grabber where draggable, large corner radius, and a dimmed or blurred background (about 25%). Use an opaque themed surface when the platform, readability or accessibility settings require it.
**Watch out:** an opaque subview background hides the frost.

### One glass for everything that pops up
**Do:** menus, popovers, flyouts and panels share the theme's floating material and edge; content cards keep their quieter material. Apply opaque accessibility fallbacks consistently.
**Why:** matching materials make pop-ups read as one family; a solid sheet among glass looks broken.

### Glass edges: one thin, even line
**Do:** draw a glass edge as one even hairline of soft light (a little brighter at the top), about 1px, drawn as an inset shadow. Don't stack two edges (a ring plus a glow band). Don't draw sub-pixel masked lines: one device pixel beads and steps on curves. On tall narrow panels, keep bevel shading and reflections off, or the panel reads as a glass tube.
**Why:** a doubled or beaded edge looks artificial up close, and that is where people look.

### Sources
- Maz's feedback on the first reskin project; Apple Liquid Glass guidance.
- Web dashboard review, 16 Dec 2026: rail edge looked artificial (two stacked edges, beading on curves, tube look); solid dark menus beside glass cards.
