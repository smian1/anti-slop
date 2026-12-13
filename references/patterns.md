# Pattern cards

Load for Edit/Detect depth; SKILL.md already covers the non-negotiables.

## Content

| # | Pattern | Fix |
|---|---------|-----|
| 1 | **Puffery / significance inflation** — pivotal moment, testament to, indelible mark, evolving landscape, solidifies its position | State the fact; let the reader judge |
| 2 | **Name-dropping / over-attribution** — outlet lists without what was said | One source + what it reported |
| 3 | **Superficial -ing analysis / participial tails** — highlighting, underscoring, showcasing, reflecting, fostering; any sentence that ends on *, ensuring…*, *, leaving…*, *, making it…* (instruction-tuned models write present participial clauses at 2–5× the human rate). Same tail with *which* standing for the whole clause: *, which means…*, *, which is why…*, *, which meant…* (in one register study, 100 prompts answered twice per model, Claude Fable 5.1/5.2, Opus 5/5.5, and Sonnet 5.5 wrote these at 0.35–0.58 per 1,000 words, Gemini and GPT releases at 0.00–0.22, against a human reference of 0.1) | Delete, or turn the tail into a finite clause or its own sentence with a real subject (*so the cache stays warm*; *More experts mean more reads from disk.*). One participle that names a real simultaneous action is fine; so is a *which* that modifies a noun (*the 4-bit pack, which is 1.9 GB*) |
| 4 | **Promotional language** — nestled, breathtaking, renowned, must-visit, groundbreaking | Neutral concrete description |
| 5 | **Weasel attribution** — experts agree, studies show, industry reports suggest; also the passive form with the noun removed: *it is believed*, *it has been suggested*, *it is widely regarded* | Name the source if the text has one. If it does not, keep the claim at its strength and mark the gap (`[source needed]`, or ask), or cut the claim. Do not rewrite *experts say* into *it has been suggested*: the source is still missing and now the gap is harder to see |
| 6 | **Formulaic challenges** — Despite challenges… continues to thrive | Specific friction or cut |
| 7 | **Binary contrasts** — Not X. It's Y. / not just X but Y; also the reversed foil *Y rather than X* (*acts as an interface rather than a replacement*), where X is a reading nobody proposed | State Y. Keep *rather than* only when X is a real option the reader might pick |
| 8 | **Negative listing / negation chains** — Not a X. Not a Y. A Z.; the countdown *No config, no setup, no waiting.* / *No X, no Y, just Z.*; the trailing tag *…, no guessing.* / *…, no setup needed.* | State Z: say what the thing does. Keep a negation that is a real constraint (*runs without network access*) |
| 9 | **Faux-insight / throat-clearing** — Here's the thing, What nobody tells you, Let me be clear; the reveal opener *Here's why*, *The harsh truth is*, *Let that sink in* (in founder LinkedIn posts, *here's why* onsets went from 1.3% to 9.6% between Jan 2023 and Sep 2026 while mocked AI verbs fell from 4.2% to 0.5%) | Cut setup; make the claim. Keep *here's why* only as a plain lead-in in how-to steps where the reason follows at once |
| 10 | **Importance-flagging / metadiscourse** — This matters. The key point is. As you can see. | Show consequence or delete |
| 11 | **Demonstrative kickers** — That instinct backfires. That is the whole point. | Cut or fold into prior sentence |
| 12 | **Clever metaphor flourishes / mannered prose** — a figure standing where a literal phrase exists: *a dial worth turning* (a parameter worth varying), *this point earns its keep* (this point still matters), *does real work*, *carries weight*, *the move*, *the seam / the hinge where…*, "bug wearing the costume of…". Anthropic's Claude Fable 5.1 prompting guide names this *mannered prose* and gives a one-line fix: ask to remove all mannered prose | Plain statement: name the parameter, the effect, or the mechanism. Keep metaphors the field uses as plain terms (*memory leak*, *bottleneck*, *technical debt*) and an image the writer clearly chose |
| 13 | **Colon reveals as drama** — The best part: it learns. | Plain sentence; colons for lists/labels/quotes |
| 14 | **Fake-strong verbs / copula dodge** — serves as, stands as, boasts, features | Prefer is/has + real verb |
| 15 | **Synonym / elegant-variation cycling** | Repeat the clear word |
| 16 | **Rule-of-three padding** | Use the true count (1, 2, 4…) |
| 17 | **False ranges** — from X to Y with no scale | List topics directly |
| 18 | **False agency** — the decision emerges; the data tells us; the complaint becomes a fix; things given body or desire verbs: *this edge case bites*, *the paragraph eats its reader's patience*, *the API wants a token* | Name the human actor, or use the plain verb (*causes an error*, *needs a token*). Measured: all nine frontier models in a 2026 psycholinguistics corpus used more inanimate subjects with animate verbs than human writing |
| 19 | **Narrator-from-a-distance** — Nobody designed this. People tend to… | You / named actor in the room |
| 20 | **Rhetorical setups** — What if I told you, Plot twist, Question? Answer. | Drop; state the point |
| 21 | **Dramatic fragment stacks / staccato drama** — X. And Y. And Z. That's it. | Complete sentences; one earned fragment OK |
| 22 | **Fake-profound / summary-recap endings** — In conclusion, Ultimately, deep mic-drop | End on last concrete point or next action |
| 23 | **Generic positive / outlook endings** — The future looks bright. | Specific plan or cut |
| 24 | **Section-closing local recap / Whether-summaries** | Delete redundant closer |
| 25 | **Treadmill / low density** — long restatement of one idea | Advance the claim or cut |
| 26 | **Say feeling not mechanism** — "SQL you can read", "close at hand" | Number, instruction, or mechanism |
| 27 | **Invented concept labels / grandiose stakes** — the supervision paradox; will define the next decade | Plain claim + scope |
| 28 | **Vague connection / association mush** — *associated with*, *in connection with*, *connected to*, *linked to*, *tied to* when it hides a concrete relationship | Name the relationship the source gives (CEO of, founded, calls the API). If the source is vague, keep vagueness — do not invent a role |
| 42 | **Placeholder nouns / significance designation**: a label or ranking stands where the noun should be: *The one that bites.* *The uncomfortable one first.* *The sixth is not.* *It is the part that matters.* *That is the actual question.* | Name the thing, with its number. Delete the ranking and state the fact. The same designation twice in one piece (*the part that matters* / *the part that transfers*) is the easiest catch |
| 43 | **Verbless status lines / noun stacks** (provisional): *Stakes named.* *Framing tension confirmed.* *permission-granting resolution mechanism* | Full sentence with an actor and verb; unstack to one noun plus a clause |
| 50 | **Hidden actor and action**: the doer is not the subject and the action is buried in a noun: *Approval of the migration came from the manager.* *A request for grapes was made upon the duck's arrival.* | Make the doer the subject and the action the verb (*The manager approved the migration*). Quick check: a verb within the first seven words, ignoring an intro phrase. Passive stays fine when the actor is unknown or the object links to the last sentence |
| 51 | **Odd word pairings / unintroduced terms**: familiar words joined in ways people do not use (*beverage retailer* for a lemonade stand, *user-session entry boundary*, *grape availability request*), or a name or coined term used before it is introduced (*Legacy proves the governed answer layer*) | Use the ordinary name for the thing; introduce a name or term before relying on it |
| 54 | **Stock-name people**: an example, quote, case study, persona, or story character named from the model's small default pool: *Elena Vasquez*, *Marcus Chen*, *Amara Okafor* (Claude); *Aris Thorne*, *Lena Petrova* (Gemini); *Elara Voss* (GPT). Models reuse the same names and pairs across unrelated documents (a June 2026 study found these nonexistent people as authors on 1,655 Zenodo records); in 1,000 story openings from five models, *Elara* appeared in 153, and Claude Sonnet 4.5 named 41% of its men *Marcus* | An invented person reads as a real one. Outside fiction, use the real, sourced person or a role (*a support lead*), or a bracketed slot `[customer name]`. In fiction, choose names on purpose and check them against the pool. A real person with one of these names, named by the source, is fine |

The verbless-status half of 43 is provisional (single source: a linguist's measurement of "Claudish" grammar, Sep 2026). Card 42 is now core: an independent rewrite skill's register lists the same moves as *significance designation* and *deferred noun*. The noun-stack half of 43 is core: a 2026 study (Clark, Martin, Mahowald) found most frontier models use more stacks of three or more nouns (*reader-patience budget*) than human writers in conversation, and stacks slow reading. Unstack when a reader has to work out which noun modifies which; two-noun compounds (*coffee shop*, *login page*) are ordinary.

Cards 50 and 51 are measured. A Nov 2026 hand-labeled clarity benchmark (Zonder Labs, built on Williams' *Style*) flagged hidden actors and actions at 9% in AI articles vs 1% in human ones, and 27% in Claude Code replies vs 1% in Stack Overflow answers. Vague wording (odd pairings, unclear referents, noun stacks) hit 25% vs 4% in articles and 60% vs 7% in coding replies. It is the most common fault in agent replies, so check status updates, PR descriptions, and code summaries for it first.

## Style / formatting

| # | Pattern | Fix |
|---|---------|-----|
| 29 | **Em dash overuse** | None in short copy; sample may restore in essays; parentheses allowed |
| 30 | **Bold / emoji / title-case decoration** | Sentence case; prose over decorative bullets |
| 31 | **Inline-header lists** — **Performance:** Performance improved… | Prose, or bold lead that adds new detail |
| 32 | **Robotic rhythm / uniform paragraphs** | Vary length and shape |
| 33 | **Parataxis stacks** (long prose) — Short. Short. Short. *Or the opposite:* long sentences strung together with *and*, few commas or semicolons, almost no parentheses, and no short sentence to break a paragraph | Connect with clauses/semicolons; split an *and*-chain where the claim changes; put asides in commas or parentheses; a short sentence only when it says something new. Measured: a 2026 newspaper corpus study (55,940 sentences, four frontier models rewriting its own articles, checked against other papers and novels) found *and* the models' most overused word and their punctuation thinner than human writing |
| 34 | **Correlative bloat** — not only… but also, when it pads or repeats | Split or simplify; one plain correlative is fine (`false-positives.md`) |
| 35 | **Hedged confidence / qualifier stacks** — *could potentially*, *may eventually* | Take the position or cut; modal + negation is not a stack |
| 36 | **Filler phrases** — in order to, due to the fact that | To / because / delete |
| 37 | **Chatbot residue** | Delete; answer directly |
| 38 | **Cutoff disclaimers** — While specific details are limited…; mid-2026+ source-use framings: *should be read as illustrative rather than definitive*, *the available information does not establish…*, *not to be confused with…* (weakest of the three) | Find sources or remove; say what the source shows and stop. Rare before mid-2026, so weigh it less on older text |
| 39 | **Sycophantic tone** | Respond directly |
| 40 | **Answering objections nobody raised / argument residue** | Cut rebuttals to ghosts |
| 41 | **Placeholder / Mad Libs** — `[Your Name]`, `XXXX` | Fill or remove before ship |
| 44 | **Heading / title restated as filler** — "## Installation" then "This section covers how to install…"; or a title-as-thing lead: "Q3 plan is a comprehensive document outlining…" / "List of X is a curated compilation…" | Delete the restatement or title-definition; start with the first real instruction or fact. Sibling of UI tell #59 |

| 45 | **Paired-noun "X and Y" headings** — "Awards and recognition", "Challenges and opportunities", "Benefits and limitations", "Tools and technologies" | Name the section after what is actually in it (one concrete noun or verb phrase), not a symmetrical noun pair |
| 46 | **Empty parent headings** — a heading whose only children are more headings, with no prose under it | Put a sentence under the parent, demote it, or delete it |
| 47 | **Forced miniature tables** — a one- or two-row table, or a two-column table where the second column restates the first, when prose would do | Write the facts as prose (or a real comparison table with ≥3 rows and columns the reader actually scans) |
| 48 | **Stated lesson / tidy bow** (stories, personal posts, case studies) — the narrator or last line spells out what it all meant (*She finally understood that home was never a place.* / *And that's when I learned that failure is a teacher.*), and every thread resolves on one straight line | Delete the moral sentence; end on the last concrete event, image, or open question and let the reader infer. Rewording keeps the shape, so cut it outright. Sibling of #22 |
| 49 | **Both-sides wrap / false balance** — two positions set up, then politely reconciled or left at *it depends*: *While X has benefits, it also has drawbacks.* / *Ultimately, the best choice depends on your needs.* / *On one hand…, on the other… it's complex.* | Say which way the evidence leans, or give the choice by case (*Pick Pro if you have more than three editors*). If the source truly takes no side, say what is unresolved and what would settle it. Keep real hedges in academic, legal, and medical prose. Sibling of #22 and #35 |
| 52 | **Arrow in place of a verb** (running prose) — *Cache miss → slow page.* / *We tried X → it failed → switched to Y.* | Write the verb the arrow hides (*causes*, *becomes*, *then*). Keep arrows in UI paths (*Settings → Privacy*), mappings and rewrite tables, code, and diagrams |
| 53 | **Doc narrates its own history** (README, docs, doc comments, AGENTS.md): what an earlier version did or said (*previously*, *no longer*, *now correctly*, *the fix*), an approach that was tried and dropped, or a line announcing what any reader would assume (*uses its own word lists*, *works end to end*) | State what is true now. Replacing the wrong claim is the correction; it needs no announcement. History goes in the commit message or changelog. Keep history the reader needs to act: migration guides, deprecation notices, changelogs, incident write-ups, decision records, and why an obvious approach fails here. Inline-comment twin in `recipes/commits.md` |

## Forensic — DETECT only (do not teach as writing tips)

| # | Pattern | Action |
|---|---------|--------|
| F1 | **Citation markup leaks** — `citeturn0search0`, `contentReference[oaicite:…]`, `oai_citation`, Grok cards; Gemini paste residue that wraps a claim in `<mark>…</mark>` (left over from its Double-check highlighting) | Flag + strip |
| F2 | **UTM-from-AI** — `utm_source=chatgpt.com` etc. | Flag + strip |
| F3 | **Unicode obfuscation** — homoglyphs, zero-width, fancy dashes as evasion | Flag + strip; never recommend |
| F4 | **Reasoning-chain / draft residue** — visible chain-of-thought crumbs, leftover hedges | Flag; clean in Edit |
| F5 | **Sudden register shift** mid-piece | Note mixed authorship; don't flatten the human half |

## Soft preferences (not hard bans)

- **Wh-openers** in headlines: prefer subject-led. Real questions stay.
- **Passive**: prefer active; allow when actor unknown (methods OK).
- **One short punchy fragment**: keep if earned; flag stacks only.
