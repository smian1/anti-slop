# DESIGN.md contract

This skill is a filter. Beauty comes from project direction — usually a `DESIGN.md` (or equivalent tokens / brand guidelines).

## Minimum DESIGN.md should name

| Token | Purpose |
|-------|---------|
| **Brand / product one-liner** | Who it is for; what must never look generic |
| **Color** | 4–6 named hex (bg, surface, text, muted, accent, status) |
| **Type** | Family(+ies) and roles (display, body, mono) — with license/source; the smallest size allowed; the full size and weight ladder (every size and weight the UI may use) |
| **Radius + spacing** | Small scale (e.g. 4/8/12/16…); which controls get which radius |
| **Elevation** | When shadow/border is allowed |
| **Numbers** | How values are written, once for the product: thousands and decimal separators, currency symbol placement, cents treatment, true minus for negatives, when to abbreviate (1.2k) and when to show the exact count |
| **Motion** | Static / hover-only / one entrance — and reduced-motion policy |
| **Do / don't** | Brand-specific overrides (e.g. "we *are* purple") |

Optional: density, photography style, icon set, dark/light rules.

## Write rules an agent can check

An agent reads every line and guesses at adjectives. "Keep spacing generous", "modern", or "clean" gives it nothing; "8px inside a group, 32px between groups" does.

- Each rule names a value, a token, or a do/don't the output can be checked against. A scale is not a rule: "use the 4px scale" leaves every step equally valid to the agent, so it uses all of them. Name each step by the relationship it serves and write the choice as ordered questions (two parts of one fact? a label and its target? siblings? groups? sections? regions?), first yes wins, plus one padding per container type. One team's spacing guide written that way took agents from about 10 in-between spacing values per screen to none, and won a blind side-by-side every round; put the questions in the skill the agent loads, not only on the design site.
- Each component lists its states (hover, focus, disabled, loading), what it is not for and what to use instead (`badge`: statuses, not categories or counts), and, when it helps, one short snippet. Without them the agent invents a new pattern on every generation or picks the wrong piece.
- Mark how strong each rule is (must, must not, should) and list the combinations that don't exist ("must not: ghost variant with destructive tone; use secondary"). "Avoid … where possible" reads as optional on one run and absolute on the next, and an agent asked for a small destructive ghost button builds one unless a line forbids it. Write "keyboard accessible" out as keys (Enter and Space activate, Escape closes, where focus goes after close). Then ask the agent the same question about the docs a few times: in about 1,000 agent runs against design-system docs, short answers (a token name, yes or no) came back the same, while prose answers shared only 28–61% of their words across reruns.
- Say what happens when a component is missing: the agent adds it to the system (or stops and names the gap), then uses it. "Never create new elements" alone fails the first time the system lacks one, and the agent builds it inline anyway.
- Move the mechanical rules into a linter and have the agent run it after every edit (one line in `AGENTS.md`, or a post-edit hook): raw colors and arbitrary values off the token scale (`bg-pink-500`, `p-[13px]`), color or font literals outside the token block, restyling a component that owns its own spacing, and names the system doesn't have (tokens, components, props, variant values). Write each error so it names the allowed move ("Button owns its padding: use size sm or lg, or gap on the parent"), not only the ban. The agent reruns it until it reports zero findings; any finding left gets a written reason in the final message. Keep judgment rules (hierarchy, what the user scans first) in prose. To sort a rule, ask whether a check can catch the wrong output, not whether a machine can decide every case: one team sorting 1,419 agent rules found 681 judgment calls with the first question and 123 with the second ("cards have no shadow" became a lint on an element with a border, a white background, and a shadow class). Delete rules that only restate what the code or types already say.
- Give the agent the real names and check them; prose alone leaves most of the errors. In one benchmark (240 runs per arm, 6 models, counted by the tool under test) a skill alone cut design-system errors per run from 0.85 to 0.42, a check on every edit cut them to 0.05, and a tool that returned the system's components and tokens to 0.01, with no change in type-check pass rate. Ship the names list with the package and point to it from `AGENTS.md` so it is read without being asked for. In another team's test, pointing the agent at the component package took hard-coded colors and sizes on one screen from 51 to 0 and its own CSS from 204 lines to 19; which component to use when still needed written rules.
- Read repeated overrides as gaps in the system. When the same classes keep landing on one component (one team found `<Panel padding="none" className="px-3 py-2">` written 41 times because the padding scale had no dense step), propose the missing variant or token to the owner, then move the overrides onto it. Don't write the override a 42nd time.
- On an existing codebase, record what the linter already finds as a baseline and hold only the lines you add to zero. In the same report the first run found 1,035 problems in a codebase that already had a design system; with a baseline, overrides fell from 377 to 175 over 19 days while UI files grew from 1,328 to 1,589. A check that starts at a thousand findings gets switched off.
- Test the system, not one page. Give the agent a deliberately open prompt and ask for 20 to 30 variations of one component (or run several unrelated briefs), then lay them side by side. A bad pattern that keeps coming back is a gap in the rules: tighten the lint rule, the instruction, or the variant, then rerun the same prompt and compare. Expect a ban to move the default, not remove it: in one 480-page ablation, a guide that moved pages off Inter put Merriweather on 37 of 96 and left headings less varied than no guide at all. Check the replacement across the set too. Rerun on each model you build with and compare within one model: in the same benchmark one model's default was decorated (badge pill, gradient hero, glowing cards), where a design skill cut its weighted tell score from 4.93 to 2.18 per page (lower on 8 of 8 neutral briefs), and another's was bland (centered hero, Inter, blue button, three placeholder cards), which tell detectors barely see. Keep a no-skill run in the comparison: in a 1,100-page test of 18 anti-slop skills (one 14-tell checker, no human vote), 6 left more tells than installing nothing on Claude and 5 did on GPT, no skill won on both, and one added line (*Avoid unnecessary secondary labels and descriptions. Let the layout do the explaining.*) beat 11 of them on Claude (12.5 to 8.5) but changed nothing on GPT. A rule set that has not beaten the bare model on the same briefs, on the model you ship with, is a guess.
- One rule source per question. Two design skills, or a skill plus a DESIGN.md / `CLAUDE.md` / rules file, that give different fonts, radius, palette, or spacing do not average out: the agent follows one of them per run (Claude Code's memory docs say contradicting instructions get picked between arbitrarily, and user-level and project rules don't override each other). Load one design skill at a time. Let the project's DESIGN.md own the values and use this filter for tells only; before building, delete or reconcile any line that disagrees across the loaded files.
- Keep DESIGN.md values identical to the token file, or generate one from the other. When the two disagree the agent copies the code: in one measured build the guide said 16px card corners, the code said 24, and the agent shipped 24.

## Keep corrections

A design correction that stays in the chat is lost; the next session repeats the mistake. When the owner corrects UI, write it into DESIGN.md before the session ends.

- Count silent edits, repeated nudges ("smaller", "still too big": record where they landed), and reverts, not only explicit "no, do X".
- Write the rule at the class level (raised surfaces, dropdowns), not the one screen, with a value or token and the owner's why in their words. If they gave no reason, mark yours *inferred* and confirm it. A wrong why gets stretched to cases it doesn't fit.
- Skip one-off tweaks (this page's headline, this campaign's color).
- If an existing rule already said it, the rule failed: make it stricter (a number, a token, "never") or move it into the linter. Don't add a duplicate.
- Propose the rules and write only what the owner approves.

## Sourcing it from references

When the owner has taste but no file:

1. Collect 3–5 screenshots of sites they like. Describe what each does well (layout, type, color, spacing). Edit nothing yet.
2. Let the owner pick the parts they want. Wait for the answer.
3. Write DESIGN.md with real values (sizes, weights, hex, spacing, radius). Mark anything read off a screenshot as an estimate. One screen at most.
4. Wire it in with an import, not a sentence: in Claude Code an `@DESIGN.md` line in `CLAUDE.md` loads the file into context with it, while "Read DESIGN.md before any UI work" leaves opening it to the agent. Put the import in the file that actually loads: with both `CLAUDE.md` and `AGENTS.md` in the project, Claude Code reads only `CLAUDE.md` by default, so a pointer that lives only in `AGENTS.md` goes unread there. Write the import as plain text; inside backticks or a code block it is skipped. An import does not save context: the imported file loads with `CLAUDE.md` on every task, backend work included, and Claude Code's docs advise keeping that file under about 200 lines. If DESIGN.md is long and much of the repo is not UI, keep a short core (tokens, bans, primary patterns) where it imports, and move the rest into a path-scoped rule (`.claude/rules/ui.md` with `paths:` set to your UI files), which loads only when the agent reads or edits a matching file. If you use Google's DESIGN.md format, check it with `npx @google/design.md lint DESIGN.md`.

Borrow the references' decisions, not their brand. No clones.

## Research the agent designs from

Hand the agent findings with a recommendation each, not the raw feedback. In one test (2 tasks, 8 designs per condition, same prompt and design file, blind scorecard), designs built from a researcher's findings and recommendations met 77.9% of criteria against 69.5% from about 100 raw user comments. A need a few comments raised (whether a cancelled flight costs loyalty miles) was in every design built from findings and in none built from the comments. Write each finding as the problem, how many people hit it, and what to build.

## When DESIGN.md is missing

1. **Edit / Detect** — work from existing CSS variables, Tailwind theme, or shipped brand. Cite what you found.
2. **Draft** — label output **draft-without-direction**. Propose a short token stub (table above), do not invent a full marketing identity.
3. Do **not** fill the void with purple gradients or cream–terracotta. Sterile + honest > fake brand.
4. Point maintainers at their own brand or collections like [getdesign.md](https://getdesign.md) — do not vendor hundred of brand files into this skill.

## Sterile default vs slop

Sterile is an interim safety state only when direction is missing, not the target aesthetic. The target is directed tokens that look good.

| Interim sterile (only when direction is missing) | Slop (cut) |
|-----------------------------------------------|------------|
| Flat neutrals, clear type, real hierarchy, no decoration | Gradient orbs, Inter-everywhere, glass soup, fake metrics |
| “Needs DESIGN.md” labelled | Looks finished but mean or fake |

Raising liveliness **with** DESIGN.md is correct. Raising liveliness **without** direction is how purple/cream kits appear. Do not ship wireframe gray as “done”; add direction and make the result look good.
