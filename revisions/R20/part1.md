<!-- R20 part 1 -->
# R20 — Fewer, longer stories

*A revision of the rules, made on the user's instruction of 21 December 2026 and kept within version 1.0.9. It amends R19 and changes nothing in the war.*

## Why

The user, on 21 December 2026, of memorandum 054 Part 2 and its eight stories: "Good, but this overdid it. I want fewer, longer stories than that." And of that part itself: "No don't rewrite it."

## What changes, from memorandum 055

- Parts 1 and 2 each carry two or three stories of about 1,000 words or more, in place of three to six and four to eight. The stories' share of the page is as R19 set it.
- `rules/RULES.md`, `rules/VOICE.md`, `procedures/PART1.md` and `procedures/PART2.md` say so; `rules/CONFIG.toml` holds the numbers (`stories_per_part`, `story_words`).
- `scripts/fie.py`: `finish` warns when a part has more than three stories, fewer than two, or one under 900 words.

## What does not change

Memorandum 054 stands as written and is checked by the rule it was written under. Everything else in R19 stands.
