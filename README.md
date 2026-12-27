# Unbland

Design skill for beautiful Flutter™ apps without AI slop. Works with
[Claude Code](https://docs.claude.com/en/docs/claude-code/skills) and [Kiro](https://kiro.dev).

Unbland helps you find a visual direction rooted in your product and build screens that
look designed, not generated. It flags the defaults AI generators reach for and the
accessibility gaps they leave behind, then fixes them inside your app's own design system
instead of swapping one cliché for another or flattening the screen to grey.

No style is banned. Gradients, glass, glow, bold colour, big type and playful motion are
all fine when they're chosen for the product, built from your tokens and accessible. Only
the accessibility and honesty Floor is non-negotiable.

- **Craft guidance:** direction, type pairing, palette, composition, depth and motion
  ([`craft.md`](skills/unbland/references/craft.md))
- **AI design tells:** unchosen gradients, glow, glass, emoji icons, tracked-caps eyebrows,
  card-in-card, template copy, and the bland look left when they're stripped
- **Mobile UX defects:** contrast, 48dp targets, text scaling, missing loading/empty/error
  states, reduce motion, safe areas
- **Design-system drift:** raw colours, inline font sizes, off-scale spacing
- **Product truth:** no invented stats, testimonials or features; no "free"/"best"/"#1" on
  store preview assets

## Modes

| Mode | What it does |
| --- | --- |
| `audit <path>` | Report only, edits nothing |
| `fix <path>` | Smallest edits that clear the findings, inside your existing theme |
| `build <screen>` | New screen with a chosen direction and all states, critiqued before code |
| `promo` | Store screenshots, feature graphic, promo video |

Findings are tiered: **Floor** (F1–F12, never waivable), **Reflex** (R1–R18, replace the
default or keep it on purpose with a reason) and **Polish** (P1–P10, advisory). See
[`skills/unbland/references/gates.md`](skills/unbland/references/gates.md).

## Install

Copy `skills/unbland` into your project's skills folder:

| Agent | Path |
| --- | --- |
| Claude Code, one project | `.claude/skills/unbland/` |
| Claude Code, all projects | `~/.claude/skills/unbland/` |
| Kiro, one project | `.kiro/skills/unbland/` |

macOS / Linux:

```sh
git clone https://github.com/tarslabs-dev/unbland /tmp/unbland
mkdir -p .claude/skills            # or .kiro/skills
cp -r /tmp/unbland/skills/unbland .claude/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/tarslabs-dev/unbland $env:TEMP\unbland
New-Item -ItemType Directory -Force .claude\skills | Out-Null   # or .kiro\skills
Copy-Item -Recurse $env:TEMP\unbland\skills\unbland .claude\skills\
```

## Use

Ask in plain words ("audit the home screen", "does this look AI-generated", "make this
screen beautiful", "give the app a bolder look") or invoke `/unbland audit lib`.

## craftlint

Unbland ships a zero-dependency linter (Node 18+) for the code-certain checks. Run it from
your project root:

```sh
node .claude/skills/unbland/scripts/craftlint.mjs lib --summary
node .claude/skills/unbland/scripts/craftlint.mjs lib --gate F1,F6
node .claude/skills/unbland/scripts/craftlint.mjs contrast "#FFFFFF" "#C6F432"
node .claude/skills/unbland/scripts/craftlint.mjs tokens
```

Optional project settings go in `craft.config.json` at the project root; see
[`references/config.md`](skills/unbland/references/config.md). A design contract
(`DESIGN.md`) can be started from
[`references/contract-template.md`](skills/unbland/references/contract-template.md).

## License

[MIT](LICENSE)

---

Flutter and the related logo are trademarks of Google LLC. Unbland is not endorsed by or
affiliated with Google LLC.
