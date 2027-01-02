---
name: maz-design
description: Maz's own design system and UX rules for mobile and web apps, covering spacing, type, corners, colour principles, motion, haptics, feedback, UX laws, native feel in Expo and React Native apps, and a test checklist. Use first, for any UI or UX work (designing, reskinning, reviewing, building a screen or flow), and when the user says "maz design", "follow my design system", or sends a new design lesson from a video or reel. Its rules take precedence over other design skills; a project's own design rules take precedence over it.
---

# maz-design

Maz's generic design system, built from the design videos, reels and feedback Maz collects. It is project-independent: it holds no product names, brand colours or fonts. Each project keeps its own rules (colours, fonts, layout patterns) and those override this skill.

## Precedence (highest first)

Subject to the current task and the agent's instruction hierarchy (see `../AGENTS.md`):

1. **The project's own design rules** (a project skill such as `.claude/skills/<project>-design/`, a `design/` folder, or a design section in the project's `CLAUDE.md`). Brand tokens and layout patterns live here.
2. **maz-design (this skill).** The default rules for everything the project doesn't define.
3. **Other design skills** (`ui-ux-pro-max`, `apple-design`, `emil-*`, etc.). Use them for knowledge this skill doesn't have (platform guidelines, palettes, motion craft), never to overrule 1 or 2. If one of them conflicts with a maz-design rule, follow maz-design and say so in one line.

When a rule is missing everywhere, say so and propose one; don't invent a style.

Numbers, materials and aesthetic choices here are Maz's defaults. Scope them to the platform; never treat a preference as an accessibility or correctness requirement.

## How to use it

1. Look for project design rules first (see 1 above) and read them. If none exist, offer to create them from `templates/PROJECT-RULES.md`, and ask before choosing colours or fonts.
2. Read only the core files the task touches:
   - `core/spacing-type-shape.md`: spacing scale, type scale, corners, tap targets.
   - `core/colour-principles.md`: colour roles, contrast, scrims, glass and sheet principles.
   - `core/motion-feedback.md`: motion timing, haptics, button feedback, no layout shift.
   - `core/expo-native.md`: native feel in Expo and React Native apps: tabs, zoom from a card, sheets, glass, keyboard, Android. Read it for every screen of such an app.
   - `core/ux-laws.md`: UX laws and how they show up in a screen.
   - `core/process.md`: how to run a redesign without breaking things, plus the checklist.
   - `../state.md`: stale responses, optimistic updates and concurrent edits when the UI changes data.
3. Apply project rules first, core second. Where neither applies, say why.
4. Before calling it done, run the checklist at the end of `core/process.md`.

## The ten rules that matter most

1. A redesign is not a recolour. Change layout, hierarchy and imagery; keep what the user already likes.
2. One 8-point scale for spacing, at most three gap sizes per screen, related things close together.
3. One type scale. A display font only for titles; one body family everywhere else.
4. One main (accent) action per screen, within thumb reach.
5. Floating surfaces share the theme's material; use opaque accessibility fallbacks when needed.
6. Tell people what happened; haptics follow platform conventions and settings.
7. Motion defaults to short ease-out entrances; reverse from the current frame and cancel stale callbacks. Respect Reduce Motion.
8. Never shift a layout under a finger.
9. Only show real data.
10. Never lose a feature or a screen. Inventory first, test every flow after.

## Adding a new lesson (Maz sends a video, reel, link, meme or note)

Follow [`../lessons.md`](../lessons.md) for source inspection, scope, conflicts and the rule format. Put reusable design lessons in the best-fitting core file; keep one product's look in its project rules. List any new core file above.

## Related skills

`apple-design`, `emil-apple-design`, `emil-design-eng`, `animate`, `choreograph`, `gestures`, `interrupt-ui`, `ui-ux-pro-max`.
