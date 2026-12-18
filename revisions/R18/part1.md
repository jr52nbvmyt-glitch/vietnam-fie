<!-- R18 part 1 -->
# R18 — The war, written forward (provisional)

*A revision of the rules, made on the user's instruction of 18 December 2026 and kept within version 1.0.9. It is provisional: the user has said he will keep altering it. It changes nothing in the war yet; the first WAR run (W01) writes the war under it.*

## Why

The user's instructions, given over the evening of 18 December 2026, were these. R17 had retired the gates for the end date, but the history was still the historical war patched by each provision: "We need a new system for generating the war history that generates the history as a series of events that are dependent on previous events. Like starting from 1965 seeing what happens and then 1966's events are shaped by those of 1965 and so on. I am less concerned with an exact end date, and frankly the end altogether, than the history." He asked for broad phases or one continuous series of events rather than fixed periods, one best-estimate path, and the whole war written again. Shown a trial of 1964–65 written forward (kept in the project's files, outside the record), he liked the style and asked for "the whole war in one thread and one document", for Because lines that "take an all encompassing look and take into account the interactions between provisions, other provisions, and contemporary forces", and for the war to be written "with all of the provisions all the time, not just the ones since the last checkpoint". He agreed that Part 3 be dropped from the provision threads, warning that a provision's own account of where it reaches "will fail to see the full extent".

## What changes

- `rules/RULES.md`: a new section, R18, at the head of the rules, overriding what it names.
- `procedures/WAR.md`: new — how the war is written forward, whole, with every provision, in one thread and one document; and the war brief that closes Part 2.
- `procedures/BOOTSTRAP.md`: the `WAR` command.
- `rules/CONFIG.toml`: `war_method = "FORWARD"`; setting it to `"CHAPTERS"` restores the method of R17 and before.
- `scripts/fie.py`: `war --init` and `war Wnn --finish`; `boot war`; a memorandum ends at Part 2 while FORWARD holds; `status` reports the war of record and every pending provision; the work token `Wnn`.

## What does not change

Nothing in `history/chapters/`, the registers, the studies or the memoranda is touched. The chapters stay as the earlier record and a source of fact. Going back costs one setting.
