# Gates

The one list of what unbland refuses. `craftlint.mjs` implements the gates marked
**M**; the rest are judged. If the script and this file disagree, this file wins. "Theme
token" means the project's colour class (`AppColors.*` by default) or `ColorScheme`.

**Tier:** **Floor** never ships and can't be waived; it protects users and never limits
style. **Reflex** is a default a model falls into: replace it, or earn it and keep it on the
record. **Polish** is craft detail: answer it, never blocking.

**Check:** **M** craftlint (static) · **S** seen in a screenshot · **J** judged by reading
the code and the screen.

**Grades in craftlint:** `FAIL` (Floor, certain) · `WARN` (suspected: confirm and fix, or
dismiss) · `REFLEX` (fix or waive) · `NOTE` (bookkeeping) · `WAIVED` / `DISMISSED` (reason
recorded on the line).

## Waivers

On the flagged line or the line above:

```dart
// craft: waive R4 group emoji are user-picked content, not icons
// craft: dismiss F2 48dp hit area comes from the parent InkWell
```

The reason names something on this screen or the product and is 12+ characters. Floor
gates can't be waived. A Reflex used on purpose across the app is a house style: write it
into the contract's "Allowed on purpose" and allow it project-wide in `craft.config.json`:

```json
"allow": { "R1": "sunrise gradient is the brand: the app tracks morning light" }
```

## Floor

| Gate | Check | The defect | The fix (Flutter) |
| --- | --- | --- | --- |
| F1 | M/S | Contrast under 4.5:1 for text, 3:1 for large text (≥ 18sp bold, ≥ 24sp) and icons. White text on light fills (lime, yellow, amber, light gradients): white on `#C5F75A` is 1.25:1. | The on-colour token (`onPrimary`) on light fills; grade pairs with `craftlint contrast`. Tertiary/hint greys are for hints and disabled states, not content. |
| F2 | M/S | Tap target under 48 × 48dp, or two targets closer than 8dp. `shrinkWrap`, `VisualDensity.compact`, `minimumSize` < 48, a 36dp `SizedBox` around an `IconButton`. | Keep the visual small, grow the hit area: default `IconButton` constraints, a 48dp hit box, `MaterialTapTargetSize.padded`. |
| F3 | M | `Color(0x…)` / `Color.fromARGB` in a screen or widget. | A named token in the colour class (third-party brand colours too, e.g. `whatsapp`). |
| F4 | M/S | `TextScaler.noScaling`, `textScaleFactor: 1`, fixed-height boxes that clip text at 1.3×. | Let text scale; `minHeight` not `height`; `maxLines` + ellipsis where space is truly fixed; test at 1.3 and 2.0. |
| F5 | M/J | A looping or decorative animation with no reduce-motion path. | `MediaQuery.disableAnimationsOf(context)` → show the end state; keep functional motion short. |
| F6 | M/J | `IconButton` without `tooltip`; `GestureDetector`/`InkWell` around an icon with no `Semantics`; `CustomPaint` with no value; meaning by colour alone (▲/▼ only green/red). | `tooltip:`; `Semantics(label:, value:, button: true)`; pair colour with an icon or word. |
| F7 | J | Invented facts: user counts, ratings, "studies show", testimonials, fake people in real UI; demo numbers the app's logic can't produce. | Remove, or use real data; compute demo numbers with the app's own logic. |
| F8 | M/J | A data view that shows nothing while loading, swallows errors (`error: (_, __) => const SizedBox.shrink()`), or has no empty state. | Every state in `states.md`; errors say what happened and offer retry. |
| F9 | S/J | Overflow stripes at 320dp; last item hidden under a floating nav; inputs under the keyboard; content under system bars. | `SafeArea`, bottom padding ≥ nav height + inset, `Flexible`/`Expanded`, scroll with `viewInsets`. |
| F10 | M | A card inside a card (any of `cardWidgets` nested). | One containment layer: inner groups become rows, dividers or a raised fill without a border. |
| F11 | M/J | A claim the product can't back (contract § Product truth); "free", "best", "#1" on store preview assets. | Show and say what exists today. |
| F12 | J | Back gesture or button overridden or broken; destructive action without confirm or undo. | `PopScope` only to protect unsaved work; confirm dialog or undo snackbar. |

## Reflex

Reflex gates flag a technique that shows up by default, not a technique that is wrong.
Each one has two ways out: **replace** it with a stronger move, or **earn** it and keep
it. Earned means chosen for this product, built from tokens and repeated as a system,
rationed to one job per screen, and passing the Floor
([`craft.md`](craft.md) § When a technique is not a tell). Earned choices get a line waiver or a
project-wide `allow` entry in `craft.config.json`.

| Gate | Check | The tell | Why it reads as made-by-default | Replace with | Earned when |
| --- | --- | --- | --- | --- | --- |
| R1 | M/S | Decorative gradient fills on cards, buttons, headers. | The first thing every generator adds to look "premium". | The signature set big on a solid surface; colour from the palette. | The gradient has a product reason (sky, heat, progress, a photo's colours), a fixed angle and stops from tokens, and text on it passes F1 at both ends. |
| R2 | M/S | Radial glow blobs and halos behind content (login, splash, onboarding). | The "aurora" background is the most recognised AI hero. | The logo, illustration or number as the focal point on a plain or textured ground. | The glow is the brand's own light (a mark, a product photo), sits in one place, and stays still or honours F5. |
| R3 | M/S | Glass: `BackdropFilter` / blur panels. | Second-generation "premium" default. | Solid raised surface with a hairline border; elevation by lightness. | Rich content moves underneath (map, photo, feed), the fill is opaque enough for F1, and it runs smoothly on low-end Android. |
| R4 | M | Emoji as icons or decoration in chrome: chips, buttons, headers, empty states, onboarding options, "Done 🎉". | Emoji stand in for an icon nobody chose and render differently on every OEM. | One icon family or the brand illustration. | User content, or a playful voice the contract sets on purpose, rendered with a bundled emoji font so it looks the same everywhere. |
| R5 | M | Tracked-caps eyebrows (`.toUpperCase()`, `letterSpacing` ≥ 1) above headings and as labels. | The eyebrow above every heading is the strongest template tell. | Sentence case, body face, one step smaller, untracked, or nothing. | Caps labels are part of a type system (an editorial or instrument direction), used for one role only, not above every heading. |
| R6 | J/S | Box-everything: every block is the same card with the same border, radius and padding. | No hierarchy: nothing matters more than anything else. | Signature on the background at size; secondary items as rows with dividers; vary weight, not boxes. | Cards are the content (a deck, a gallery, swipeable items) and vary in size or emphasis by importance. |
| R7 | M | Off-scale spacing (6, 10, 14, 18, 22 …) and the same gap everywhere. | Uniform or random spacing has no rhythm. | The contract's scale; more space above a heading than below it. | The project's own scale includes the value (set `spacingScale`). |
| R8 | M | Inline `fontSize:` / `TextStyle(...)` instead of `Theme.of(context).textTheme`. | Type drifts screen to screen; sizes nobody chose. | Theme text styles; `copyWith(color:)` only. Fix per screen as it's touched. | A one-off display size for the signature, named in the theme (`displayHero`), not typed inline. |
| R9 | M/J | Template copy: unlock, elevate, seamless, supercharge, journey, level up, awesome, amazing, "Oops! Something went wrong", exclamation marks everywhere. | Copy that fits any app says nothing about this one. | Concrete, in the contract's voice: what happened, the number, the next step. | The voice is deliberately playful or loud and the line still says something specific to this product. |
| R10 | J | Mono as costume: monospace on labels, captions or words. | Mono signals "data" only when it's data. | Mono for numbers, codes and measurements. | Mono is the brand face (a dev tool, a terminal aesthetic) and used consistently. |
| R11 | J/S | Shimmer skeletons for everything, including fast loads and single numbers. | Skeleton-everywhere is a kit default. | Last known value or a small indicator. | Slow load with a known layout. |
| R12 | M/J | Bouncy or elastic curves; the same entrance on every widget; count-up on every number. | Motion with no job. | Ease-out curves, 150–250ms; one entrance per screen; count-up on the signature, once. | Springy motion is part of a tactile or playful direction, tied to touch or a real milestone, with an F5 path. |
| R13 | M | Icon inside a tinted rounded tile, leading every card and row. | Most common card tell after the gradient. | Inline icon beside the text, or none. | The icon is the content (app logos, categories with their own colours) or the tiles carry custom illustration. |
| R14 | S | The accent over ~10% of a screen, or two accents fighting in one card. | When everything is highlighted nothing is. | The accent marks one signal per region. | The colour is the ground, not a highlight (a full-bleed brand screen), with on-colours that pass F1. |
| R15 | S | Everything centred on content screens. | Centred stacks are the generator's default layout. | Left-aligned content; a deliberate grid. | Hero, onboarding, empty, success and splash screens, or a symmetrical layout the direction sets. |
| R16 | M | Coloured glow shadows (`BoxShadow` in an accent colour). | Neon glow on dark is an AI dark-mode default. | Separate by surface step; one shadow direction app-wide. | Glow is feedback (a live state, a just-completed goal), not decoration on every card. |
| R17 | J/S | Untouched Material defaults: default `AlertDialog`, `SnackBar`, progress colour, white spinner on a light button, default `TextField`. | Unthemed components read as unfinished. | Theme them once in the app theme. | Never: always theme them. Stock Material styling chosen on purpose still goes through the theme. |
| R18 | M | `Colors.white` / `Colors.black` in screens. | Pure white/black is usually off-palette next to tinted surfaces. | Text, on-colour and background tokens; `Colors.transparent` is fine. | A token that happens to be pure white or black, referenced by name. |

**Bland** (J/S, not a gate, reported under Bland): a screen with no tells and no point of
view: equal-weight type, grey surfaces, no signature, nothing memorable. Removing defaults
without replacing them causes it. Suggest the next craft move from [`craft.md`](craft.md).

## Polish

| Check | What to look for |
| --- | --- |
| P1 | Counters and scores use tabular figures (`FontFeature.tabularFigures()`) so digits don't jiggle. |
| P2 | Nested radius: inner radius = outer radius − padding. |
| P3 | Plurals and numbers: "1 item" vs "2 items"; digit grouping; durations as "2h 10m"; locale-aware formats. |
| P4 | Haptics on meaningful moments only, never on scroll. |
| P5 | Ripples clip to the shape (`InkWell` `borderRadius` matches the container). |
| P6 | Long names and translated text: ellipsis on one line or wrap to two; never cut mid-glyph. |
| P7 | One icon family and weight; no mixed outlined/filled in one row. |
| P8 | Borders one weight; no double borders where a card meets a list. |
| P9 | Optical alignment: icon and text baselines line up; numbers align right in tables and ranks. |
| P10 | Microcopy in the contract's voice. |
