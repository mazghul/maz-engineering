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
Maz sends a reel, meme or note. Follow `../../lessons.md`: inspect the source, separate observations from inferences, scope the rule and give a verification example. Unverified sources do not become active rules. Follow `../../AGENTS.md` for review and publishing.

## Current state
- Core files: spacing/type/shape, colour principles, motion and feedback, UX laws, process and checklist.
- Starting rules came from 12 reels and from feedback on a first full app reskin.
- Not yet covered (candidates): web and responsive rules, accessibility depth, forms, empty states, onboarding, charts, dark mode, microcopy, iconography.

## Open decisions
- No pending setup or source-format decision: see the root README and `../../lessons.md`.

## Next steps
1. Review the core with Maz; fix wording.
2. Feed more reels and memes; expand the uncovered areas.
3. Test the skill on a new project (website or PWA) and tune the precedence behaviour.
