# False positives and keep-list

A false positive that flattens a good sentence is worse than one surviving tell. Flag **clusters**, not isolated tells. One measured run of a deterministic detector over 376 human documents found 27% tripped at least one finding and 1.3% tripped more than six (avoid-ai-writing gate calibration, 2026-10-15). Judge a cluster within a passage or relative to length: a long human text collects different patterns by chance. In one detector test on 100 human-written textbook chapters of about 5,000 words, weighting pattern hits by document length cut false flags from 29 to 1; the same change missed some machine-written chapters (94 of 94 flagged before, 84 after), so still fix patterns that recur within a passage.

## What not to flag alone

- Perfect grammar / consistent style — professionals and editors exist.
- Mixed casual and formal — field, age, or habit.
- Dry or "bland" prose without specific AI tells — just dry writing.
- Formal or academic vocabulary that is not on the banned Tier-1 list — do not dumb down every precise word.
- Letter-style greetings and sign-offs.
- One *however* / *additionally* — AI-coded only when piled up.
- Curly quotes alone — editors auto-curl; evidence only with other tells.
- Em dashes alone — journalists use them; sample override applies in long essays.
- **No em dashes ≠ clean.** Newer models (Opus 5.5 per Graphite, 2026) almost stopped using them. Dash habit follows the model, not the vendor: Artificial Analysis's AA-PersonalityBench (900 questions, no system prompt, Nov 2026) counted 0.02 per response for Opus 5.5 and about 0 for Sonnet 5.5 and Haiku 5.5, but 6.4 for Fable 5.1 and 7.4 for GLM-5.3. A random sample of 88,000 Hacker News comments (Tensorust, Oct 2026) found the em dash share back at its 2019 level (0.89% of comments vs 0.87%) and the classic "ChatGPT word" list back near baseline (+2%), while *it's not just X, it's Y* stayed up about 65% (0.36 vs 0.22 per 10,000 words). In Detect, weight phrase frames (`banned-words.md`, Model phrase frames), the binary-contrast reveal (#7), and grammar (patterns #42–43) over dash count or a single vocabulary hit. Venue matters: in 100 large subreddits (KissMyPost, Oct 2026; 15.8M long posts and 242M long comments, 2016 to Sep 2026), long posts with an em dash were still about 7 times the 2021 rate (5.61% vs 0.75%), while long comments only went from 0.68% to about 1.2%. Text drafted elsewhere and pasted in (launch posts, announcements) still carries the dash far more than typed replies, and 0.70% of long posts had one before chatbots, so a dash stays weak evidence for any single text. The no-dash rule for short copy still applies when writing.
- **Edited is not generated.** Many measured tells here are rates from text a model drafted. A person's draft that a model then edited keeps its source's style profile: across 8 models and 5 domains, style features told edited text from generated text almost perfectly (AUC 0.98) but told edited text from the human original much less well (AUC 0.80) (Shan, Lee, Hao, EMNLP 2026). So a polished human draft with few tells is the expected case, not a miss, and rates measured on drafts (banned-words, rhythm) may not carry over to edits. The edit trace in that study was dilution: the share of content words fell sharply (d = −3.10) while lexical diversity and entropy moved little. In Edit, check the result did not get wordier around the same nouns and verbs.
- One short sentence for emphasis — flag only stacks of dramatic fragments.
- A list of three alone — keep three items when the meaning has three. A reference set of about a million words of human prose (Project Gutenberg) runs about 5 lists of three per 1,000 words. Rule-of-three padding (#16) is the third item that adds nothing, or triads stacked paragraph after paragraph.
- *Not only… but also* / *not X but Y* alone — ordinary correlatives. In one human-vs-machine corpus count, "not only… but" showed up 16 times in 143k human words and 5 times in 115k machine words. The binary-contrast tell (#7) is the minimizer-then-upgrade reveal (*isn't just X, it's Y*) or plain corrections stacked a few sentences apart.
- Reporting verbs on documents and data (*the study found*, *the log shows*, *the report says*) and settled idioms (*the car died*) — ordinary English. #18 targets invented body or desire verbs on things (*the bug bites*, *the config wants*), and like other single features it is weak evidence per text; flag a cluster.
- Arrows in menu paths, before→after tables, type signatures, and diagrams — notation, not prose. #52 is an arrow standing in for a verb inside a sentence. In one calibration (slopstop, Nov 2026), arrow-for-verb fired in 0% of 146 human blog posts and 68% of 110 agent-written design docs; the two sets differ in register too, so treat it as strong in agent docs and status notes, weaker elsewhere.
- Modal plus negation (*could not possibly*, *might never*) — plain emphasis, not a qualifier stack (#35). In one human-corpus check, 3 of 4 hedge-stack flags were this over-match. The stack is *could potentially*, *may eventually*.
- Deliberate repeated openings that build rhythm ("She came. She saw…") when they earn it.
- *Honestly* / *look* mid-sentence — ordinary speech; theatrical standalone openers are the tell.
- Useful limits, legal/safety notices, real corrections, named FAQ answers.
- Real design alternatives the reader may choose — cut only fake alternatives set up to dismiss.
- A general phrase like *researchers have found* or *it is widely held* in a lead or topic sentence when the next sentences name the source. Wikipedia's weasel-words guideline makes the same exception; flag #5 only when no attribution follows.
- Unsourced claims — common on the web; not proof of AI.
- Clean formatting from templates/CMSes.
- Quoted / titled / exemplified phrases being discussed, not used.
- Text clearly predating Nov 30, 2022 (ChatGPT public launch) — almost never model-written.

## Keep — voice, not slop

- Earned fragments after a long sentence, used sparingly.
- Deliberate parallelism the author would defend.
- Strong closing lines that are concrete, not aphorism kitsch.
- First-person conviction: *We think…*, *I'm not comfortable saying…*
- Bluntness, humor, profanity, self-interruptions, honest admissions that belong to the writer.
- Mixed feelings and unresolved tension that names what is unresolved and why. #49 targets the reflexive *it depends* or *both have merits* wrap on a question the piece already answered.
- Specific unusual details, dated slang, genuine parentheticals/self-corrections.
- Non-native English choices that are clear and intentional (detectors over-flag ELL writing — do not "fix" accent or atypical grammar into generic Mid-Atlantic).
- Neurodivergent rhythm / info-dump density when it is the author's real cadence — cut formula, not cognition.
- Scientific domain terms (*weighted interval score*, gene names) — precision ≠ jargon.
- Legitimate *associated with* / *linked to* in science, epidemiology, or sourcing when the relationship is genuinely unknown or statistical — cut only when it hides a concrete role the source already names.
- Semicolons and complex punctuation (not a tell).
- Parentheses (allowed).

## Validation questions before cutting

1. Does cutting lose meaning? → keep or reword.
2. Formula or author choice they'd defend?
3. Announce rather than deliver?
4. Heat or light? Cut heat.
5. Would a skeptical reader trust the sentence more without it?

If it survives all five, leave it.

## Over-edit failure

Already-strong human text often wants a light edit or **leave alone**. Changing more than ~1/5 of a control sample without clear reason is a warning. Do not replace AI slop with a new formula (clipped aphorisms, tidy triads, consultant voice). If a finished draft already reads clean, return it verbatim; on a targeted edit, touch only the requested span. In one before/after audit (mblode/agent-skills Ghostwriter, Dec 2026), routing by job first with that rule and cutting the prompt in half (1,708 → 839 words) raised finished drafts preserved from 23/36 to 33/36 and eval assertions from 79/95 to 85/95.

In one test of seven humanizer skills on 50 pre-LLM human passages (Weinmeister, Nov 2026), the zero-tolerance rule sets edited up to 95% of sentences in already-concise text, and the three heaviest added 2 to 3 times as many new tells as a plain cleanup prompt. The typical damage is a passive turned active with an invented subject: *these were composed in the 19th century* became *composers wrote these*, *squash and beans are grown* became *growers plant*. If the source names no actor, keep the passive.

Make one pass. A second tells-only pass over text that already reads clean costs precision: on 8 held-out answers it cut the remaining tells from 1.5 to 0.1 but blurred claims (*one of the most common* → *a common*, *votes of importance* → *votes*), and a blind judge preferred the single-pass version 5–0 (etodanik/deslop). Re-edit only for a named `references/eval.md` failure, not because a self-score says the text could be cleaner.
