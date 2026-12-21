<!-- R19 part 1 -->
# R19 — Provisions are stories, the war is the analysis

*A revision of the rules, made on the user's instruction of 21 December 2026 and kept within version 1.0.9. It changes nothing in the war.*

## Why

The user, on 21 December 2026: "I am doing this for my reading enjoyment more than anything. For the parts 1 and 2 of the provisions, I want information illustrated through stories and things that grab my attention. The 'war' narrative that you generate is where we really need the analytical capability to judge what the war trajectory is. I guess what I'm getting at is that I want the provisions themselves to worry less about that because that's what the war trajectory is for."

R18 had already moved the course of the war out of the memoranda, but Part 2 still carried its old weight: every channel argued at length, every push summed against the stack in prose, every earlier provision accounted for.

## What changes

- `rules/RULES.md`: a new section, R19, after R18. Stories lead; true and imagined ones are told apart; the trajectory is left to the WAR run; what is relaxed is named.
- `procedures/PART2.md`: a new section on what Part 2 is now. Four to eight stories take at least three-fifths of the words, one of them from the enemy's side; compact working notes follow. The old standard stays below it as reference.
- `procedures/PART1.md`: three to six stories before a compact dossier.
- `procedures/WAR.md`: the analytical weight is stated to be there, and an imagined scene in a memorandum is neither an event nor evidence.
- `rules/VOICE.md`: how a story is told. `procedures/BOOTSTRAP.md`, `schema/FORMATS.md`, `README.md` and the two templates follow.
- `rules/CONFIG.toml`: `stories_per_part` and `story_share`.
- `scripts/fie.py`: `finish` refuses a Part 2 (from memorandum 054) or a Part 1 (from 055) without `## The stories`, warns when the stories are too few or too small a share, accepts a channel of one or two sentences, and no longer asks these parts for a count of designations.

## What the preference met, and how it was settled

Two things a WAR run depends on pull against it. The first is material: the manifest's pushes, the specifications, what a provision cannot do, the findings and the war brief. They are kept, in short form, after the stories, so a reader can stop where the stories stop. The second is the checker, which required the analytical headings. The headings stay, because the cards and packs are built from them, but what goes under them may now be a sentence.

There is a cost. A finding of two sentences gives the next WAR run less to start from than a finding of two paragraphs, so the run must do more of the weighing itself. That is what the user asked for, and `procedures/WAR.md` now says it.

## What does not change

No chapter, register, study, memorandum or war document is touched. Memorandum 054 Part 1, finished before this revision, stands as written. WAR runs and checkpoints keep their full standard.
