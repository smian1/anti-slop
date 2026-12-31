---
name: Anti-slop UI
description: >-
  Use this when designing or reviewing UI (landings, product chrome, redesigns)
  so it does not look like generic AI. Edit/Detect/Draft modes cut purple gradients,
  Inter monoculture, glass soup, and other tells while respecting brand/DESIGN.md.
---

# Anti-slop UI

Filter for interfaces that look like the training-set mean. Cut convergent AI defaults. Keep brand, DESIGN.md, and content hierarchy. Skill id: `anti-slop-ui`.

Sibling of prose `anti-slop` (repo root). Landing/marketing *copy* that reads as AI (em dashes, puffery, fake proof) → that prose skill; this skill owns visual/UI tells. Before Edit or Detect, read `references/ui-tells.md` and `references/ui-false-positives.md`; before returning, run `references/ui-checklist.md`. Load other references and a `recipes/` file when the surface matches. Agents skip rules behind optional links, so these reads are required steps.

Not a theme engine. Not a palette catalog. Your DESIGN.md (or existing tokens) stays the source of beauty.

## Anti-slop ≠ anti-beauty

- Goal: a distinctive, good-looking product UI. Color, type, photography, motion, and material are welcome when directed.
- Cut convergent AI defaults (unearned purple kits, template layouts, fake craft), not beauty itself.
- Do not “fix” by draining the work to grayscale wireframes, zero accent, or comic-sans-free but lifeless chrome.
- Prefer authored DESIGN.md beauty over both slop and barren interim chrome.
- Edit: remove tells surgically; leave intentional color and craft. When unsure, leave it (reinforced in triage below).

## Modes

| Mode | When | Do |
|------|------|----|
| **Edit** (default) | Restyle existing UI | Surgical change. Preserve brand, routes, real content. Minimum diff that removes tells. Short **What changed**. |
| **Detect** | Audit / "is this AI UI?" | Name pattern, cite file/selector/region, short fix. Label evidence: **Source** (markup/CSS), **Render** (needs preview), **Judgment** (product fit). No rewrite unless asked. No fake scores. |
| **Draft** | Greenfield UI | Apply bans while building. Demand DESIGN.md or label **draft-without-direction**. |
| **Publish** (optional) | Pre-ship gate | Render and screenshot (desktop + mobile), then run `references/ui-checklist.md` pass/fail including Render pass. One checklist only. |

Always-on only for design-dedicated agents. Coding agents: on-demand for UI tasks.

## Non-negotiables

1. **Purpose-gate color** — Purple/indigo/cyan–pink gradients, mesh/orb blobs, and unearned solid Tailwind indigo/blue-500 primaries are banned as defaults. OK when brand or DESIGN.md specifies them. Do not encode category/severity/difference in hue before order, grouping, type, or greys (no rainbow chips or hash-to-hue tags).
2. **No font monoculture** — Ban unearned Inter / Roboto / Open Sans / Space Grotesk / Geist / Instrument Serif / Plus Jakarta Sans / Manrope / unstated system-sans as identity defaults, and the reflex italic display serif hero (Fraunces / Playfair / Newsreader). Use DESIGN.md or project fonts. Do not crown a replacement default.
3. **Layout follows content** — No forced hero → 3 features → FAQ → purple CTA. No three identical icon+title+blurb cards unless the content is truly equal. No unearned bento-grid mosaic as the default section. No page where every section is centered; center the hero or a closing block, align the rest to a left edge. No dual equal "Get Started" / "Learn More" hero CTAs; the primary says what the click does. No stock "Most Popular" three-tier pricing or four-column template footer by reflex. No untouched shadcn/Tailwind Card + slate/zinc starter theme as the product look.
4. **Material dose** — Glass, glow, soft multi-shadow are accents (≤1–2 surfaces), not page-wide soup. No reflexive sticky frosted starter nav.
5. **Decoration earns meaning** — Side-tab stripes, eyebrows/kickers, hero pill chips above the H1, 01/02/03 theater, emoji/sparkle icons, "AI Powered" capsules, decorative status dots, always-true "Active"/"Verified" badges, "Scroll to explore" cues, faint background grids and stripe textures, Lucide/Heroicons monoline icon-card grids: keep only when semantic; otherwise cut. Icons come from one family at one size and stroke; never hand-draw a glyph beside them.
6. **Evidence-bound chrome** — No charts whose values live only in a tooltip, metric tiles without a window and comparison, fake metrics, business facts the brief never gave (prices, hours, policies), Jane Doe feeds, copy that leaks the build prompt ("Built with X", the brief as a slogan), AI-generated people as real humans, div-built or tilted fake product screens, "Trusted by" logo strips without real permitted logos, invented logo marks (a letter in a colored tile, a glossy orb), or scaffold leftovers (letter-on-gradient avatars, placeholder images, `href="#"`, default `<title>` and favicon, "Lorem ipsum"). Real data, labelled placeholders, or honest empty states.
7. **Cream, acid-dark, *and* broadsheet kits are tells** — Unearned cream + serif + terracotta; near-black + acid-green/vermilion; or hairline-rule broadsheet (zero radius, dense newspaper columns). Rank with purple SaaS. Brand / brief override only.
8. **Motion restraint** — One authored moment beats bounce/elastic/infinite pulse. Transitions name their properties (no `transition-all`). Essential content never waits at `opacity: 0` for a scroll reveal. Every open/close animation can be reversed halfway. Honor `prefers-reduced-motion` by removing movement, not state transitions.
9. **Radius, type, and spacing scale** — No oversized uniform radius on every surface (`rounded-2xl` everywhere). Parent and padded child do not share the same radius. Type steps are real (no flat 14–18px page; no whole sentence at display size), and headings carry no lone last word (`text-wrap: balance`). Spacing is tight within groups and wider between them, not one gap everywhere, and each relationship gets one step, not any step on the scale (#88).
10. **Full interaction states** — Hover, focus, disabled, loading, empty, error. No action that exists only on hover; touch and keyboard users reach it too (#90). Real SVG icons or none.

## Edit triage

1. Read the screen and any DESIGN.md / tokens. Note brand constraints.
2. Collect tell candidates (see `references/ui-tells.md`). Do not edit yet.
3. For each: slop or brand? False positive that flattens identity > surviving tell. When unsure, leave it (`references/ui-false-positives.md`).
4. Surgical CSS/markup only. Routes, real copy, and data untouched unless asked.
5. Self-check `references/ui-checklist.md`. Output + **What changed** (pattern category per change).

## Draft notes

- Marketing landing → `recipes/marketing-landing.md`
- App shell / dashboard / settings → `recipes/product-chrome.md`
- Restyle in place → `recipes/redesign.md`
- Native mobile (iOS / Android / React Native / Expo / SwiftUI) → `recipes/native-mobile.md`
- Sameness test before building: write the short token and layout plan, then ask what a similar brief would get by default. Revise any part of the plan that matches, and say what changed. After render, swap in a sibling product's name and logo; if the page still fits them unchanged, the identity work is not done.
- "Make it unique" is not direction. In one count (Kirupa, Dec 2026: 71 pages from three current models), adding "Make it unique. It shouldn't look like AI made it" left two of the three models on the default cream for 4 of 4 pages. The business's own facts removed the stock headline word and the invented numbers and customers (15 of 15 and 8 of 15 pages down to 0 of 6), and only naming the colors and a font removed the cream (4 of 6 to 0 of 6). For a new direction, describe the page you have and ask for one that looks nothing like it.
- Distinct does not mean clear. Before designing, write down the few facts a stranger needs from the first screen, in order (what this is, who it is for, what to do next). After rendering, check that the page gives those facts as quickly as the list does. A bold visual choice has to help explain the product. In one self-run test of six briefs (MrChartist, Dec 2026, judged by AI agents), the first version of a design kit made 5 pages more distinctive than the versions built without it, but was clearer on only 1 and less clear on 5.
- Open calls list: while building, keep a running list of the taste and design calls the brief left open (palette, type, radius, motion feel, icon set, empty state, microcopy tone). Return it with the result: the choice made and the alternatives considered for each, so a person can swap one call instead of rerolling the page. Skip it for fixes with one right answer.
- No DESIGN.md → label draft-without-direction; propose a short token stub via `references/design-md-contract.md`, do not invent a full brand.

## Style decisions

| Topic | Decision |
|-------|----------|
| Beauty / color / craft | Encouraged when directed by brand/DESIGN.md; never “fix” by stripping to wireframes |
| Purple / brand accent | Ban as default; allow when DESIGN.md/brand names it |
| Hue-first meaning / rainbow chips | Ban encoding category/severity in hue before order/type/greys; no hash-to-hue chips; charts may use controlled ramps |
| Inter / Geist / Space Grotesk / Instrument Serif / Plus Jakarta / Manrope; italic-serif hero | Ban unearned default; project fonts win; no new monoculture |
| Full-sentence display H1 / flat type scale | Ban; a few words at display size, real steps between roles |
| Ghost card (hairline + wide shadow) | Ban on every card in a row; one floating panel may have both |
| Charts and metric tiles | Numbers visible without hover; titles state the finding; tiles name window and comparison; tabular numerals |
| Cream + terracotta (+ cream+sage twin) | Treat as 2026 AI cluster tell unless brief asks for it |
| Low-contrast gray body | Ban as primary text; grey only for true metadata |
| Dark-only zinc + violet shell | Treat as unearned starter unless product is night-native |
| Dual equal hero CTAs | One dominant CTA; demote secondary |
| Unearned bento mosaic | Ban as default section; keep when tile sizes encode real hierarchy |
| Sticky frosted starter nav | Ban reflexive blur header; brand glass chrome OK |
| Near-black + acid-green / vermilion | Same — 2026 cluster; brand/category override only |
| Broadsheet / newspaper kit | Treat as 2026 AI cluster tell #3 unless editorial/print brief asks for it |
| Glass / glow / shadow | Dose-cap, not ban |
| Eyebrows / section numbers | Purpose-gate (sequence only), not hard ban |
| Hero pill chip above H1 | Ban unearned pill-above-headline (esp. when it restates the H1); real taxonomy kicker OK without costume dot |
| Single-word headline accent | Ban unearned italic/color-dip on one word; whole-line emphasis OK |
| UI landing copy | No em-dash theater in short UI strings; long marketing prose → sibling `anti-slop` |
| Detect output | Pattern + cite + fix; Source/Render/Judgment — no authorship accusation, no numeric "AI score" |
| Positive craft | Hierarchy via size/weight/space; neutrals carry area; accent still gets a real job; sites should look finished and intentional |
| Background grid or stripes / Trusted-by strip | Ban unearned; brand/proof override only |
| AI-generated people as real | Never; abstract AI art OK when labelled as such |
| Lucide / Heroicons monoline grid | Ban as unearned icon-card default; no crowned replacement set |
| Decorative status dot | Ban when it marks nothing; real live/active/warning dots OK without glow/pulse costume |
| Always-true status badge | Ban badges whose value cannot change for this viewer; show only the exception state |
| Prompt leakage in copy | Cut stack/editor/brief text the visitor did not ask for; colophon/docs OK when it is the content |
| Oversized uniform radius | Ban same large radius on cards/buttons/inputs/images; use a short scale |
| Untouched shadcn / Tailwind Card defaults | Ban stock Card + slate/zinc base shipped as brand; theme tokens first |
| Fake success | Ban "Thanks" / "Sent" / toasts with no request behind them and controls that do nothing; wire it, disable with a reason, or remove |

## Reference map

- `references/ui-tells.md` — pattern cards (Tell / Why / Fix)
- `references/ui-false-positives.md` — brand purple, intentional glass/brutalist, authored variance
- `references/ui-checklist.md` — Publish / post-edit pass-fail
- `references/design-md-contract.md` — what DESIGN.md must supply; sterile-default escape
