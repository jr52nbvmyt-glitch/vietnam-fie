<!-- fie v1.0.9 -->
# WAR — the war, written forward (R18, provisional)

**Trigger:** `WAR`, sent whenever the user wants the history brought up to date, and at every checkpoint before its audit. One thread, one document. This procedure carries the authority of `rules/RULES.md` and is provisional: the user is still shaping it (revision R18).
**Output:** `war/Wnn/WAR.md`, the whole war in one document. On a clean finish it becomes the war of record (`history/war.toml`).

## What a WAR run is

The war is written fresh, from the campaign's opening, forward in time, **with every provision in the index, every time**, not only those added since the last run. Ninety-nine of the first 106 provisions arrive on 1 January 1964, so there is no untouched history to carry: the whole war is touched, and the whole war is written. A provision that is *pending* is only one the current document was not yet written with; the next run writes the war again with all of them.

Earlier WAR documents, the chapters in `history/chapters/`, the memoranda and their cards, the studies and history's own record are **sources of fact**: what each provision is and can do, the figures the record has judged, what happened historically. None of them is a skeleton. An earlier document is an earlier judgment, read as such and not adjusted.

**The analytical weight is here (R19).** Provision threads are written to be enjoyed, and leave the judgment of the war to this run. A memorandum from 054 on gives the run its specifications, its limits, its pushes, short findings and a war brief; it does not argue what the provision does to the war. The run does that arguing itself, for every provision and for all of them together, and does not take a short finding as a finished judgment. The stories in Parts 1 and 2 are illustrations: an imagined scene there is not an event, binds nothing here and is never evidence. The run may tell the same moment differently or not at all.

## How it is written

1. **Open.** `python3 scripts/fie.py war --init` (it opens `war/Wnn/` with the list of every provision). Read `build/INDEX.md` whole, the cards (`build/cards/`) of the provisions whose details you need, Part 2 of every memorandum since the last run (its `## War brief`), the latest WAR document, and the chapters' and studies' passages you need for facts (`fie.py grep`). The war briefs are **starting hints only**: a brief names where its author thought the provision reached, and the reach is always wider. The run weighs every provision against the whole war and never relies on a brief's list.
2. **Start from the situation on the campaign's opening date**: history's war on that day, and everything the provisions put in place from it.
3. **Write one continuous series of events, in broad phases.** No fixed calendar periods. A phase ends where the war changes character and is named after the fact (`## Phase N — title (dates)`). Events are headed `### Wnn-k · date · title`, numbered in order.
4. **Reason through every event's causes, and write them into the narrative only where they read naturally** (the user, 18 December 2026: no visible Because lines). The reasoning looks at the whole picture and only backwards: how each provision works with or against the others (they compound, saturate, undo or duplicate one another), how both sides' contemporary forces shape the result, and what each actor then knows and believes. One provision at a time is the failure this rule exists to prevent.
5. **A historical event happens only if the war as it then stands would still produce it**, and the text says why. Where it would not, something else happens, and it is followed forward. Each side decides with what it has and what it believes at the time; the enemy, Saigon, Washington, Moscow, Beijing and Phnom Penh take decisions of their own (G3, G4).
6. **Each phase closes with `### The hand-off`**: the forces; what each side believes and intends; what still holds the war to history; the open threads. The next phase is written from the hand-off.
7. **No gates, no end vectors, no fixed end date.** The war is written as far as it goes. Where it ends, the end is named in its own terms and placed on the A9 ladder; where it has not ended, the last hand-off says so.
8. **Every provision appears in the document** at least where it first acts; the checker refuses a document that never names one.
9. **Every year gets comparable depth (C3; the user, 18 December 2026).** A year of 1975 is written with the grain of a year of 1965; the checker warns when a phase's words a year fall well below the median. Write the document in several large appends, a phase or two at a time.
11. **No anchoring.** Do not read `history/endstate.toml`, `history/END-DATE.md`, or the conclusions of an earlier WAR document or chapter, before the war you are writing has reached that point by its own reasoning. Earlier records are opened for facts about what a provision is and does, and for history's own events; never for where the war went. If the war arrives where an earlier record did, that must come from this run's reasoning, and the run says so.
10. **Honesty rules hold** (A3, A3a, A3b, A12b, A13): figures from the record keep their tags; history's carry `[H]`; the run's own judgments carry `[X-Wnn]` with their basis, and a large judgment states the case against at full weight.

## Finish

`python3 scripts/fie.py war Wnn --finish --push`. It checks the order of events, the pacing by year, that every phase ends with a hand-off, that every provision is named, and the tags. Send the user `war/Wnn/WAR.md`.

## The war brief (end of every memorandum's Part 2, R18)

While `war_method = "FORWARD"`, a memorandum ends at Part 2, and Part 2 closes with `## War brief`: when the provision arrives; what it changes; which provisions and forces, on both sides, it works with or against; how the enemy is likely to read and answer it; and where in the war its author expects it to reach. A starting hint for the next WAR run, never a limit on it.
