# Build your own canon: ai-newsroom

The scripts, the blind five-editor panel, the merge and the round loop are the skeleton, and they are meant to stay. The taste is not: the four article formats with their word bands, the title and paragraph limits, the lists of banned title openers and section names, the five X formats, the seven levers, the editors' checklists and the verdict thresholds are a shipped example. They are a reasonable start for a desk with no archive. Once you have published articles and a few review rounds of your own, replace them with the recipes below.

## What is baked in

| File | What it holds | Slot that overrides it |
|---|---|---|
| `templates/brand-profile.md`, `## Formats` | 4 formats: word band, H2 cap, summary block, required sections | Your `brand-profile.md`: one `### <format>` block per format, keys `words`, `h2_max`, `summary`, `summary_bullets`, `requires` |
| `newsroom_profile.py` `DEFAULTS` | Title 70, description 155, 4 sentences per paragraph | `## Channels`: `title_max`, `description_max`, `paragraph_max_sentences` |
| `structure_lint.py` word lists | Banned title openers, banned H2 names, summary headings, weak openers, padding words | `## House rules`: `title_banned_openers`, `banned_h2`, `summary_headings`, `weak_openers`, `padding` |
| `structure_lint.py` `DEFINITION_OPEN` | The pattern that flags a definition as the first sentence ("X is a ...") | Edit the constant; no profile key. It stays on whatever `weak_openers` holds |
| `skills/x-article/references/format-templates.md` | 5 X article formats | Edit the file |
| `skills/x-article/references/levers.md` | 7 levers for long-form posts | Edit the file |
| `x_article_check.py` | X title 100, 3 sentences per paragraph, word band | `--title-max` and `--max-sentences` for the first two; `words` in an `### x-article` block in the profile for the band |
| `skills/newsroom-review/references/editors.md` | 5 lanes, each with its checklist | Edit the file; a new lane also needs `EDITORS` and `SECTIONS` in `review_run.py` |
| `skills/newsroom-review/references/chief-editor.md` | How conflicts are resolved | Edit the file |
| `review_run.py merge` | SHIP under 5 recommended, REWRITE at 3 blocking, 5 rounds | `--recommended-limit`, `--rewrite-at`, `--max-rounds` |
| `skills/x-article/references/source-ladder.md` | 5 rungs of sources; rung 5 does not ship | Edit the file and the rung line in `templates/sources.md` together |

`## House rules` is optional. Each line is a comma-separated list. A list you leave out keeps the value built into `structure_lint.py`, and a profile with no such section behaves exactly as before.

## Recipe: formats from your 5 to 10 best articles

**Inputs:** 5 to 10 published articles per format that did their job (by whatever you measure: signups, replies, time on page), plus 3 that did not. Markdown files.

1. Set 2 good articles and 1 weak one aside for the test.
2. Run `python3 skills/newsroom-review/scripts/structure_lint.py article.md --json` on each remaining good article with no profile. Note the word count, the H2 count and the number of summary bullets from the `detail` fields.
3. For each format take the range that covers your good articles and write it as `words`, `h2_max` and `summary_bullets` in a `### <format>` block. Write the range you saw. Do not round it to a tidy number.
4. List the H2s of the good articles side by side. A section present in all of them goes into `requires`. A summary block present in all of them means `summary: required`.
5. Above the keys, write two sentences the editors will read: who the format is for, and the order of its parts.
6. A format in the template that you never publish gets deleted. A kind of article you publish that fits no block gets its own block.

**Test:** run `structure_lint.py --profile brand-profile.md --format <key>` on the 3 held-out articles. The 2 good ones should pass `length`, `headings`, `template` and `summary block`. If the weak one passes every row too, the block describes articles in general and not your good ones: tighten the band or add a required section that the weak one lacks.

## Recipe: house rules into the brand profile

**Inputs:** 10 or more published titles with their H2 lists, the titles and headings you have rejected in edits, and 3 articles your editor rewrote the opening of.

1. Copy the `## House rules` section from `templates/brand-profile.md` into your profile.
2. `title_banned_openers`: from the rejected titles, take the opening words that repeat. Remove any shipped entry that one of your good titles uses.
3. `banned_h2`: section names your editor renamed more than once. If your house style keeps a closing section called "Summary", take it out of this list.
4. `summary_headings`: the heading your summary block really carries ("In brief", "The short version"). The summary block is not counted toward `h2_max`, so a wrong value here shows up as one H2 too many.
5. `weak_openers`: the first words of the openings your editor rewrote. `padding`: connectives your editor cuts on sight. This list is case-sensitive, so write the words as they appear at the start of a sentence.
6. Set `title_max`, `description_max` and `paragraph_max_sentences` under `## Channels` from the longest good title, description and paragraph in your sample, and check them against the platform's own limits.
7. A rule a script cannot count (how a section should end, when a table is allowed) goes into the profile as a plain sentence. The editors read the profile text.

**Test:** run `structure_lint.py` on 3 held-out published articles and on 2 drafts your editor sent back. The published ones should show no FAIL in `title`, `headings`, `hook` or `punctuation and padding`. Each returned draft should fail at least one row that matches the reason it was returned. A FAIL on a published article that nobody on the desk agrees with means the list is too wide.

## Recipe: X formats and levers

**Inputs:** 5 to 10 of your own long-form posts with their numbers (views, saves, replies), plus 5 that fell flat.

1. For each good post, fill one row of the table in `format-templates.md`: its job, body shape, proof and close. Posts that share a row are one format.
2. Keep a shipped format only if at least 2 of your good posts fit it. Add a row for a shape of yours that the file lacks, with its skeleton under the table.
3. Go through `levers.md` lever by lever. Mark each "seen" if your good posts use it and your flat ones do not, "not seen" otherwise. Remove or reword the ones not seen, and add a lever for any pattern that separates your two piles.
4. If your posts run longer or shorter than the checker expects, add an `### x-article` block to the profile with `words` (the only key `x_article_check.py` reads from it; `h2_max` there applies when you run `structure_lint.py --format x-article`).

**Test:** hold back 2 good posts and 1 flat one. Each good post should fit one row of your table without stretching, and `python3 skills/x-article/scripts/x_article_check.py post.md --profile brand-profile.md` should give it no FAIL. The flat one should miss a lever or fail a row.

## Recipe: voice

The complete voice method lives in a sibling pack: `voice-extractor` in [anti-slop-kit](https://github.com/mavrin-xv/anti-slop-kit) builds a profile from 5 to 30 samples and tests it on held-out text. Run it per author, then write the result into a `### <Author name>` block under `## Voices`, using the five lines from step 3 of `skills/newsroom-setup/SKILL.md`. Put the author's banned words under `## Banned`. **Test:** give the voice editor one held-out piece by the author and one by somebody else, both labelled as that author. It should pass the first and flag the second.

## Recipe: editors and verdict thresholds

**Inputs:** the `run-N/` folders of 5 or more finished reviews, and what a human editor finally did with each draft.

1. For each lane, count the findings the writer accepted and the ones a human overruled. An item overruled most of the time is not your rule: reword it in `editors.md` or delete it.
2. List what the human editor changed that no lane caught. Add each as a checklist item to the lane it belongs to. Add a sixth lane only when several misses share a subject, as described in `skills/newsroom-review/SKILL.md`.
3. Compare the merge proposal with the human decision for every round. If drafts proposed as FIX were rewritten anyway, lower `--rewrite-at`. If drafts with a handful of recommended findings shipped unchanged, raise `--recommended-limit`.
4. If the chief editor keeps settling one kind of conflict the same way, write that as a rule in `chief-editor.md`.

**Test:** rerun `review_run.py merge` with the new flags on 2 held-out runs. The proposed verdict should match what the human editor did.

## Process

Lint, packet, five blind editors, merge, chief editor, next round: this order is skeleton. Keep the editors blind to each other and keep the quote check in the merge. The source ladder is close to skeleton too: you can rename the rungs for your field, but a figure with no traceable origin should stay out.

## When to recalibrate

- A new format, or a format you stopped publishing: the formats recipe for that block.
- A new author: the voice recipe for that author only.
- The human editor overrules the same lane three reviews in a row: the editors recipe.
- A published article fails the lint and the desk agrees with the article: the house rules.
- A platform changes its limits: `## Channels` and the dated platform facts in `skills/x-article/SKILL.md`.
- Every 20 published pieces: rerun the formats test on the newest five.

## The shared method

The loop behind every recipe here (collect, extract, write the slot, test on held-out samples, recalibrate) is described once for all packs: https://github.com/mavrin-xv/agent-skill-packs/blob/main/docs/build-your-own-canon.md
