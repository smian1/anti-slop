# UI checklist

Pass/fail for Publish or post-Edit self-check. One list only — no numeric AI-score.

A model's own "is this slop?" verdict on its page is not a pass. In one 10-edit test every model judged its page fixed after the first edit (DesignArena), and the same pull request got 5 blocked and 10 passed verdicts across reruns, partly because a model judgement varied even at temperature 0 (Razorpay Design Quality Agent). Items code can measure (contrast, tap size, overflow, off-token values) can fail a page; judgement items (hierarchy, generic look) are findings for a person to accept or reject.

## Color & type

- [ ] Palette from DESIGN.md / tokens / named brand — not default purple–pink, unearned solid indigo/blue-500 primary, unearned cream–terracotta/sage (also on briefs that only say warm, craft, food, or a vintage decade), unearned near-black+acid-green/vermilion, unearned dark-only zinc–violet shell, or unearned broadsheet (hairlines + zero radius + dense columns)
- [ ] Accent used at key moments only; neutrals carry area
- [ ] Category/severity/difference encoded by order, grouping, type, or greys before hue — no rainbow chips, per-feature accent carnival, or hash-to-hue tags; charts use a controlled ramp if needed
- [ ] Body text is near-black (or light-on-dark) — not gray-400/500 as primary copy
- [ ] Theme follows the system by default; any toggle can return to System; no white flash on load in dark mode; native scrollbars and form controls follow the theme (`color-scheme`)
- [ ] Dark is its own set of tokens, not the light theme inverted: raised surfaces a step lighter than the page, a paler lower-chroma accent, contrast checked for every pair in dark (#84)
- [ ] Greys come from one neutral ramp with named roles: picked in the inspector, text uses about three (text, quiet text, disabled or placeholder) plus one border grey, not a new grey or tint per element
- [ ] Result still looks intentional and finished—not a grayscale wireframe or drained of all accent; beauty comes from tokens/brand, not from removing craft
- [ ] Fonts from DESIGN.md / project — not unearned Inter/Roboto/Open Sans/Space Grotesk/Geist/Instrument Serif/Plus Jakarta Sans/Manrope monoculture or an italic display serif hero (Fraunces/Playfair/Newsreader) by reflex
- [ ] Type scale has real steps (≥1.25× between roles), and no whole sentence is set at display size
- [ ] Distinct font sizes and weights counted from computed styles on one screen (one viewport or component group, not the whole scrolled page): about four to six sizes and two or three weights; half-pixel neighbours (13 / 13.5) and one-off arbitrary sizes snapped to a step
- [ ] Copy meant to be read (paragraphs, lists, card descriptions) is at the body size, at least 16px on phones; no text under 13px on a marketing first screen
- [ ] No heading wraps to one lone last word: `text-wrap: balance` on headings, `pretty` on body, hand breaks only between phrases
- [ ] Letter-spacing (tracked labels, tightened display) is reset to 0 on Arabic and other connected scripts and left alone on CJK; tracking breaks the joins between Arabic letters
- [ ] No gradient-clipped headlines; no single-word italic/color-dip costume unless brand specifies

## Layout & components

- [ ] Section order follows content; no empty template sections; hero is not the stock metric template unless metrics are the product
- [ ] Hero has one dominant CTA labelled with what the click does (not "Get started" alone, not equal "Get Started" + "Learn More" twins)
- [ ] Feature treatments reflect hierarchy (not three identical icon-tile cards by default)
- [ ] No unearned bento-grid mosaic (mixed-size tiles only when size encodes real hierarchy)
- [ ] Centered blocks counted from computed styles: the hero or a closing block may center; section headings, body copy, lists, and forms align to a left edge (half or more of the sections centered is #77)
- [ ] Section backgrounds counted top to bottom: no dark/light/dark/light run; each background change marks a change in content (#78)
- [ ] No meaningless side-tab stripes or 01/02/03 theater on non-sequences
- [ ] Radius + spacing scale (not one oversized radius on every surface; one or two distinct radii across the page is the tell); concentric radii respected; spacing tight within groups and wider between them (not one gap everywhere)
- [ ] Spacing tallied by relationship across screens: each relationship (icon to label, siblings, groups, sections) and each container type gets one step; the same relationship on two different steps is #88
- [ ] No tinted-near-black-as-default-ink; no identical-card soft-grey shadow soup or ghost cards (hairline + wide diffuse shadow on every card); mono not used as page-wide meta costume
- [ ] Borders and dividers only where space alone cannot separate (fields, table rows, dense lists); not a 1px stroke on most surfaces or a line between every group
- [ ] No untouched shadcn/Tailwind starter theme (stock Card + slate/zinc `baseColor` + default `--primary`/`--radius` shipped as brand)
- [ ] Controls use the project's existing components and variants; anything the system lacks was added to the system first, not built inline on the page
- [ ] Every token, component, prop, and variant name exists in the system (no `danger` where the system says `error`); an unknown-name lint reports zero (#79)
- [ ] A one-of-several choice (view, range, sort, size, filter) is a segmented control, radios, tabs, or a select, not a row of buttons whose style flips on the chosen one; buttons stay for actions (#80)
- [ ] App screens built around the user decision, not sidebar+stats+chart+table by default
- [ ] Pricing follows the real offer (not three tiers + "Most Popular" capsule by default)
- [ ] Footer built from real IA (not four equal columns + newsletter + social by reflex)
- [ ] No "Scroll to explore" / bouncing chevron / mouse-wheel scroll costume

## Charts & metrics

- [ ] Every chart titles its finding, labels axes with units and window, and shows its numbers somewhere besides a hover tooltip; no 3D, glow, shadow, or gradient fill on data marks
- [ ] Every metric tile names its window and comparison; small-base percentages show the absolute; updating or columned numbers use tabular lining figures

## Material & motion

- [ ] Glass / glow / soft shadow within dose caps (accents, not soup); no reflexive sticky frosted starter nav
- [ ] Motion: ≤ one authored moment or purposeful feedback; no infinite pulse; `prefers-reduced-motion` honored, including smooth scroll, scroll-driven animations, and view transitions, without a blanket `*` reset that also removes state transitions
- [ ] No `transition-all` / `transition: all`; transitions list their properties, and a hover changes one thing
- [ ] Hover, focus, and selected states move nothing around the control: no font-weight, border-width, padding, or margin change that shifts neighbours (hover and tab along a nav row to check)
- [ ] Essential content is visible without JavaScript: read the HTML as served, not only the rendered page (in one 104-site sample, 70% of AI-built pages were an empty shell until scripts ran, against 2% of hand-designed ones); nothing important starts at `opacity: 0` waiting for a scroll reveal

## Honesty & states

- [ ] No emoji/sparkle iconography or decorative "AI Powered" capsules; real SVG/set or none
- [ ] Icons from one family at one size and stroke per context; no hand-drawn glyph beside set icons
- [ ] No invented logo mark (letter in a colored tile, glossy orb); real mark or plain text wordmark
- [ ] No unearned hero pill chip / eyebrow badge parked above the H1 (especially when it restates the headline); real taxonomy kicker OK without costume status-dot
- [ ] No decorative status dots (glowing/pulsing dots beside headings/labels that mark nothing live); real status only
- [ ] No always-true status badges ("Active", "Verified", "Live" that can never show another value for this viewer); every badge can flip and has a source
- [ ] Section headings say what the reader gets, not a raw spec; no `Location · Batch · Status` or `FIG. 01` meta lines, label stacks, or fake telemetry (`LIVE`, `SYS OK`) dressing a marketing section as a technical readout; real specs sit in a table or list
- [ ] No prompt leakage in copy (stack/editor names, "built with", the brief restated as a slogan, a requested behaviour narrated as a note, server or database wording used as labels) unless that is the page's real content; a true privacy claim appears once, where the user decides
- [ ] No subtitle that only restates the page/panel title; keep a subtitle only when it adds a fact (count, date range, owner, status)
- [ ] Each fact is said once: no helper line under a card or field that restates its label, no status phrase beside a badge that says the same, no button that repeats the card's subject ("Reserve", not "Reserve this equipment"), no caption that narrates the visible control or explains how to read a chart ("Click the button below…", "This chart shows…", "Hover for details")
- [ ] No generic Undraw/blob / Corporate Memphis illustrations standing in for product proof
- [ ] No model-drawn illustration: no SVG scene built from primitive shapes, no sketch/doodle SVG or `feTurbulence` grain, no shapes with the idea written on them; real asset, marked slot, or nothing
- [ ] No headline, offer, or steps baked into a generated image; the words are live text the visitor can select and that reflows on a phone
- [ ] No faint dotted/line/blueprint background grid or diagonal repeating-gradient stripes as unearned texture
- [ ] No "Trusted by" grayscale logo strip or logo marquee without real, permitted logos
- [ ] No AI-generated people presented as real customers, teammates, or testimonials
- [ ] No unearned Lucide/Heroicons monoline icon-card grid as the whole feature vocabulary
- [ ] Metrics, names (including the brand and product name), logos, feeds are real or clearly labelled placeholders; every price, hour, address, policy, and guarantee traces to the brief or is a marked slot
- [ ] No scaffold leftovers: no letter-on-gradient avatars, placeholder images or grey logo boxes, `href="#"`, default `<title>` / favicon / missing share image, or "Lorem ipsum", "Your Company", template name, or example.com in copy
- [ ] No div fake product chrome or tilted fake-browser mockups standing in for screenshots
- [ ] Short UI strings free of em-dash / middle-dot theater; long landing prose checked with sibling `anti-slop` if needed
- [ ] No trailing period on buttons, tabs, menu items, or short labels (keep periods in help/error sentences)
- [ ] Placeholders are short or an example value — not "Search anything...", "Type here...", or a restatement of the label
- [ ] Buttons that delete, pay, send, or change access say what they do (`Delete 3 files`, not `OK` / `Submit` / `Yes` / `Confirm`); a confirmation button repeats the action in its question
- [ ] Shortened confirmations and status messages still state the known facts that change the decision: how long an Undo lasts, access limits that remain ("Only admins control billing"), and whether the change can be reversed. A status message names the state actually reached (pending, sent, delivered); add no consequence the product does not have
- [ ] Each object and action has one name across screens (no `Delete` / `Remove` / `Trash` for the same operation); synonyms searched in the UI strings before release
- [ ] A required format or rule (`MM / YY`, password rules) sits in a persistent hint above the field, linked with `aria-describedby`, not only in the placeholder; errors show after the person edits or submits, not when they tab past an untouched field
- [ ] Each field sets the `type`, `inputmode`, and `autocomplete` its value needs (email, tel, one-time code, postal code, amount) so a phone opens the right keyboard and autofill can fill it
- [ ] Hover, focus-visible, disabled, loading, empty, error exist where interaction exists
- [ ] Changing state moves nothing around it: a loading button keeps its label and width, a new row or message has reserved space or pushes content on purpose, an open popover keeps its size and anchor
- [ ] Empty/error copy names cause + next action
- [ ] An empty state means the load succeeded and found nothing. Block the list's request and confirm the screen shows an error with a retry, or the permission problem, not "No orders yet"
- [ ] When two choices load data quickly in succession (change a filter, size, or tab twice), a late response to the first does not replace the result of the second
- [ ] On the web, shareable tabs, filters, and sort order live in the URL: reloading keeps them, and going back from a detail screen restores the list's filters, sort, and scroll position
- [ ] Bulk selection says how many items it covers and whether that is this page or every result ("20 on this page selected"); selecting every matching result ("Select all 126 results") is a separate, explicit choice
- [ ] Product screens: the slow load and the permission-denied state (can't view vs can't edit, with the reason) were opened, not only the demo path

## Distinctness

- [ ] Plan was checked against what a similar brief would get by default, and matching parts were revised (noted in What changed)
- [ ] With a sibling product's name and logo swapped in, the page no longer fits unchanged
- [ ] A distinctive page is also clear: a stranger can tell from the first screen what the product or screen is and what to do next; any bold visual choice helps explain the product rather than hiding it
- [ ] After a change to DESIGN.md, lint rules, or the skill, several briefs (or one open prompt rerun many times) were compared side by side, and no layout, font, or palette repeats across them, including a face that replaced a banned one. A near-zero tell scan does not prove this: a plain template (centered hero, one sans, one blue button, three placeholder cards) scores near zero and is still one template
- [ ] Draft or redesign returned with the taste and design calls the brief left open, each with the choice made and the alternatives considered; none was settled silently

## Render pass

- [ ] Page rendered and screenshotted at desktop and mobile widths, then reviewed from the screenshots (not only from source)
- [ ] Full-height sections opened on a phone with the browser toolbar showing: the main action is visible on load and nothing jumps on the first scroll
- [ ] With more than one screen, distinct button and field looks counted across routes from computed styles (or component data attributes), not eyeballed; more looks than the system's variants times sizes is drift, so fold the extras back into components
- [ ] In each sidebar, menu, toolbar, and table, leading icons share one column, labels one text line, trailing items one edge, and bar items one center line, checked on the render (guide lines or measured edges) at desktop and narrow widths with menus open; misses fixed in the container, not with one-off margins
- [ ] Every button and link with visible text has an accessible name that contains those words (axe `label-content-name-mismatch`, or say "click" plus each label with voice control on); `aria-label` only on icon-only controls (#89)
- [ ] At phone width, touch only, every row, card, and message action can be found and used without hovering, and each control revealed on hover also appears on keyboard focus (#90)
- [ ] Every clickable target is at least 24×24 CSS px, or a smaller one has room for a 24px circle around its center that meets no other target (WCAG 2.5.8); links within a sentence are exempt. Aim for 44×44 on touch: enlarge the hit area, not necessarily the visible control
- [ ] Pinch zoom works on a phone: no `user-scalable=no` or `maximum-scale` cap in the viewport meta, no page-wide `touch-action: none`; form fields are 16px or larger instead (#92)
- [ ] At the narrowest phone width (320 CSS px, WCAG 1.4.10), the page has no sideways scroll: find the element wider than the screen (a table, a code block, an image, or a long email, URL, or filename in a flex row that squeezes its button flat) and contain it (`max-width: 100%`, a scroll container for the table, `min-width: 0` plus `overflow-wrap: anywhere` on the text slot, `flex-shrink: 0` on its icon or button); test with real long strings, not short mock labels
- [ ] Every modal, drawer, and sheet was operated by keyboard: it opens from its trigger, focus moves inside and stays there on Tab and Shift-Tab, and Escape closes it, returning focus to the control that opened it (or to the next sensible place if that control is gone). A clean console proves nothing
- [ ] Web UI that should stay fixed to the viewport (bottom action bars, floating buttons, modals, fixed menus) stays against the viewport during and after scrolling: no ancestor animation or style leaves a `transform`, `filter`, `backdrop-filter`, `will-change`, or `contain` that makes it the containing block. End entrance animations without keeping the transform, or render the fixed element outside that wrapper (for example, in a portal on `body`)
- [ ] Each animated menu, dialog, drawer, and tab was reversed halfway and toggled several times quickly: it turns around from where it is, ends in the state of the last click, and a closing overlay lets clicks through
- [ ] Core flows clicked through end to end; no dead buttons, broken links, or success message without a real request behind it (watch the network tab when you submit)
- [ ] Data screens and dashboards verified against source values: one raw row's unit scale checked (e.g. cents vs dollars), headline totals sum the full dataset rather than only rendered/top-N rows, missing/null fields stay blank instead of showing a fabricated default, and every filter, date range, and unit/currency toggle actually recomputes KPIs, charts, and exports (#91)
- [ ] Link pasted into a chat app shows a real title and share image
- [ ] Before/after screenshots attached to What changed for Edit and Redesign

## Override log

If any item fails but brand/DESIGN.md overrides, note the source here (or in What changed). Failure without override → fix before Publish.
