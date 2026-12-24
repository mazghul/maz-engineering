# maz-design: project brief (snapshot)

## What it is
A personal, generic design system packaged as a Claude skill. It turns the design and UX lessons Maz collects (Instagram and Facebook reels, memes, articles, own feedback) into short, reusable rules that Claude applies on any product: mobile apps, websites, PWAs.

## What it is not
- Not tied to any product. No product names, brand colours or fonts in this folder.
- Not a copy of other design skills. It uses them for knowledge and overrules them where it disagrees.

## Layers (highest wins)
1. Project design rules, kept in each project (brand tokens, fonts, layout patterns).
2. maz-design core (this folder).
3. Other design skills (ui-ux-pro-max, apple-design, emil-*).

## How it grows
Maz sends a reel, meme or note. Claude watches or reads it, writes one rule (Do / Why / Example), decides core vs project, saves the source, commits and pushes. Contradictions are shown to Maz, never silently overwritten.

## Current state
- Core files: spacing/type/shape, colour principles, motion and feedback, UX laws, process and checklist.
- Starting rules came from 12 reels and from feedback on a first full app reskin.
- Not yet covered (candidates): web and responsive rules, accessibility depth, forms, empty states, onboarding, charts, dark mode, microcopy, iconography.

## Open decisions
- Whether to add a line to the global Claude instructions so this skill is always loaded for UI work.
- How to store reel sources (links only, or short summaries too).

## Next steps
1. Review the core with Maz; fix wording.
2. Feed more reels and memes; expand the uncovered areas.
3. Test the skill on a new project (website or PWA) and tune the precedence behaviour.
