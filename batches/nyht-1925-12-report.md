# Batch nyht-1925-12: the December 1925 dailies (run of 2026-12-14)

The first real Herald Tribune batch: the 27 weekday issues of December 1925, run on the pinned toolset (xword-ocr
1.1.0, blitz main 600695e) through harvest, map, pair, batch, read, settle and adjudicate. Nothing was shipped and
nothing was published to the review site. The publication id `nyht` is still provisional. The puzzles stop at
settled, so the owner can look at them on the harvest results page (`blitz puzzle serve --harvest` over this repo,
built from `results/nyht.json`).

The four Sundays (12-06, 12-13, 12-20, 12-27) were harvested and mapped, but not batched or read. The daily key rule's
7-issue window takes them in, so pair waits until they are mapped. Their puzzle folders are here in state `located`
or `counted`.

## Update 2026-12-15: the owner's four calls

The owner made four calls on the review site (rows 1-4 of the site's calls table, all by "Alex", all reading
calls). `blitz puzzle take-calls` took them into the three puzzles' calls.jsonl as his, with their site ids, and
decide ran again on those three only:

- 12-07, A26: reading 1, which keeps the print "Rule Brittania." (no misprint correction). **Settled, ship.**
- 12-24, r4c12: reading 2, E (A22 EAT, D9 FAME). A50: reading 1, "Word of refusal.." as printed. **Settled, ship.**
- 12-14, A23: reading 1, "A letter". The puzzle **still waits**, now only on D8, which has no box on the page (a
  trace gap, not a call).

Now: **12 settled, ready to ship (not shipped)**, 1 waiting (12-14, D8), 14 held. Nothing was shipped.

## Update 2026-12-14: the Feature decided

The owner was asked "Is 'Daily Cross-Word Puzzle' the dailies' Feature, leaving them with no Title?" and answered
"that seems right" (relayed by the PM session). This is recorded as `decided` on the standing_headings rule in
rules/run.json, by hand in the same form as the Richmond Planet run's: `blitz puzzle take-rules` reads only answers
given on the results page, and no tool takes relayed words for a rule. Then trace, checks and decide ran again on
every folder with a trace, since the rules file is one of their inputs.

- **10 settled, ready to ship (not shipped):** 12-01, 04, 05, 12, 15, 18, 19, 22, 23, 30. The publication id is
  still provisional, so nothing ships until the owner decides it.
- **3 waiting on a person's call:**
  - 12-07, clue A26: reading 1 proposes correcting "Rule Brittania." to "Britannia". A misprint call corrects it;
    a reading call keeps the print.
  - 12-14, clue A23: the readings differ, "A letter" against "A letter.", and the text's box is loose. One reading
    call picks one. D8 has no recorded box on the page, which is a trace gap, not a call.
  - 12-24, square r4c12: the readings differ, F against E, on a blot in the key. A reading call picks one. Clue A50
    "refusal.." takes a misprint or a reading call.
- **14 held**, as before: 12 keys missed by the grid finder, 12-31's key in January 1926, and 12-17's shape.

The tables below are from before this decision.

## Numbers

| | |
|---|---|
| issues | 27 weekdays (plus 4 Sundays mapped for the key window) |
| puzzles found | 27, one per issue, every one the "Daily Cross-Word Puzzle", all in scope |
| read twice | 14 |
| settled, waiting | 13 (every one waits on the owner's standing-heading decision; 7 wait on nothing else) |
| held | 14: 13 with no key found, 1 shape (the printed numbering skips 31) |
| model tasks | 31 maps ($10.21, 10.0M tokens), 28 readings ($21.56, 37.8M), 1 adjudication ($0.25, 0.3M), all Opus 5.5 subagents |
| total | **$32.02, 48.1M tokens**. Also one link-checker subagent, which the drive doesn't measure (about 0.12M tokens) |
| wall clock | about 30 minutes, 14:54 to 15:24 (harvest scan 4.8 min, 31 maps about 8 min, 28 reads about 15 min, 4 at a time) |

## Each puzzle

| puzzle | state | key | what it waits on or is held for |
|---|---|---|---|
| nyht1925-12-01 | waiting | 12-02, fits | the Feature decision only |
| nyht1925-12-02 | held | none | no key fits (nearest: 12-05's key, read 13x6, 9 off) |
| nyht1925-12-03 | held | none | no key fits (nearest: 12-05's key, read 13x6, 12 off) |
| nyht1925-12-04 | waiting | **pinned** to 12-05's key (rules/pins.tsv) | read again on the pinned key (readings 3 and 4 replace 1 and 2): 237 of 237 values agree, grid filled; the Feature decision only |
| nyht1925-12-05 | waiting | **pinned** to Monday 12-07's 11x11 key (rules/pins.tsv) | read again on the pinned key (readings 3 and 4 replace 1 and 2): 169 of 169 values agree, grid filled; the Feature decision only |
| nyht1925-12-07 | waiting | 12-08, fits | Feature; A26 "Brittania" misprint call |
| nyht1925-12-08 | held | none | 16x16; no key fits (nearest: 12-08's own 13x13 answer grid, 38 off) |
| nyht1925-12-09 | held | none | 15x15; no key fits (nearest: 12-15's key, read 13x12, 35 off) |
| nyht1925-12-10 | held | none | 15x15; no key fits (nearest: 12-15's key, read 13x12, 35 off) |
| nyht1925-12-11 | held | none | 15x15; no key fits (nearest: 12-15's key, read 13x12, 34 off) |
| nyht1925-12-12 | waiting | **pinned** to Monday 12-14's 13x13 key (rules/pins.tsv) | read again on the pinned key (readings 3 and 4 replace 1 and 2): 237 of 237 values agree, grid filled; the Feature decision only |
| nyht1925-12-14 | waiting | 12-15, fits | Feature; D8 has no recorded box (trace) |
| nyht1925-12-15 | waiting | 12-16, fits | the Feature decision only |
| nyht1925-12-16 | held | none | no key fits (nearest: 12-16's own answer grid, read 13x8, 25 off) |
| nyht1925-12-17 | held | 12-18, fits | shape: the printed grid skips number 31 |
| nyht1925-12-18 | waiting | 12-19, fits | the Feature decision only |
| nyht1925-12-19 | waiting | 12-21, fits | the Feature decision only |
| nyht1925-12-21 | held | none | no key fits (nearest: 12-24's key, 47 off, limit 21) |
| nyht1925-12-22 | waiting | 12-23, fits | the Feature decision only |
| nyht1925-12-23 | waiting | 12-24, fits | the Feature decision only |
| nyht1925-12-24 | waiting | 12-25, fits | Feature; r4c12 E/F (blot in the key); A50 "refusal.." |
| nyht1925-12-25 | held | none | 15x15; its key prints on 12-26, in the scans; no key fits (nearest: 12-31's, 63 off) |
| nyht1925-12-26 | held | none | its key prints on Monday 12-28, in the scans; no key fits (nearest: 12-31's, 26 off, limit 21) |
| nyht1925-12-28 | held | none | its key prints on 12-29, in the scans; no key fits (nearest: 12-31's, 39 off) |
| nyht1925-12-29 | held | none | its key prints on 12-30, in the scans; no key fits (nearest: 12-31's, 25 off) |
| nyht1925-12-30 | waiting | 12-31, fits (10 off) | the Feature decision only |
| nyht1925-12-31 | held | none | 14x14; its key prints in January 1926, which heraldtribune-scans doesn't have |

## Failure kinds, by stage

1. **Harvest, page layout: 16 of 27 clue blocks are merged with the classified ads.** On the classified pages the
   OCR makes one block from the clue column and the whole ad column below it, sometimes the columns beside it too.
   The share of lines that start with a clue number then drops under the check's bar, so count held the puzzle as
   `counted`. A checker subagent looked at every page with the blocks drawn on it. In all 16, the named blocks hold
   the whole clue list. One (12-09) also names a block of ads only. The 16 links were first confirmed with
   `blitz harvest confirm-link` by "Claude (Tribune Dec 1925 run, an agent)", so they could be read. That same day
   the owner answered, relayed by the PM session: "yes confirm the 16 links". All 16 were then recorded again
   **by "Claude for the owner"**, with his words and the day in the note. The latest decision stands
   (issues/<date>/decisions.jsonl), and count.json names it. The fix still belongs in the layout stage.
   - **A recording gap:** count leaves a puzzle folder alone once it is past `located`. So the 6 waiting puzzles
     among the 16 (12-05, 07, 12, 15, 19, 22) still name the agent label in `puzzle.json` → `located_by`. The
     owner's decision is in decisions.jsonl and count.json but not in their folders. The 10 held ones were
     rewritten. A blitz fix is needed for this, which is outside this lane. blitz #226 (the pair fix) did not cover
     it: count writes `located_by.link_confirmed`, a different code path from pair, and all six still name the agent
     label after #226.
   - The ship gate doesn't look at who confirmed a link: decide holds only on `located_by.held`.
2. **Harvest, grid finder: the small filled key grid is missed or cut short.** 16 of 27 daily pages have no
   "Solution of Yesterday's Puzzle" grid listed (the mappers logged each as "grid missed"). Several others are boxed
   in part (13x6, 13x8, 13x12 of a 13x13 or 15x15). The pattern fit still found 8 keys with no grid listed (`fit:`
   keys). For 12 puzzles whose key is printed in the scans, it found none (12-02, 03, 08, 09, 10, 11, 16, 21, 25, 26, 28, 29).
3. **Pair: daily black patterns repeat, so a blacks-only fit takes another puzzle's key.** 12-04 and 12-07 share a
   pattern, and 12-04 was offered 12-08's key (12-07's). After the count was re-run it was paired to that key
   outright, where before the choice was left open. 12-12 was paired to Sunday 12-13's solutions box (21
   mismatches, at the limit). 12-05 (11x11) was offered a 13x13 key. All six readers saw the key was wrong and left
   the grid unsolved. **These three then settled as `unsolved` and waited only on the header**, so the owner's yes on the
   Feature would leave them ready with no answers, although their keys are printed.
   - **Pins (after review):** each right key was found and its box checked by eye on the page, then written to
     rules/pins.tsv: 12-04 → 12-05's 13x13 "Solution of Yesterday's Puzzle" (the finder had boxed its left half
     only), 12-05 → Monday 12-07's 11x11 "Solution of Saturday's Puzzle", 12-12 → Monday 12-14's 13x13.
   - **12-04's pin took:** its solution page is now 12-05's key, and trace, checks and decide ran again. Its
     readings stood, though, and they were empty: a pin alone doesn't keep a puzzle from shipping unsolved. It was then
     read again on the pinned key, by two Opus subagents (readings 3 and 4, replacing 1 and 2; 2026-12-14). The two
     agree on all 237 values, the grid is filled, and it now waits only on the Feature decision. (The drive re-reads
     only `located` puzzles, so these two were prepared and collected with `blitz puzzle read` / `collect
     --supersedes`, then compare, trace, checks and decide.) The two reads used 95,102 and 98,556 tokens, by the
     subagents' own counts; the transcript measure the drive uses wasn't run for them.
   - **12-05's and 12-12's pins first did not reach their folders.** Re-counting them for the confirmed links had
     marked their count.json records `kept`, and pair skipped those. blitz #226 fixed this: a pin now reaches such a
     folder, and a puzzle read on another key than its pin is held "read on another key: … read again" until it is
     re-read. Pair was re-run, both took their pins and the hold, and the drive listed their re-reads itself. Four
     Opus reads (readings 3 and 4 for each) cost $3.67 and 5.9M tokens by the drive's measure. 12-05 agrees on 169 of
     169 values and 12-12 on 237 of 237. Both grids are filled, the holds lifted, and both wait only on the Feature
     decision.
   - All three wrong-key puzzles are now solved on their printed keys.
4. **Scans end on 1925-12-31.** Only 12-31's key prints in January 1926, which isn't saved. (An earlier version of
   this report put 12-25 to 12-30 here too. A daily's key is the next issue's "Solution of Yesterday's Puzzle", so
   theirs are in the scans: 12-30 is paired, and the other four are grid-finder misses, kind 2.)
5. **Read: one real printing quirk.** 12-17's grid numbering skips 31. Both readers followed the print and listed a
   shape doubt, so it holds for a person.
6. **Settle: the standing heading.** Every reader wrote "Daily Cross-Word Puzzle" as Feature with no Title (the
   first look's readers split it). It waits on the proposed rules/run.json standing heading, which is left
   undecided as asked.

The settle workaround (`_settle_one` ignores `--cache`): the run used `--cache ~/Projects/xword-ocr/.cache/nyht`.
That puts xword-ocr's artifact store at `~/Projects/xword-ocr/.cache/artifacts`, the path settle reads. No blitz
code was changed.

## Does the first look's estimate hold?

The first look estimated about $1,200–1,300 and 1.7B tokens for about 520 puzzles, so about $2.40 and 3.3M tokens a
puzzle. This batch spent $32.02 and 48.1M tokens on 27 puzzles, 14 of them read twice. That is about $1.19 and 1.8M
tokens per puzzle harvested. If every puzzle had been read, it would come to about $1.95 and 2.8M tokens a puzzle
(reads average $0.77 and 1.35M tokens each, maps $0.33). **So the estimate holds, slightly high, for the dailies.**
Sunday pages (2–3 puzzles each, several grids) will cost more per page. The larger cost is not tokens but the stage
fixes above: without them about half the dailies hold.

The agent wall clock was about 1 hour of subagent time (58 agent-minutes) inside a 30-minute run. That is well under
the first look's 12 hours for 520 puzzles, pro rata.
