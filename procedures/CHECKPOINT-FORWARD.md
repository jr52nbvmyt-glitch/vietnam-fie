<!-- fie v1.0.9 -->
# CHECKPOINT under R18 — the audit of the war written forward

*Printed by `fie.py boot checkpoint` while `war_method = "FORWARD"`; `procedures/CHECKPOINT.md` holds the method for `"CHAPTERS"`. Approved by the user on 20 December 2026 and first run at CP10. Provisional, as R18 is.*

Under R18 the war lives in one document, the war of record (`history/war.toml` names it), and memoranda end at Part 2 with a war brief. The checkpoint keeps its purpose, to calibrate the analysis against the war it describes, and its shape: a WAR run, then two audit parts, one thread each. **The audit never edits a finished WAR document.** Where it finds the war wrong, it records the fault and its correction for the next WAR run, and says plainly whether the fault is large enough to call that run now.

## Trigger and shape

**Trigger:** `CHECKPOINT`, due every `checkpoint_every` (10) complete memoranda. Under FORWARD a memorandum is complete at Part 2. No new provision is introduced.

**Three threads, in order, each on `CONTINUE`:**

| Thread | Work | Output |
|---|---|---|
| 0 | A WAR run with every provision (`procedures/WAR.md`) | `war/Wnn/WAR.md`, the new war of record |
| 1 | Part 1, the audit of the war of record | `reviews/CPnn/part1.md` |
| 2 | Part 2, the record brought into line, and the limits | `reviews/CPnn/part2.md`; `history/endstate.toml`; the registers; studies flagged |

Thread 0 opens with `fie.py war --init` and finishes with `fie.py war Wnn --finish --push`; the audit opens on the next `CONTINUE` with `fie.py review CPnn --init`.

---

## Part 1 — The audit of the war of record

*Out of the COMUSMACV voice for the findings, back into it only for the experience passages (step 7). The standard is the one every WAR run is set in `procedures/WAR.md`: every provision, every year, causes only backwards, honesty rules intact.*

1. **Open and read.** `fie.py review CPnn --init`, then `fie.py pack CPnn`. The pack holds: the war of record's path and its event and phase list; the war brief of every memorandum since the last checkpoint and the cards of all of them; the provision index; errata, vetoed free-play events and the user's standing rulings; settled positions and directives; the gap register; the studies table. Then read the war of record **whole**, once, end to end.

2. **Provisions: present, and present enough.** For every provision in the index, does the war use it where its card says it can act, from its arrival date, at its real specifications? A provision that is only named, or named in 1964 and then forgotten in the years it should bite, is a finding. Check the user's standing rulings explicitly in this step:
   - every provision is sustained from CONUS at a reasonable rate (production and shipping times apply; equipment handed to South Vietnam is not covered);
   - provided units (160th SOAR, DEVGRU and the like) keep their own equipment when other equipment is replaced;
   - the constraint switches as CONFIG sets them, including the full terms of `bombing_north = "SUSPENDED"` (no halt of November 1968, restrikes, the Chinese buffer, Haiphong's port struck once);
   - no vetoed free-play event, or its consequences, reappears.

3. **Facts.** Every figure the war takes from the record keeps its source and matches its card or memo (A3a, A3b). Every event marked `[H]` is history's as history gives it: spot-check the load-bearing ones (dates, units, figures that a phase turns on) against sources found in this thread, and list what was checked. A wrong fact the war then reasons from is a finding, with its consequences traced forward.

4. **Causes.** Walk the war forward phase by phase and test each hand-off against the phase that follows it:
   - does each decisive event follow from what the war had produced by then, with both sides' forces as they then stood;
   - is any enemy capability restored without a cause (losses forgotten, a supply line reopened by assertion), or any of ours;
   - does history happen anywhere only because it happened, with no reason given that the war as it stood would still produce it;
   - are effects counted twice (the same lives, tons or cadres credited to two provisions or two years);
   - does the enemy decide things for its own reasons (G3), and is each free-play event plausible, consequential and marked as such (G4).

5. **Settled positions and directives (E3).** A WAR run is written without reading the end state, so it may contradict positions taken earlier, above all positions taken under the chapters. For each settled position the war of record contradicts, decide: the war's reasoning is sound and the position is reversed (a `REVCPnn-k` line naming it), or the position is right and the war is at fault (a finding). Silent contradiction is not an outcome.

6. **Depth and reach.** Words per year, phase by phase, against the median (C3). Whether the war stops where it should; where the war of record ends with the war still running, say whether the audit thinks the next run should carry it further, and why.

7. **Experience of the war.** Four to six short passages, dated and located, from positions the war of record rarely occupies (an RF/PF platoon leader, a hamlet chief, a VC district cadre, a PAVN porter, a district advisor, a Saigon ministry official). Each tests one claim the war makes: is the change visible from where this person stands? Where it is not, say what that means for the claim.

8. **Findings.** Every finding is numbered and given one disposition, in a `<!-- findings -->` block, one line each:
   `- **F-n** · ERRATUM | NEXT-RUN | REV | REAFFIRM · <event IDs> · <what is wrong, and what the war should have done>`
   - **ERRATUM**: a fact, specification or standing ruling the war got wrong. Filed as an erratum against the WAR run (`errata/Enn.md`); the next run must honour it.
   - **NEXT-RUN**: a reasoning fault (a cause missing, a provision under-used, an effect counted twice). Becomes a directive the next WAR run reads (`DIRCPnn-k`).
   - **REV**: the war is right and a settled position is reversed (step 5).
   - **REAFFIRM**: examined and found sound, with the reason.

   Part 1 closes with a one-paragraph verdict: whether the findings, taken together, move the war materially. If they do, it says so and Part 2 advises a fresh WAR run before the next memorandum.

   **Errata.** For each ERRATUM finding write `errata/Enn.md` in the format of `procedures/REVISIONS.md`, with `memos:` naming the WAR run (e.g. `memos: W03`) and `location:` its event IDs.

8a. **Close Part 1.** Commit and push it (`git add -A && git commit && git push origin main`); `review --finish` runs once, at the end of Part 2. Send `reviews/CPnn/part1.md`.

---

## Part 2 — The record brought into line, and the limits

*A fresh thread: read your Part 1 and the pack, not the war again unless a step needs a passage (`fie.py grep`).*

9. **The end state, from the war of record.** `history/endstate.toml` is set from the war of record as the audit leaves it, not carried from the chapter era. Under R18 the war names its own end, or says it has not ended, and places itself on the ladder (G5). This step:
   - restates the war's outcome in its own terms, with any correction Part 1 made to it;
   - tests the rung against `rules/RUNGS.toml` in a `<!-- rungtest -->` block, condition by condition; where the judged rung differs from the tested one, a `JUDGED` line with A9c's five parts;
   - writes `endstate.toml`: the rung, the summary, `saigon_falls = "open"` and an empty `saigon_falls_date` where the war of record has not ended, and a `[[history]]` entry `by = "CPnn"` that names the war of record and says what changed and why.

   **`history/END-DATE.md` is retired while FORWARD holds.** The trajectory block it was written from (A9b, R17) is no longer written. On this checkpoint's finish the script replaces its text with a short notice: retired under R18; the war's course and end, as far as it reaches, are in the war of record; the end state is in `endstate.toml`; the R17 text is in the repository's history. Nothing is re-created from a summary.

10. **The whole war, swept.** In a `<!-- sweep -->` block, one line per category of `rules/WHOLEWAR.toml`, `- <category id> · CARRIED | MISSING · <where and in which years, or what is missing>`: where the war of record carries that effect and in which years, or `MISSING`, which then becomes a NEXT-RUN directive in step 15. The `<!-- wholewar -->` ledger is not restated: the ledger summed memoranda's increments against the chapters, and under R18 the war is not built from increments. `history/WHOLE-WAR.md` stays as the earlier record.

11. **Studies.** Studies written against the chapters, or against an earlier WAR run, describe a war that is no longer the record. For each, with its since-entries and open questions: fold where the war of record and the study agree closely enough that folding is editing; otherwise set `rerun = true` with a reason that names the war of record, so that `status` advises a fresh STUDY. Each question is answered `RESOLVED` or `STANDS`.

12. **Limiting factors.** The binding constraint on each line of effort in the war of record as it stands at its last hand-off, ranked by how directly it blocks the next rung.

13. **Gap register review.** Every gap: its status in the war of record, what moved it, what would close it. Updated lines in a `<!-- gaps -->` block.

14. **The bill and the menu.** What the force still lacks at the war's last hand-off, ranked. Then five to eight real, 2026-era provisions that would bite hardest on the top items, in a `<!-- menu -->` block, one line each, as before (`build/MENU.md`).

15. **Registers.** New settled positions in a `<!-- positions -->` block; directives for memoranda and for the next WAR run in a `<!-- directives -->` block (`DIRCPnn-k`, each NEXT-RUN finding becoming one).

16. **Finish.** If Part 1's verdict advises a fresh WAR run, Part 2 carries the line `<!-- war-run-advised -->` and `fie.py status` reports it until the next run. `fie.py review CPnn --finish --push`. Send the two reading copies and any erratum filed; close with the next memorandum number, whether a fresh WAR run is advised now, and which studies are advised for re-run.

**Retired while FORWARD holds:** the rotating phase coherence review and staged chapter fixes; the interaction sweep by variable ledger (its question, how provisions work together, is now step 2 and step 4 against the war itself); the causal chains of Part 3; end vectors judged in units; the whole-war ledger block; the `<!-- enddate -->` trajectory; phase redraw (a WAR run names its own phases).
