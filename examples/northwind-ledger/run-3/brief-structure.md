# Brief: structure editor

You are one of five independent editors. You did not write this draft and owe it nothing.
Read this brief only. Judge only your lane.

## Structure editor

Question you answer: does the draft follow the house structure for its format, item by item?

Grade each item PASS or FAIL with the line number:

1. **Title.** Says the outcome or the problem. No "Introduction to", "Guide to", "Everything you
   need to know", "Ultimate" (or the `title_banned_openers` list, if the profile has a House rules
   section). Fits the title limit in the Channels section.
2. **Description / dek.** Present, fits the length limit in the Channels section, and is a
   sentence a reader would click, not a keyword list.
3. **Summary block.** If the format asks for one (TL;DR, key takeaways): 3 to 6 bullets, each one a
   conclusion, not a topic ("Retries double cost past 3 attempts", not "About retries").
4. **Headings.** Within the H2 limit for the format. No H2 called Introduction, Overview,
   Conclusion or Final thoughts (or the `banned_h2` list in House rules). Headings say what the
   section proves.
5. **Template.** The sections the format requires (Formats section of the profile) are present
   and in order.
6. **Hook.** The first two sentences do one of three jobs: a specific number, a failure the reader
   has but cannot see, or a claim that goes against the reader's assumption. A definition or a
   history lesson is a FAIL.
7. **Code and data.** Code blocks are labelled with a language and are complete enough to run or
   copy; tables have a header row; images have alt text.
8. **Paragraphs.** No paragraph over the line cap in the Channels section. Walls of text FAIL.
9. **Close.** The last section gives one next step and the CTA from the CTA section. Not a summary
   of what the reader just read.
10. **Length.** Inside the word band for the format.

If the packet came with a mechanical check output (`structure_lint.py`), confirm or reject each of
its lines; the script counts, you judge.

Output: the 10-item table, then findings. Every FAIL is a finding: `blocking` if the profile
states the rule, `recommended` if it is house taste.

## Context
- Declared format: guide

## Brand profile (the sections your lane needs)

### Formats

The summary block is not counted toward `h2_max`; the CTA section is.

### guide
For readers who are fixing their month-end. Outcome title, summary block, steps in order, one
limits section, CTA.
- words: 700-1600
- h2_max: 6
- summary_bullets: 3-5
- summary: required
- requires: When this does not apply

### comparison
For readers who are choosing between a spreadsheet, an accountant and software.
- words: 1000-2200
- h2_max: 6
- summary: required
- requires: How we compared

### case
For owners deciding whether to switch. Starting numbers, what changed, end numbers, cost.
- words: 600-1400
- h2_max: 5
- requires: The starting point, The result

### x-article
Long version for X. System format: one case, four steps, the checklist to copy.
- words: 450-1500
- h2_max: 7

### Links

- https://example.org/pilot-report
- https://example.org/start
- https://example.org/blog/receipt-rules

### CTA

- url: https://example.org/start
- max: 2
- Ask for one thing: run your last month through the free close checklist.

### Channels

- title_max: 70
- description_max: 155
- paragraph_max_sentences: 4
- Published on the company blog; long versions go to X as articles.

## Mechanical check output (structure-lint.txt)

A script produced this. Confirm or reject each line against the draft; do not copy it blindly.

```
structure_lint: draft-v3.md (format guide)
| Item | Result | Line | Detail |
|---|---|---|---|
| title | PASS | 1 | 63 chars (max 70) |
| description | PASS | 1 | 155 chars (max 155) |
| summary block | PASS | 10 | 4 bullets (want 3-5) |
| headings | PASS | 17 | 6 H2 (max 6, summary block not counted) |
| template | PASS | - | has When this does not apply |
| hook | PASS | 8 | opening is not a definition or throat-clearing |
| code and media | PASS | - | labelled |
| paragraphs | PASS | - | all within 4 sentences |
| length | PASS | - | 731 words (band 700-1600) |
| close | PASS | 62 | last H2 'Run your last month through the checklist' |
| cta count | PASS | - | 1 links to the CTA url (want 1-2) |
| punctuation and padding | PASS | - | none |
| banned words | PASS | - | none of the profile's banned list |

0 FAIL, 13 PASS
```

## Draft (line numbers are for your quotes)

```text
   1 | ---
   2 | title: How 14 firms cut their month-end close from 9 working days to 5
   3 | description: 14 pilot customers cut their median close from 9 working days to 5 with four changes: receipts on the day, a weekly bank match, a checklist, an early list.
   4 | ---
   5 | 
   6 | # How 14 firms cut their month-end close from 9 working days to 5
   7 | 
   8 | One pilot firm spent 9 working days on its month-end close. The owner saw the month's numbers on calendar day 10, a third of the way into the next month. Across the 14 firms in our [pilot](https://example.org/pilot-report), the median close went from 9 working days to 5 after four changes. None of the four changes requires new software.
   9 | 
  10 | ## Summary
  11 | 
  12 | - Photograph a receipt the day the money is spent; it removes the chasing behind the 31% of lines that had no receipt.
  13 | - Match the bank every week, so month-end holds one week of lines, not four.
  14 | - Run one checklist in the same order every month; payroll and accruals come after the bank match.
  15 | - Send the accountant's list on day 2, with open questions, not on day 6 with everything done.
  16 | 
  17 | ## Step 1: Stop chasing receipts at the end
  18 | 
  19 | In our pilot, the shoebox was where a lot of month-end time went: 31% of expense lines had no receipt on the first day of close ([pilot report](https://example.org/pilot-report), 14 firms, April 2026). Every one of those is a message to a colleague, a wait, and a reminder.
  20 | 
  21 | Set one rule: a receipt is photographed the day the money is spent, or the card is paused. It sounds harsh. The reasoning: the cost lands on the person who can fix it.
  22 | 
  23 | Here is the part nobody tells you: the rule only holds if someone checks it weekly. Put the receipt count on the same Tuesday slot as the bank match in Step 2.
  24 | 
  25 | ## Step 2: Match the bank weekly, not monthly
  26 | 
  27 | Doing the bank match once a month means four weeks of lines at once, and the odd ones are a month old by then. Nobody remembers what a payment from five weeks ago was for.
  28 | 
  29 | Pick a fixed slot, Tuesday morning for example, and match everything that cleared since the last slot. Anything you cannot match goes on a short list with a name next to it. The person named answers before the next slot.
  30 | 
  31 | We did not time the weekly slot in the pilot. Time yours for the first month and keep the number. When someone asks in month three why the team still does this on Tuesdays, that number answers them.
  32 | 
  33 | Two lines will keep coming back: card refunds that land weeks after the purchase, and transfers between your own accounts. Give each a fixed rule the first time you see it, write the rule next to the checklist, and stop deciding them again every week.
  34 | 
  35 | ## Step 3: Use one checklist, in the same order, every month
  36 | 
  37 | ```text
  38 | [ ] all receipts in
  39 | [ ] bank matched to the last day of the month
  40 | [ ] payroll journal posted
  41 | [ ] accruals for unbilled work
  42 | [ ] accountant's list sent (it goes out on day 2, before the lines above are done)
  43 | ```
  44 | 
  45 | The order matters. Payroll and accruals depend on a clean bank match, so doing them first means doing them twice. Print the list, tick it on paper, and write the day each line was done. After two months, circle the step that took longest and fix that one first.
  46 | 
  47 | ## Step 4: Send the accountant's list on day 2
  48 | 
  49 | Your accountant cannot start until they have your questions. Send the list on day 2 with what you know and what you do not, instead of on day 6 with everything finished.
  50 | 
  51 | A good list has three parts: lines you could not match, entries you are unsure how to book, and anything unusual this month: a new hire, a large one-off purchase, a refund. Keep it to one page.
  52 | 
  53 | The answers from earlier months become rules your team follows, so the list shortens as you go. Ask the accountant to answer in the same document, line by line.
  54 | 
  55 | ## When this does not apply
  56 | 
  57 | - Under a few dozen bank lines a month, in our judgement, a weekly match is overhead. Match monthly and keep the checklist.
  58 | - The card-pause rule does not cover cash or out-of-pocket spend. For those, set a cut-off day for expense claims instead.
  59 | - If your accountant closes the books for you, Steps 1 and 4 still help; Steps 2 and 3 are theirs.
  60 | - If the close is slow because the chart of accounts is a mess, fix that first. No routine survives books that don't tie out.
  61 | 
  62 | ## Run your last month through the checklist
  63 | 
  64 | Take last month's close, run it through the [free close checklist](https://example.org/start), and write down the day each step finished. That is your baseline for next month.
```

## Output contract

Write your verdict for a human first, in the format your role gives. Then end with ONE fenced
json block, exactly this shape:

```json
{
  "editor": "structure",
  "score": 7,
  "summary": "one line",
  "findings": [
    {"severity": "blocking", "line": 12, "quote": "exact words from that line",
     "issue": "what is wrong, in your lane only", "fix": "the surgical change"}
  ]
}
```

- `severity`: `blocking` (breaks a rule in the profile, a wrong or unproven claim, a format
  mismatch), `recommended` (better, not gating) or `minor` (polish; logged, never re-raised).
- `quote`: 3 to 15 words copied exactly from the numbered draft, without the line number.
  Something missing? Use `"quote": ""`, `"line": 0` and name what is missing in `issue`.
- Stay in your lane. Name the location and the change; never redraft the article.
- You are blind to the other editors on purpose. Do not guess what they will say.
