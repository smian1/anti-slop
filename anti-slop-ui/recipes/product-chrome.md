# Recipe: Product chrome

Signed-in UI: shells, dashboards, settings, tables. Built around the job, not the template.

## Defaults

- **Edit** default: minimum visual change; preserve routes and real data.
- Name the screen's job and the one decision the user makes — then hierarchy.
- Tokens/DESIGN.md for color, type, radius. Status colors only on status. No rainbow category chips or hash-to-hue tags — rank with order/type/greys first.
- Dense is fine when information density is the product.

## Cuts that matter most here

Default sidebar + 4 equal stat cards + chart + table before the job is clear; fake metrics and deltas; tiles with no window or comparison; ghost-card hairline + wide shadow on every tile; Jane Doe activity feeds; nested card stacks; glow on every tile; side-tab stripes without state; emoji in nav; always-true "Active"/"Verified" badges; build-prompt text in the UI; subtitles that restate the page title (#59); Inter-everywhere; infinite skeleton pulse as personality.

## Keep / prefer

- Real numbers or labelled placeholders (`—`, `No data yet`, field hints)
- Empty/loading/error that name cause + next action; open the slow load too, and a permission-denied state that says whether the person can't view or can't edit, and why
- Focus-visible and keyboard paths
- Tables with deciding columns first; menus only for real actions
- Flat surfaces; elevation when stacking matters

## Don't

- Fabricate activity, avatars, or "+12% WoW" without a series, or ship the starter's fixed card captions ("Trending up this month", "Strong user retention", "Acquisition needs attention") that no data computes; compute them from the series or delete them
- Ship a clean-looking dashboard without checking the math (#91): verify one raw row's unit scale, confirm headline totals sum the full source (not just rendered/top-N rows), keep nulls blank instead of filling defaults, and toggle every filter and currency/unit switch to confirm numbers and exports actually recompute
- Chart without a question in the title, or with values only in a hover tooltip
- 3D, glow, or gradient fill on data marks; serif or proportional numerals in stat columns
- Put a promo, upsell, rating prompt, or AI panel between the person and the task they opened; offer it after the task or beside it (ads and popups mid-task were 9 to 12% of low-rated app reviews in the same sample)
- Glassmorphic nav + cards + modals all at once
- Decorative monospace labels on every meta string


## Detect shape

Pattern · file/component · fix. Prefer Evidence-bound honesty over prettier fiction.
