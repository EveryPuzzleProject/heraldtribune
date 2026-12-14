# The New York Tribune and Herald Tribune crosswords, 1923–1925

The New York Tribune printed a crossword in its Sunday magazine from at least December 16,
1923. In March 1924 the Tribune merged with the New York Herald, and the Herald's puzzle
department came with it: from March 30, 1924 the Sunday page was a full page of reader-made
puzzles, and from November 10, 1924 the Herald Tribune ran a crossword every day. This is the
Every Puzzle Project's record of the first two years, to December 31, 1925.
Part of the [Every Puzzle Project](https://github.com/EveryPuzzleProject).

The pages were found and shared by Ben Zimmer, from ProQuest Historical Newspapers.

## The run

468 pages are saved, 463 issues. `puzzles.tsv` has one row per page: the date, which paper,
the section (Sunday magazine, daily, or the Sunday radio section), the page, the image's file
name in the scans repo, and, for the pages read so far, the heading, the credit and notes.

- **The Tribune's Sunday puzzle, 1923-12-16 to 1924-03-23.** "A Cross-Word Puzzle", page 16
  of the Sunday magazine, marked "Copyright, Bell Syndicate", with last week's solution on the
  page. The first Sunday under the Herald Tribune masthead (March 23) is still the Bell
  Syndicate's puzzle.
- **"The Weekly Meeting of the Puzzle Makers", from 1924-03-30.** A full page in the Sunday
  magazine: one or two crosswords with the makers' names, and word squares, acrostics,
  cryptograms, enigmas and other word puzzles sent in by readers, with last week's solutions.
  The first one says: "Readers of the Herald's puzzle department will find here the beginnings
  of the same feature in the new Herald Tribune. It will be under the same editorship." By
  November 1924 the page is "The Weekly Meet of the Puzzle Makers", "conducted by Albert
  Buranelli"; in 1925 it is "Meeting Place of the Puzzle Makers".
- **The daily puzzle, from 1924-11-10.** "Daily Cross-Word Puzzle", every day of the week,
  with a maker's name. The first: "To-day's puzzle—the first of a daily series—was contributed
  by Mr. Howard Elcey, who is one of the regular contributors to the 'Weekly Meet of the Puzzle
  Makers.'" It starts on the radio page; by mid-1925 it is in the classified pages. The day's
  page carries the solution to yesterday's puzzle.
- **Other pages.** Two radio-section pages (1924-11-30, 1924-12-07) carry "A Radio Cross-Word
  Puzzle", made for the Herald Tribune Radio Magazine, with readers invited to send more.
  1924-12-07 also has a Sunday magazine page of solutions only. Two weekdays (1925-01-09,
  1925-01-15) have two pages each; which holds what has not been looked at.

## What isn't known

- **When the Tribune's puzzle began.** These pages start on 1923-12-16. Whether the Tribune
  printed the Bell Syndicate's puzzle before that has not been checked.
- **The Herald's puzzle department before the merger.** The box of March 30, 1924 says the
  New York Herald had one. Its pages are not here.
- **Who made each puzzle.** Most pages carry a maker's name; only the ten pages read so far
  have them in `puzzles.tsv`.
- **The two missing days.** No page for 1925-04-22 or 1925-07-31 (see `wanted.tsv`).

## Status (2026-12-01)

The pages are saved and indexed by date, section and page. Ten pages were looked at to
describe the run; the headings, credits and notes on those rows were read by Claude from the
scans (some from reduced images) and were not checked a second time. The other rows are
empty there until the harvest reads them.

The next step is the OCR harvest ([xword-ocr](https://github.com/EveryPuzzleProject/xword-ocr)),
then review on the [review site](https://blitz.xwordapp.com/review/). Clues and answers are
not typed in here; puzzle content comes from that pipeline, so nothing typed by hand gets in
silently. Things the harvest will meet: Sunday pages with two crosswords and many other word
puzzles on one page; the daily's solution printed under the next day's puzzle; the Radio
Magazine puzzles.

**2026-12-14: first look.** A sample of 13 issues went through the harvest with xword-ocr
1.1.0, and two daily puzzles through two blind readings. The draft rules are in `rules/`
(`harvest.json`, `issues.tsv`, `run.json`). They are not final: the publication id `nyht` is
provisional, and the 14 New York Tribune Sundays need one issue-key pattern in
heraldtribune-scans before the harvest reaches them. The grid finder found the grids on every
sample page. The blacks need `grid.shaded_blocks` on: the paper prints its blocks as
starbursts, hatching or stippling. The cost: false blocks on some grids, in every era,
from heavy numerals and merged grids; most solid-black grids are unaffected. Some grids have irregular outlines, and some Sunday pages
print two grids side by side, which the finder merges into one. The Bell Syndicate puzzles
label each clue by two square numbers ("1-12"), as the New York World's did.

## Images

Page images don't go in this repo. They live in the private twin `heraldtribune-scans`: they
came from ProQuest, a subscription database, so they are kept private although the pages are
out of copyright in the US.

## How you can help

If you know when the Tribune's crossword began, have the New York Herald's puzzle pages from
before March 1924, or have the pages for April 22 or July 31, 1925, please open an issue.
