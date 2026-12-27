# Craft: what replaces the slop

`gates.md` and `tells.md` find AI slop. This file is the other half of every fix: what to
put in its place. Slop has two faces: the **generated default** (purple gradient, glow,
glass, emoji) and the **safe beige** that comes from deleting every default and adding
nothing. Both read as generated. A fix is done when the tell is gone and the screen has a
point of view of its own, executed carefully, that still passes the Floor.

## When a technique is not a tell

Gradients, glass, glow, bold colour, big serif type, illustration, 3D, playful motion,
dense data, centred heroes, even emoji: none of these is banned above the Floor. A
technique earns its place when all four are true:

1. **Chosen:** you can say why this product, on this screen, wants it. "It looks premium"
   is not a reason; "the app tracks sunrise, so the header holds the morning sky" is.
2. **Owned:** it's built from the project's tokens and repeats as a system (same angle,
   same blur, same curve everywhere it appears), so it reads as the brand, not a one-off.
3. **Rationed:** it carries one job per screen. Loud things stay loud only when the rest
   is quiet.
4. **Safe:** text on it passes F1, it respects reduce motion (F5), and it holds at 1.3×
   text and 320dp.

If a Reflex gate fires on something that meets all four, keep it and record why (a line
waiver, or `allow` in `craft.config.json` plus the contract's "Allowed on purpose").

## Find a direction first

Beautiful apps start from a direction, not from components; without one, a model falls
back to generator defaults. In `build`, or whenever the user wants a fresh look, settle
it before code:

- **Take the user's taste first.** References, apps they like, a mood, a brand. Their
  stated look wins over any default in this skill.
- **No direction given:** propose 2–3 directions that differ from each other on real axes
  (palette, type, density, shape, motion), each in 2–3 lines with its signature move. Let
  the user pick or mix. Don't silently fall back to dark-mode-plus-one-accent.
- **Root it in the product.** Pull from what the app is about: its subject matter, its
  users, its place, its time of day, its materials. A running app, a budget app and a
  poetry app should not share a look.
- **Write it into the contract** (Direction + Signature moves) so every screen after the
  first one agrees.

Directions that tend to come out distinctive, as starting points, not a menu to copy:
editorial (big serif display, generous margins, photography); instrument (dense,
tabular numbers, precise hairlines); tactile (soft depth, rounded shapes, physical
motion); graphic (flat bold colour blocks, oversized type, hard edges); quiet utility
(neutral surfaces, one strong colour, motion only on feedback).

## Typography

Type does more for "designed" than any effect.

- **Pair with intent:** one display face with character for headings and the signature
  number, one workhorse for body. Load through `pubspec.yaml` or `google_fonts` and map
  them in `ThemeData.textTheme`.
- **Use real contrast in size:** a signature at 48–72sp next to 14–16sp body reads as
  designed; 20 next to 16 reads as undecided.
- **Tune it:** tighter letter spacing on large display sizes (−0.5 to −1.5), looser line
  height on body (1.4–1.5), tabular figures on changing numbers (P1).
- **Weight is hierarchy:** vary weight and size before adding boxes, colour or icons.

## Colour

- **Build a palette, not a seed:** a tinted neutral ramp (background, surfaces, borders,
  three text levels) plus one or two accents with their on-colours, checked with
  `craftlint tokens`.
- **Tint the neutrals** toward the brand hue. Pure grey next to a coloured accent looks
  unfinished.
- **Bold colour is fine.** A full-bleed coloured screen, a saturated hero, a colour per
  category: all good when the on-colours pass F1 and the colour means something.
- **Dark mode is its own palette**, not inverted light: lift surfaces by lightness,
  desaturate accents slightly, avoid pure black behind pure white text.

## Composition

- **One signature per screen**, set big, placed first. Everything else steps back.
- **Asymmetry and rhythm:** vary block sizes; let one element break the grid (a number
  that bleeds to the edge, an image that runs full width).
- **Whitespace is a material:** group by proximity before adding containers. More space
  above a heading than below it.
- **Mix containers:** signature on the background, a list as rows with dividers, one
  card where grouping really matters. Not six equal cards.
- **Edges and density:** decide per screen whether it's airy or dense, then commit.

## Depth, gradients, glass and glow, done well

- **Gradients:** pick colours that sit close on the wheel or share a lightness; set a
  deliberate angle and reuse it; use them where the product has a reason (sky, heat,
  progress, a photo's own colours). Put text on the flat part, or check F1 at both ends.
  Subtle noise or grain stops banding and makes them feel printed rather than rendered.
- **Glass:** works over rich content that moves underneath (a map, a photo, a scrolling
  feed); pointless over a flat background. Pair the blur with a hairline border and a
  slightly opaque fill so text still passes F1. Check performance on low-end Android.
- **Glow and shadow:** a shadow should match a light source, so one direction for the
  whole app. A coloured glow is fine as feedback (a just-completed ring, a live
  indicator), not as decoration on every card.
- **Elevation in dark mode** comes from lighter surfaces first, shadows second.

## Motion

- **Give every animation a job:** show where something came from, confirm an action,
  or reward a real milestone.
- **Make it physical:** springs and ease-out curves for things the user moves; shared
  element transitions (`Hero`, `OpenContainer` from `animations`) between list and detail.
- **One moment of delight per flow** is enough: a milestone, a first success, an empty
  state with character. Rive or Lottie are fine for these when the art is the product's own.
- **Always** a reduce-motion path (F5).

## Imagery and icons

- **One icon family, one weight** (P7). Custom or brand illustration beats stock packs.
- **Real content beats placeholders:** real photos, real names in demo data, real numbers
  the app can produce (F7).
- **Empty states can have personality:** an illustration or a line of copy in the
  product's voice, plus the one action that fills it.

## Details that make it feel finished

- Theme every Material component once (R17): buttons, inputs, dialogs, snackbars, sheets,
  progress, chips, switches.
- Consistent radius family (P2), one border weight (P8), aligned baselines (P9).
- Pressed, focused, disabled and selected states for every control, not just default.
- Haptics on meaningful moments (P4).
- Copy that sounds like this product (R9, P10).

## Self-check before calling it done

- Would someone recognise this app from a cropped screenshot?
- Is there one thing on each screen that is clearly the point?
- Is every effect on screen there for a reason you could say out loud?
- Did fixing a tell leave something better behind, or just leave a hole?
- Does it pass the Floor?
