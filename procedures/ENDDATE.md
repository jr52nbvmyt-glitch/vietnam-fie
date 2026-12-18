<!-- fie v1.0.9 -->
# The end — how the trajectory and the date of the end are judged (RULES A9b, A9c, revision R17)

*Used by every memorandum's Part 3 (`### The end date`, in §4.W), every checkpoint's Part 2, every meta-checkpoint's Part 1 and every revision that changes the end state. The trajectory as it stands is `history/END-DATE.md`, carried in the packs. `rules/ENDDATE.toml` lists the strands of the war the synthesis must have looked at; it is a reminder, not a form.*

## Why this changed

From memorandum 023 to MT05 the date of the end was moved a few days at a time, and nearly every move came through one fight: the length of Xuan Loc and its road, or one seam in the capital's belt. Revision R14 tried to cure that with a four-stage derivation (the balance, Hanoi's decision, the campaigns, the end), twelve lines of effort each carried to a stage, four thresholds and three ablations. It made the adding-up visible, and it made the method rigid: every effect had to be placed at a stage, priced as days at a gate or written off as absorbed, and the derivation went on circling the same gates (MT05 placed three more days at Xuan Loc). The user's instruction of 18 December 2026 retires it: the trajectory is to be synthesised as a whole from the provisions and the analyst's best estimates, unfolding in time, and not built from rigid variables or gates.

## The method

**Write the war forward in time.** Start where the provisions start and carry the war season by season to its end. At each turn, ask what each side now has, what it now believes, and what it therefore does; and let each decision change what comes after. The record's chapters are the war as fought so far, and the trajectory reads them; where the synthesis finds the course would run differently from what the chapters fight, the chapters are changed (E4).

**Judge the whole, not the parts.** The question is not what each provision adds at the place it acts, but what the war as a whole now is: whether the Republic is the kind of state, with the kind of army, means, countryside and ally, that the enemy can break, and when and how; whether Hanoi, with what it now has and what it now sees, attacks, waits or settles; whether Washington and the patrons hold or let go. Effects compound, saturate, substitute for one another and work against one another, and the synthesis says how they combine in the war, in words, not by adding days.

**No hinge by default.** No fight, gate, variable or line of effort is assumed to be where the war turns. Where one battle, one decision or one fault line does decide the end, the trajectory says so and why, from the whole; where none does, the end is set by the weight and momentum of the whole and the calendar it runs against. An effect is never converted into a count of days at one place and added to the last date.

**Use best estimates.** Where the record holds a figure, use it. Where it holds none, judge it: an estimate tagged `[X-…]` with its basis and a plain confidence (A12b, A13a). A gap in the record's figures is not a finding of no effect (DIRR16-2). Nothing is taken from recollection (A3a, A3b).

**Write it afresh.** `history/END-DATE.md` is the last judgment, read as such, not a base to adjust. Each restatement judges the war again on the record as it then stands; a date that holds needs its reasons as much as one that moves (A9c).

**The judgment is not a lever.** A3 holds in both directions. The method asks for an honest synthesis, not a later or an earlier date; a modest effect is modest and a transformation is stated at full weight.

## The block

In the work's text, one block, restated in full every time (it becomes `history/END-DATE.md` and the next work reads it):

```
<!-- enddate -->
- ARC · <span of time> · <the war in that span: what each side has and believes, what it decides, what happens, and what it leaves for the next>
- ARC · …                       (at least three, in time order, from where the provisions begin to the end; as many as the war needs)
- CARRIES · <what carries the war away from history, judged whole: the few things that matter most, and how they combine>
- HOLDS · <what holds the war to history, at full weight: the strongest case against the judged course>
- RANGE · <the plausible ends, from earliest to latest and better to worse, with rough odds, and what would move the war toward each>
- DATE · 1976-05-25 · <the window and the confidence>
<!-- /enddate -->
```

An ARC line may run to several paragraphs' worth of sentences; the arc is the trajectory, not a summary of it. CARRIES and HOLDS may each be more than one line. The DATE must be the date in `history/endstate.toml` (`saigon_falls_date`); where the judgment moves it, edit the chapters that fight it (the amend file, or `fie.py chapters` in a review) and `history/endstate.toml` with a `[[history]]` entry, and record the reversal of the position that held the old date in a `<!-- positions -->` block. Where Saigon does not fall, write `- DATE · none · <the outcome in its own terms>`.

## Where it is done

- **A memorandum's Part 3**, in `## §4.W The whole war`, as `### The end date` after `### The trajectory`: the trajectory written again with this provision in the war, and what the provision changes in its course, wherever it shows. `### The trajectory` says where the war ends and why; the block carries the arc.
- **A memorandum's Part 2**, in `### Against the stack`: where in the course of the war the provision could show (which years, which decisions, which fault lines), so that Part 3 looks there first, without presuming it shows only there.
- **A checkpoint's Part 2** (step 8c): the trajectory written again for the memoranda since the last checkpoint taken together.
- **A meta-checkpoint's Part 1** (item 9): the trajectory audited for a date anchored to one fight, for effects counted as days rather than weighed in the course, for a judgment carried rather than made again, and for a record gap read as no effect; restated where the audit changes it.
- **A revision that changes the end state**: the block, restated.
