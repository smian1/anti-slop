# UI false positives

Prefer leaving a tell over flattening real brand or intentional craft. Detect can still *name* the pattern; Edit should not force a rewrite when override applies.

## Directed beauty is not slop

Strong color systems, illustration, photography, bold type, and rich but authored materials are good when intentional and supported by DESIGN.md or brand direction. Keep them when they do real product or brand work. Anti-slop does not equal flat/no-color; remove defaults, not directed delight.

## Brand override

| Looks like slop | Keep when |
|-----------------|-----------|
| Purple / indigo / violet system | Stripe-class brand purple, DESIGN.md accent, or established product color |
| Multi-hue category or severity colors | Real legend + order/type already carry the rank; chart/heatmap where hue *is* the data; brand taxonomy with named tokens |
| Gradient hero | Brand marketing system already ships that gradient (document the source) |
| Glass / blur | Product *is* glass-forward (visionOS-style, intentional frosted panels) and dose is controlled |
| Soft shadows | Elevation system from tokens; not random per-card glow |
| Rounded pills | Brand explicitly pill-shaped (consumer, playful) with a radius scale |
| Large / soft corners | DESIGN.md names a soft radius system with more than one token (not one `rounded-2xl` on every surface) |
| Dark + neon / acid-green / vermilion accent | Brand or product category (creative tools, gaming) specifies it |
| Dark-only UI | Product is night-native (creative tools, trading, cinema) *and* neutrals are authored, not stock zinc+violet |
| Frosted sticky nav | Product is glass-forward with a controlled dose (not the starter logo/links/CTA blur bar) |
| Grey secondary labels | Truly secondary metadata (timestamps, captions), not body copy |
| More than three greys on a screen (#73) | Chart or heatmap steps where the grey is the data; a separate ramp for dark mode or a coloured surface; a tinted neutral ramp the brand names. Count text roles, not every swatch |
| A nav, menu, checkout, form, or search that works like the ones on other sites | People already know how to operate it (Jakob's Law: users spend most of their time on other sites). Flag a defaulted look or invented content, not a familiar way of working; site layouts were converging before AI (one study of about 200,000 images of 10,000 sites measured layout differences shrinking by more than 30% from 2010 to 2016) |
| Helper text under a field or control | It states a format, limit, or consequence the label cannot (`MM / YY`, "once a month", "deletes for everyone"). Cutting restated copy must not strip operating clues; an icon alone keeps a short label when its meaning is ambiguous. Remove the limit first where you can (a date picker, a parser that takes any common format); a limit that remains (password rules, file type and size) stays visible beside the field and is tied to it with `aria-describedby`. A sentence on how to *operate* a control is different: redesign the control instead |
| Instruction text in an empty state, error, or destructive confirmation (#59) | One or two plain sentences that say what happened (or will happen) and the next step, pointing at a real field, retry, or setting. Edit out "Oops!" and the exclamation mark; keep the instruction |
| Trailing period on a short string | Full sentences in help text, errors, empty states, or toast bodies; abbreviations that need the stop (`Inc.`, `etc.`) |
| Long field placeholder | It is a concrete example value (`name@company.com`, `Acme Corp`), not filler that restates the label |
| Short generic button label (#86) | `OK` on an alert that only informs; `Save`, `Cancel`, `Close`; `Continue` or `Next` on a step that commits nothing, when a later review step carries the real action label |
| Two verbs for similar actions (#87) | They mean different consequences on purpose (*Delete* destroys, *Remove* detaches, *Archive* hides and can be undone) and each is used the same way everywhere |
| `aria-label` on a control (#89) | The control is icon-only; or the name starts with the visible words and adds context after them ("Delete, Q3 report" on a `Delete` button in a table row) |
| Control revealed on hover (#90) | Desktop-only reveal of a secondary action that also shows on keyboard focus and stays visible on touch screens; or a tooltip that repeats a visible label |
| Single-word italic or color in a headline | Editorial/fashion brief explicitly asks for that register |
| Background grid / blueprint / stripes | Brand or product category (CAD, engineering, map) specifies technical grid texture; stripes that mark a real disabled, hazard, or in-progress state and carry a text label |
| "Trusted by" logo row | Logos are real customers with permission, full opacity, not a faded marquee costume |
| Lucide / outline icons | Product already standardized on that set *and* icons carry specific meaning (not decorative 3-up chips) |
| Status / live dots | Dot marks a real state (active, live, recording, warning) without glow or endless pulse costume |
| Spec-led heading or technical labels (#74) | The page is a real spec sheet, datasheet, comparison, or docs, or buyers shop by the number (a camera's megapixels, a laptop's RAM); keep the numbers in a table or list they can compare, and keep status labels where the state is real |
| Font from the default roster | Brand already ships that face, or DESIGN.md names a reason no other face meets |
| Hairline border + shadow together | One floating panel (popover, menu, modal) that needs both an edge and elevation, not every card in a row |
| Borders or dividers on many surfaces (#76) | Tables, forms, settings lists, and dense data tools where rows need a line; a hairline-minimal style DESIGN.md names (docs, data tools), with one border grey and even spacing around each rule |
| Bolder selected tab or nav item (#85) | Weight is the only selected cue the design uses and the item's width is already reserved (fixed-width item, or a width that already fits the bold label), so nothing beside it moves |
| Row of buttons (#80) | A toolbar of independent actions (Bold, Italic, Link), pagination, or a set where several can be on at once (use checkboxes or toggle pills for that); the project's own segmented control that renders as joined buttons but behaves as one radio group |
| More than six type sizes (#55) | A dense dashboard or data table that needs one more small step; a docs or editorial page with a real heading ladder; a whole scrolled page (rendered design-led sites carry a median of 10 distinct sizes per page, p90 15, across 202 sites), so count one screen or one component group. Count sizes doing different jobs, not the same job at two sizes; across a whole page, one or two sizes is the tell |
| Initials avatar | Product UI fallback for a real signed-in user or teammate who has not uploaded a photo; not a stand-in face on a marketing testimonial |
| Centered sections (#77) | A single-purpose screen with one block (sign-in, 404, waitlist, order confirmation); a centered hero or closing call to action on an otherwise left-aligned page; a poster or manifesto page where DESIGN.md names centering as the layout |
| Background switches (#78) | One dark band that stages a demo, a product shot, or the footer; a brand whose DESIGN.md sets alternating chapters for a long-form story |
| One word alone on a heading's last line | The break is set on purpose for weight (poster line, pull quote) with a hard break or a wrap rule on that element |
| Keyframe animation (#81) | Motion nobody reverses: a spinner, a marquee, a loading shimmer, a one-time entrance |
| `100vh` (#82) | A fallback line before an `svh` / `dvh` rule, or a surface that never runs in a mobile browser (kiosk, desktop app window) |
| Zoom lock (#92) | `touch-action` on the one element that owns its gestures (a map, a canvas, a signature pad, a drag handle), or a full-screen game or kiosk that handles every gesture itself |
| Hero eyebrow / kicker | Real section taxonomy or breadcrumb that adds info the H1 does not restate — not a pill costume with a fake status-dot |

**Rule:** If DESIGN.md, brand guidelines, or shipped production CSS already commits to the look, it is authored — not a default. Cite the source in What changed / Detect notes.

## Intentional aesthetics

| Look | Not slop when |
|------|----------------|
| Brutalist / raw | Deliberate harsh type, visible structure, no soft-card kit |
| Maximal marketing | Authored variance across sections (rhythm chosen, not pasted) |
| Editorial serif + cream | Brief or brand asks for warm print feel — not the unearned Claude-beige default |
| Broadsheet / hairline editorial | Brief or brand asks for print/newspaper/editorial register — authored, not the unearned cluster default |
| Hero led by a real primary metric | Metric is verified and *is* the product story — not filler stats |
| Monospace UI | Real data/code product where mono is the interface, not costume |
| Bento / mosaic | Content genuinely has mixed sizes to display |
| Middle plan highlighted | Real offer has a clear recommended tier *and* the badge is not the stock "Most Popular" costume |
| Two hero actions | Both actions are real and primary for the audience (rare); still prefer visual hierarchy |
| Multi-column footer | Site actually has that many top-level link groups |
| Scroll affordance | Long editorial/scrollytelling brief that *needs* an authored scroll prompt (rare) |
| AI illustration (abstract) | Openly abstract/illustrative work, not presented as a real person or customer |
| SVG drawing | SVG doing geometry (icons, logos, diagrams, charts, animated linework), or illustration in a style DESIGN.md names and someone drew on purpose. #63 targets pictures assembled from primitives and labelled-shape metaphors |
| Real customer logos | Named, permitted, readable — proof, not grayscale wallpaper |
| Letter-in-a-tile mark | The product's real, shipped mark is a monogram (a brand asset from the project, not one drawn for this page) |
| Two icon styles | A filled variant marks the selected or active item against outlines, or the product's own icon (even a sparkle) sits beside a set chosen to match it |
| Long display headline | Poster or editorial brief where the designed sentence *is* the image, not a wrapped marketing pitch |
| Chart with tooltip or legend | The tooltip or legend sits on top of visible labels or values; a sparkline with its number printed beside it |
| Item off the shared line (#72) | A one-column indent that shows nesting (the child's icon where the parent's label starts); section headers kept on one line across panels even when the rows below differ; an optical offset that makes a glyph look centered (play triangle, round icon in a square box) |
| Status badge | Value genuinely varies across items or time (online/offline in a member list, sync state) and has a real source |
| Small text (#75) | Dense data tables, IDE or pro-tool chrome, timestamps, and legal footers where the system documents a compact size (13–14px tables are common) and nobody has to read a paragraph at it |
| "Built with" / stack mention | Developer docs, open-source README site, or a colophon the owner asked for, where the tooling is the content |
| On-device / privacy claim ("processed in your browser", "nothing is uploaded") | The data is sensitive, the claim is true, and it changes whether someone uses the tool. Say it once where they decide (beside the upload or connect step), not in the header, every section, and the footer |

## Marketing variance

Landing pages *should* vary. Hero → features is fine when those sections earn their place with real product content. The tell is **defaulting** to the full template (including fake logos, three equal cards, purple CTA) when content does not require it.

Identical card grids are OK for truly parallel items (e.g. three equal pricing dimensions). Flag when hierarchy is flattened that should not be.

## Detect vs Edit

- **Detect:** list pattern + cite + suggested fix even for borderline cases; mark `override-likely` if brand may explain it.
- **Cite where it is declared:** a font counts only in a `font-family` rule, a font-service link, a framework font class or `--font-*` variable, or a font file name. A substring is not evidence: in one 2,079-page landing-page run, 1,269 of 1,657 "Inter" hits were words like `pointer` and `interactive`. If a check fires on most pages, hand-check a sample before reporting it.
- **Weigh a tell by its human rate, not its fame.** In one three-corpus test (17 deterministic detectors run on 300 model pages, 132 ordinary human sites, and 123 award-winning sites), tracked all-caps labels, a pill above the H1, coloured glows, a serif-italic word in a sans hero, and icon card grids separated model pages from human ones. A purple accent on its own did not reach significance. Glassmorphism showed up on 5% of model pages, 5% of ordinary sites, and 15% of award winners, so it reads as craft as often as default. Numbered 1-2-3 steps and stock shadcn markers were more common on human sites. Name a lone purple accent, one glass surface, or numbered steps only when stronger tells cluster with them, and don't clear a page because a starter-theme marker is missing. A second sample agrees on the famous ones (104 sites, Nov 2026: 44 Lovable, v0, and agent-written pages against 60 hand-designed product, studio, and Tailwind template sites): gradients (62% of hand-designed vs 23% of AI-built), any em dash (55% vs 11%), marketing buzzwords (50% vs 9%), and gradient text (27% vs 7%) were all more common on the hand-designed side. What separated the groups there was a build left as it shipped: a page served empty until JavaScript ran (70% vs 2%), the default Lucide set (66% vs 8%), and shadcn at its defaults (45% vs 5%). The two samples disagree on shadcn, so treat a starter-theme marker as a default to edit, not as evidence either way. A third sample (slop-patterns research note 03, Dec 2026: 126 curated sites against 163 Lovable, Replit, Base44, and Bolt pages, one script) agrees: a centred hero (34% curated vs 41% AI-built) and stock buzzwords (20% vs 19%) barely separated them, while values nobody changed did: Tailwind's default easing on 87% of AI-built pages, 150ms hovers (curated 300ms), corners clustered at 8 to 16px where curated sites commit to 2px or less or 25px or more, eight shadowed elements per page against one, only default fonts on 43% of AI-built pages against 10% of curated ones, and no imagery at all on 43% of AI-built pages.
- **Builders see the tells; most visitors don't.** In a 64-rater test (Slophouse, WISS 2026: 64 pages from two Claude and two GPT models, flagged tells removed element by element with nothing else moved), AI-look ratings fell for raters who use coding agents (4.72 to 4.42 on a 1 to 7 scale) and did not move for the others (4.37 to 4.38), and even the fixed pages stayed above the midpoint. Low-rated app reviews point the same way: people complain about moved or missing controls, almost never about purple gradients (`recipes/redesign.md`). Fix tells for credibility with people who build with agents, but don't trade a working layout or a readable state for one, and don't promise that clearing them makes a page read as hand-made.
- **A checklist count is not the verdict.** In one blind benchmark (4,311 votes by 35 designers on 33 briefs), the human designs ranked sixth of 16 on a 34-item design rubric, losing points for a button label too dark to read and a wordmark clipped by the section above, and designers still picked them in 74% of matchups. Fix the slips the list finds; don't call a page better or finished on its count alone.
- **Edit:** apply override; do not "de-purple" a brand purple product.
- **Draft:** without DESIGN.md, avoid the whole default cluster — do not replace purple SaaS with cream terracotta, acid-dark, or broadsheet kits as the new mean.
