<!-- fie v1.0.9 -->
# The end date — how the date of the end is derived (RULES A9b, revision R14)

*Used by every memorandum's Part 3 (`### The end date`, in §4.W), every checkpoint's Part 2, every meta-checkpoint's Part 1, every revision that changes the end state, and revision R14's Part 2, which makes the first derivation. The stages, lines of effort and thresholds are in `rules/ENDDATE.toml`; the derivation as it stands is `history/END-DATE.md`, carried in the packs.*

## Why this exists

The date of the end had come to be set at one gate. From memorandum 023 to memorandum 044 the date moved six times, by two to five days each time, and every move came through the length of one fight (Xuan Loc and its road at Hung Nghia: MT03, 039, 043) or one seam in the capital's belt (035, 044). Each move was honest about its gate. What none of them did was ask what the whole war had done to the two decisions that set the shape of the end: the North's choice of when, with what and for what to attack, and the Republic's strength when it was attacked. The Politburo's October 1975 resolution and its order of 6 January 1976 have kept the calendar memorandum 023 gave them while twenty-one memoranda changed what the North had and what the South held. Pacification, the Delta, the Front's recruiting, the enemy's supply and stocks and the battles of 1972 were tested only for whether they reached a gate in 1976; where they did not, they were recorded as absorbed, and the absorbed effects were never added up. A date built that way measures the last fight, not the war.

## The rule

**The date is a sum, read from the last of four stages taken in order.** Each stage is built from the one before it, and every line of effort in the war is carried to the earliest stage its cumulative effect reaches:

1. **S1 · The balance.** Each side's fighting power entering the last campaigns, at two dates: the end of 1974 (before the spring offensive) and the end of the 1975 rains (before the offensive of 1976). Build it from the whole-war ledger and the end vectors, one line per element, each the sum of every year that feeds it:
   - *the North:* main-force strength in the South and its regeneration since 1972; the Front's southern base (guerrillas, local force, the recruits, rice, guides and porters the countryside still gives); cadre and command; stocks in the South and the throughput behind them, by month of the campaign they reach; outside aid; the calendar Hanoi sets itself;
   - *the Republic:* strength present for duty in battalion-equivalents and the general reserve; fire, fuel and rounds, made at home and given; the countryside held and the regulars that frees (the Delta above all); the government, the generals and the families; Washington's money and air power.

   Each line gives history's figure, this war's figure and the years whose effects make the difference. A line with no difference names the year and the mechanism by which the stack's effects on it washed out (regenerated, replaced, refilled), with its evidence. "Absorbed within the flows" is a finding about a total, not about the corps of 1975: say what it leaves the corps.

2. **S2 · Hanoi's decision.** When the Politburo attacks, with what and for what objective, read from the Stage 1 balance as Hanoi would read it and from its own reasons (G3). History's sequence is the starting point: the resolution of October 1974 and its plan for 1975–76, Phuoc Long as the test, the acceleration of March 1975; this war's are the decisions of 25 March 1975 (EVMT01-4), the resolution of October 1975 (EV011-3) and the order of 6 January 1976 (EVCP06-5). For each, ask whether the balance brings it forward or puts it back, enlarges or reduces the force committed, or changes the objective (the capital, or the provinces and a further season). **Decisions are made in campaigning seasons:** as a rule, a balance that defers one moves the date by about a year, not by days. The rule is a presumption about how the Politburo decides, not a law of the war: where the analyst judges that Hanoi would decide otherwise, and can defend it, A9c governs. State the threshold (T3) and the stack's distance from it. The Politburo is a mind, not a function: it may attack into a worse balance for its own reasons (the Soviet Congress, the American election, the Republic's oil year) and the derivation says so where it does.

3. **S3 · The campaigns.** Each campaign fought from the Stage 1 balance and the Stage 2 decision. Every gate (in 1975 the Highlands, I Corps and the coast; in 1976 the coast and the plateau, Xuan Loc and its road, the capital's belt and the Delta) takes its length from everything that reaches it. A difference in the balance shows at every gate where the forces it touches fight, not only at the gate where the newest provision acts: a Front with a thinner southern base guides, carries and recruits less on every axis; a held Delta frees regulars for every gate they can reach.

4. **S4 · The end.** How a broken line becomes the fall of the capital, and the fall the end: the reserve, the families and the units raised in the lost provinces, the government, whether IV Corps and the Delta can fight on, Washington's last decisions, and the rains (T1, T4).

**The order is the default.** A move of the date is made at the earliest stage the cumulative effect reaches. An effect that changes the Stage 1 balance is not turned into days at a Stage 3 gate until Stage 2 has been tested for it; where Stage 2 absorbs it, the derivation names what absorbed it (the Politburo's own calendar, Moscow's deliveries, the season) with its evidence. Where the analyst judges that an effect crosses stages the order keeps apart (a supply line that reaches a gate and Hanoi's reading of the balance at once, say), he may say so and carry it there, as a departure defended under A9c.

## The lines of effort, and the sum

Every line in `rules/ENDDATE.toml` gets one line in the block, whether or not the current work touches it: the stage its cumulative effect reaches first, what it does to the date there, and how. A line that reaches no date is `NONE`, defended: what absorbed it, at which stage, by what mechanism, from which year. NONE is a claim, as a NIL sweep line is.

The lines are then summed, and the sum is not arithmetic in days. Say how they combine:

- **compounding** — two lines that each free or cost a regiment at the same gate, or that together cross a threshold neither crosses alone (a thinner Front and a held Delta; a slower 130mm and a longer road);
- **saturating** — lines that lengthen the same fight against the same cap (the rains, the 130mm, the families behind the line);
- **substituting** — a line that does what another already did, counted once;
- **interfering** — a line whose success costs another (the hamlet file that outlived the Republic; the tubes the enemy took).

Then **the ablation:** for at least the three lines that carry the most of the date's distance from history, the date without that line, everything else standing. If one line carries the whole distance and the rest carry nothing, the date is a gate and not a sum, and the derivation says so and says why. If the rest carry something no gate shows, the date moves.

**The sum is not a lever.** A3 holds in both directions. The method requires that the sum be done, stage by stage and line by line, not that it move the date. If the whole war's effects are absorbed at Stage 2 because Hanoi's calendar is set by its own reasons, or at Stage 4 because the belt breaks from behind whatever the field holds, that is the answer, and the derivation shows it with the evidence. Nor is a departure (A9c) a lever: it is made where the analysis can defend a different answer, in either direction, and not otherwise.

## Judgment and departure (RULES A9c, R16)

The four stages, the lines and the ablation are the working. The date is the analyst's judgment of when and how the war ends, shown against that working. Most of the time the two agree, and the block's DATE is simply where the stages lead. Where they do not, the analyst writes the date he judges, and the block shows both:

- `- DERIVED · <date> · <what the four stages alone give, and from which stage>`: the date the structures produce before the judgment departs from them;
- `- DEPARTURE · <the mechanism the stages miss or mis-weight> · <the evidence> · <the case against, at full weight> · low|medium|high · <what would confirm or overturn it>`: one line for each departure, the five parts of A9c;
- `- DATE · <the judged date> · <the window and the confidence>`, the end state's, in the chapters.

The checker refuses a DATE that differs from a DERIVED date without a DEPARTURE, and a DEPARTURE without a DERIVED line. A departure may also concern the shape of the end rather than its date (who holds what when the capital falls, whether IV Corps fights on); it then carries a DERIVED line with the same date and says so.

**Gaps in the record are judged, not read as zeros.** The lines of effort are carried from what the record measures, and some of the war's effects fall where it measures nothing. Memorandum 045's §4.W names such a gap on the North's supply: the record has no figure for the North's total imports by sea and rail in any year, for what the North received against what it sent south, for what the loads carried, or for its stocks of 1975–76. A line whose cumulative effect cannot be shown in measured figures is not therefore NONE. Where the analyst judges that the effect is real (that the toll on the Trail, the barrier, the northern campaign and the sea routes together reach the North's means to stock its last campaigns further than the measured losses in transit show, or that they do not), he states the judgment as an estimate tagged `[X-…]`, with its basis and a plain confidence, carries it to the stage he judges it reaches, and defends it as a departure where it moves what the stages produce. The judgment is the analyst's; the figures beneath it still come only from the record and its sources, never from recollection (A3a, A3b).

**A departure is not carried.** Every later derivation tests each departure in `history/END-DATE.md` again, on the record as it then stands, and sustains, revises or withdraws it; the checkpoint's step 8c and the meta-checkpoint's item 9 audit them.

## The thresholds

Each threshold in `rules/ENDDATE.toml` gets a line: CROSSED, NOT CROSSED or OPEN, and the stack's distance from it in the units that decide it (weeks against the rains, the balance against the Politburo's reading, the families behind the line). A threshold within about a quarter of its distance is named in the Trajectory Log entry, so that the next work knows what would tip it.

## The block

In the work's text, one block, restated in full every time (it becomes `history/END-DATE.md` and the next work starts from it):

```
<!-- enddate -->
- S1 · <the balance at the end of 1974 and at the end of the 1975 rains, line by line, with its arithmetic>
- S2 · <Hanoi's decisions, each tested against the balance; the threshold and the distance>
- S3 · <each campaign and each gate, with its length and what makes it>
- S4 · <how the end comes, and when>
- L01 · NONE · 0 · <what absorbed it, where, from when>
- L02 · S3 · +5 days · <the mechanism>
- … one line for every line of effort …
- T1 · NOT CROSSED · <the distance and the evidence>
- … one line for every threshold …
- WITHOUT · L06 · 1976-05-20 · <why>
- … at least three …
- DERIVED · 1976-05-22 · <what the stages alone give>      (only where the judgment departs: A9c)
- DEPARTURE · <mechanism> · <evidence> · <the case against> · <confidence> · <what would confirm or overturn it>
- DATE · 1976-05-22 · <the window and the confidence>
<!-- /enddate -->
```

A stage line may run to several sentences; the block is the derivation, not a summary of it. The DATE must be the date in `history/endstate.toml` (`saigon_falls_date`); where the derivation or a defended departure moves it, edit the chapters that fight it (the amend file, or `fie.py chapters` in a review) and `history/endstate.toml` with a `[[history]]` entry, and record the reversal of the position that held the old date in a `<!-- positions -->` block. Where Saigon does not fall, write `- DATE · none · <the outcome in its own terms>`.

## Where it is done

- **A memorandum's Part 3**, in `## §4.W The whole war`, as `### The end date` after `### The trajectory`: the derivation restated with this memorandum's provision added, the stage its effect reaches, and its share in the sum. The trajectory says where the war ends; the end date shows the working.
- **A memorandum's Part 2**, in `### Against the stack`: which lines of effort the provision acts on and the earliest stage each could reach, so that Part 3 tests that stage first.
- **A checkpoint's Part 2** (step 8c): the derivation for the memoranda since the last checkpoint taken together, every stage fought again where their sum reaches it.
- **A meta-checkpoint's Part 1** (item 9): the derivation audited for a date set at one gate, for lines carried as NONE that the chapters show reached a stage, for a Stage 2 carried rather than derived, and for departures (A9c) carried rather than re-tested, or made without the five parts.
- **A revision that changes the end state**: the block, restated.
