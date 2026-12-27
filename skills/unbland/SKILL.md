---
name: unbland
description: >
  Design skill for building beautiful, distinctive Flutter mobile apps without AI slop (plus
  their store screenshots, feature graphics and promo videos). Helps find a visual direction
  rooted in the product, then makes screens look made, not generated, while holding an
  accessibility floor. No technique is banned: gradients, glass, glow, bold colour and
  playful motion are fine when chosen on purpose. Flags unchosen AI defaults (decorative
  gradients, glow, glass, emoji icons, tracked-caps eyebrows, box-everything cards, template
  copy) and the bland look left when they're stripped, plus mobile UX defects (contrast, 48dp
  targets, text scaling, missing loading/empty/error states, reduce motion) and drift from the
  project's design system. Modes: audit (report only), fix (surgical edits), build (new
  screen), promo (marketing assets). Use for "audit the UI", "does this look AI-generated",
  "make this screen beautiful", "design a new look", "redesign", "design review", "polish
  this screen", "build a new screen", "check accessibility", /unbland.
argument-hint: "audit <path|screen> | fix <path> | build <screen> | promo"
---

# Unbland

Design skill for beautiful Flutter apps without AI slop.

Help people make beautiful, distinctive apps: screens that look like one person with
taste designed them for this product, and that never fail a person using them. Four ideas
carry the skill:

1. **Beautiful is the goal; avoiding tells is a means.** Slop has two faces: the generated
   default (purple gradient, glow, glass, emoji) and the safe beige left when every
   default is deleted and nothing replaces it. Both are bland. Every fix should leave the
   screen better looking, not just emptier.
2. **A default nobody chose is the tell, not the technique.** Gradients, glass, glow, bold
   colour, big type, illustration, playful motion and emoji are all allowed above the
   Floor when they're chosen for this product, built from its tokens, rationed to one job
   per screen, and accessible ([`references/craft.md`](references/craft.md) § Any
   technique is allowed).
3. **The user's taste and the project's system set the direction.** Work inside the app's
   theme, fonts and voice, written down in its design contract. When the user wants a new
   or bolder look, help them find one; don't steer them back to a safe default.
4. **Code shows half, pixels show the rest.** The linter finds code-certain tells; contrast
   in context, hierarchy, density, beauty and "could this be any other app" need
   screenshots. Tag every finding `code`, `seen` (from a screenshot) or `inferred`.

`<skill-dir>` below is this folder (in Kiro: `.kiro/skills/unbland`; in Claude Code:
`.claude/skills/unbland`). Run scripts from the project root.

## The Floor (never waivable)

Binds every mode. A screen with an open Floor finding doesn't ship. Full table and Flutter
fixes in [`references/gates.md`](references/gates.md) § Floor.

- **F1 Contrast:** text 4.5:1; large text (≥ 18sp bold or ≥ 24sp) and icons 3:1.
- **F2 Targets:** every tappable thing ≥ 48 × 48dp, ≥ 8dp apart.
- **F3 Tokens:** colours come from the theme. A new colour is a new named token, never `Color(0x…)` in a screen.
- **F4 Text scale:** never clamp or disable scaling; no overflow at 1.3×, still usable at 2.0×.
- **F5 Reduce motion:** looping or decorative animation checks `MediaQuery.disableAnimationsOf(context)`.
- **F6 Labels:** icon-only controls have a `tooltip` or `Semantics` label; painted things (rings, charts) expose a value; colour is never the only signal.
- **F7 No invented facts:** no made-up user counts, ratings, testimonials or research claims. Demo numbers must be ones the app's own logic can produce.
- **F8 States:** every data view has loading, empty and error, plus offline and permission-denied where they apply.
- **F9 Layout:** no overflow at 320dp; content clears nav bars, system insets and the keyboard.
- **F10 One layer:** never a card inside a card.
- **F11 Product truth:** no feature, platform or claim the product doesn't have (contract § Product truth); no "free"/"best"/"#1" on store preview assets.
- **F12 Platform:** system and predictive back work; destructive actions confirm or offer undo.

The Floor is about people being able to use the app. It never limits style: any look can
pass it.

Above the Floor, **Reflex** gates (R1–R18) flag defaults a model falls into. They are
questions, not bans: either replace the default with something better, or keep it because
it was chosen and record why (a line waiver, or project-wide `allow` in
`craft.config.json`). **Polish** checks (P1–P10) are craft detail: answer them, never
blocking. For how to make a screen beautiful, not just clean, use
[`references/craft.md`](references/craft.md).

## Modes

"Just audit", "check", "review", "what's AI about this" → `audit`. "Fix", "polish", "clean
up", "make this beautiful" → `fix`. "Build", "design", "add a screen", "redesign" → `build`. Store screenshots, feature
graphic, promo video → `promo`. Unsure → `audit`.

### 0. Pre-flight (every mode)

1. **Find the design contract**, first match wins: the `contract` path in
   `craft.config.json`; `DESIGN.md` or `design.md` at the root. It holds direction,
   tokens, type, spacing, voice, product truth, allowed exceptions and known debt.
   - **None found:** in `audit`, infer the system from the theme files (`ThemeData`,
     colour and text-style classes, `pubspec.yaml` fonts) and report against that, saying
     it's inferred. In `fix`/`build`, offer to write one from
     [`references/contract-template.md`](references/contract-template.md) and a
     `craft.config.json` from [`references/config.md`](references/config.md); write them
     only after the user says yes.
2. Read only the files in scope. Name them before editing anything. Follow the project's
   agent instructions (`CLAUDE.md`, `AGENTS.md`, steering files) if present.

### audit (report only, edits nothing)

1. **Scan.** `node <skill-dir>/scripts/craftlint.mjs <paths>` (`--summary` first on big
   scopes, `--gate F1,F6` to drill in, `--json` to parse). It's the code-certain half.
2. **Contrast.** `node <skill-dir>/scripts/craftlint.mjs tokens` grades the configured
   token pairs; `… contrast <fg> <bg> [--base <hex>]` grades any pair a screen uses
   (8-digit hex is Flutter `0xAARRGGBB`; `--base` is what a translucent colour sits on).
3. **See it.** Screenshots of each screen in scope, from the user or a device
   ([`references/review.md`](references/review.md) § Screenshots, also at font scale 1.3).
   Without pixels, mark visual findings `inferred`.
4. **Walk the judged gates** in [`references/gates.md`](references/gates.md) and the
   catalog in [`references/tells.md`](references/tells.md) per screen. Check states with
   [`references/states.md`](references/states.md). For each Reflex hit, ask whether it
   meets the "earned" test before calling it a finding.
5. **Judge the look,** not only the defects: is there a clear signature, real type
   contrast, a palette with intent, anything memorable? A screen with zero tells can
   still be bland; say so and point to [`references/craft.md`](references/craft.md).
6. **Fresh eyes.** Give the screenshots and the prompt in
   [`references/review.md`](references/review.md) to a sub-agent that didn't do the audit.
   Without sub-agents, re-read the screenshots cold and say "in-thread".
7. **Report** (format below). A clean, good-looking screen is a valid result: say so and stop.

### fix (surgical)

1. Run `audit` steps 1–5 on the scope (skip the sub-agent for a single widget).
2. Fix Floor, then Reflex, then Polish, inside the existing system: reuse the project's
   card, button and header widgets and its `textTheme`. Never change behaviour, state
   management, routing or what copy means.
   - **Replace, don't just remove.** When a default goes, put the craft move that does its
     job better in its place: a gradient hero becomes the signature number set big in the
     display face, not a plain grey box ([`references/craft.md`](references/craft.md)).
   - **Make it earned instead** when the user likes the effect: keep the gradient, glass
     or glow, but rebuild it from tokens, ration it, and make it pass F1/F5.
   - "Make this beautiful" asks for more than clearing gates. Offer the larger visual
     moves (type pairing, palette, composition) as a short plan and get a yes before
     restyling beyond the scope.
3. Shared widgets and theme files touch every screen. List the files and the visible
   change, and get a yes before editing them.
4. A Reflex you keep gets a waiver on the line or the line above:
   `// craft: waive R4 group emoji are user-picked content, not icons`. A false-positive
   WARN gets `// craft: dismiss F2 <reason>`. Reasons name something on this screen or
   the product, 12+ characters. Floor gates can't be waived. A choice used across the app
   is a house style: add it to the contract's "Allowed on purpose" and to `allow` in
   `craft.config.json` instead of waiving line by line.
5. Verify: re-run craftlint on the scope (0 FAIL, every WARN fixed or dismissed),
   `flutter analyze` (0 issues), `flutter test`. Re-take screenshots when possible.

### build (new screen or widget)

1. **Direction.** Use the contract's direction and the user's references. If the user
   wants something new, or there's no direction yet, propose 2–3 distinct directions
   rooted in the product and let them choose
   ([`references/craft.md`](references/craft.md) § Find a direction first). Bold,
   playful, maximal and minimal are all valid; bland is not.
2. **Pre-build protocol** ([`references/states.md`](references/states.md) § Protocol).
3. **Signature.** Name the one thing the user should remember from this screen: usually
   the real number or object the product is about, set big. One per screen; everything
   else steps back. Pick the signature move that makes it memorable (type, colour,
   image, motion, layout).
4. **Critique the plan** before code, 1–5 per axis; revise anything under 3 first:
   **Purpose** (every block serves the user goal), **Hierarchy** (squint test: signature
   seen first), **Specificity** (couldn't belong to another app), **Beauty** (would
   someone screenshot it; is there a point of view), **Intent** (every effect has a
   job and is built from tokens), **Execution** (passes the Floor first time). State the
   weakest axis and the fix.
5. Build with the project's widgets and tokens, all states included. New tokens, fonts or
   components the direction needs are fine; add them to the theme, not inline.
6. Verify as in `fix` step 5, then the fresh-eyes review.

### promo (store screenshots, feature graphic, video)

Same gates, read for marketing assets ([`references/tells.md`](references/tells.md)
§ Promo). Extra rules: every pixel matches the real app (nav labels, feature names,
supported platforms); demo numbers are ones the app can produce; no "free"/"best"/"#1" on
store preview assets (Google Play and App Store guidance). Judge store shots at thumbnail
size first. Render, then view the images before judging.

## Report format

```
Unbland · <mode> · <scope> · contract: <path | inferred>
craftlint: FAIL n · WARN n · REFLEX n (top gates: R8 172, R7 191 …)

Floor (fix before ship)
1. F1 · lib/…/challenge_card.dart:150 · white text on a light gradient card, 1.25:1 · seen
   Fix: on-colour text token on the fill, or a solid surface with an accent border.
Reflex (fix or waive)
…
Polish
…
Look: <signature, type, palette, composition: what works, what's bland> · next craft move
Fresh-eyes review: <ship | fix | rework> · <its top findings>
Keep: <what is already good and must not be diluted>
```

Rank by cost to the user, not by count. One line of "why it reads as AI or hurts users"
per finding. Group repeats ("R8 inline fontSize · 172 hits in 41 files · move to theme
styles screen by screen") instead of listing them all.

## Guardrails

- **Never break working code.** State, providers, routing, analytics and a11y survive intact.
- **Don't trade one cliché for another.** Gradient → glow, or emoji → icon-in-a-tinted-tile, is still a default.
- **Don't flatten.** Stripping every effect until only grey cards remain is the other kind of slop. Replace a removed default with a better move.
- **The user's choices win.** A look picked on purpose stays, however bold; record it and make it pass the Floor. Never talk a user out of a style; raise only Floor risks and execution issues.
- **No house style of our own.** This skill has no preferred aesthetic. Dark, light, maximal, minimal, retro, playful, editorial are all fine when chosen.
- **Evidence, not accusation.** A tell shows a default nobody chose; it doesn't prove a model made it.
- **Don't manufacture problems.** If a screen is already distinctive, say so.
- **Fit the screen.** A settings screen rarely needs a hero moment; an onboarding or results screen often does. Spend boldness where the user's attention is.
- **Copy:** sharpen microcopy in the contract's voice; never invent claims.
- **No mass rewrites** of known debt without a file-level plan the user approved.
