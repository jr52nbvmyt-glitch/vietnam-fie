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

2. **S2 · Hanoi's decision.** When the Politburo attacks, with what and for what objective, read from the Stage 1 balance as Hanoi would read it and from its own reasons (G3). History's sequence is the starting point: the resolution of October 1974 and its plan for 1975–76, Phuoc Long as the test, the acceleration of March 1975; this war's are the decisions of 25 March 1975 (EVMT01-4), the resolution of October 1975 (EV011-3) and the order of 6 January 1976 (EVCP06-5). For each, ask whether the balance brings it forward or puts it back, enlarges or reduces the force committed, or changes the objective (the capital, or the provinces and a further season). **Decisions are made in campaigning seasons:** a balance that defers one moves the date by about a year, not by days. State the threshold (T3) and the stack's distance from it. The Politburo is a mind, not a function: it may attack into a worse balance for its own reasons (the Soviet Congress, the American election, the Republic's oil year) and the derivation says so where it does.

3. **S3 · The campaigns.** Each campaign fought from the Stage 1 balance and the Stage 2 decision. Every gate (in 1975 the Highlands, I Corps and the coast; in 1976 the coast and the plateau, Xuan Loc and its road, the capital's belt and the Delta) takes its length from everything that reaches it. A difference in the balance shows at every gate where the forces it touches fight, not only at the gate where the newest provision acts: a Front with a thinner southern base guides, carries and recruits less on every axis; a held Delta frees regulars for every gate they can reach.

4. **S4 · The end.** How a broken line becomes the fall of the capital, and the fall the end: the reserve, the families and the units raised in the lost provinces, the government, whether IV Corps and the Delta can fight on, Washington's last decisions, and the rains (T1, T4).

**The order is binding.** A move of the date is made at the earliest stage the cumulative effect reaches. An effect that changes the Stage 1 balance is not turned into days at a Stage 3 gate until Stage 2 has been tested for it; where Stage 2 absorbs it, the derivation names what absorbed it (the Politburo's own calendar, Moscow's deliveries, the season) with its evidence.

## The lines of effort, and the sum

Every line in `rules/ENDDATE.toml` gets one line in the block, whether or not the current work touches it: the stage its cumulative effect reaches first, what it does to the date there, and how. A line that reaches no date is `NONE`, defended: what absorbed it, at which stage, by what mechanism, from which year. NONE is a claim, as a NIL sweep line is.

The lines are then summed, and the sum is not arithmetic in days. Say how they combine:

- **compounding** — two lines that each free or cost a regiment at the same gate, or that together cross a threshold neither crosses alone (a thinner Front and a held Delta; a slower 130mm and a longer road);
- **saturating** — lines that lengthen the same fight against the same cap (the rains, the 130mm, the families behind the line);
- **substituting** — a line that does what another already did, counted once;
- **interfering** — a line whose success costs another (the hamlet file that outlived the Republic; the tubes the enemy took).

Then **the ablation:** for at least the three lines that carry the most of the date's distance from history, the date without that line, everything else standing. If one line carries the whole distance and the rest carry nothing, the date is a gate and not a sum, and the derivation says so and says why. If the rest carry something no gate shows, the date moves.

**The sum is not a lever.** A3 holds in both directions. The method requires that the sum be done, stage by stage and line by line, not that it move the date. If the whole war's effects are absorbed at Stage 2 because Hanoi's calendar is set by its own reasons, or at Stage 4 because the belt breaks from behind whatever the field holds, that is the answer, and the derivation shows it with the evidence.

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
- DATE · 1976-05-22 · <the window and the confidence>
<!-- /enddate -->
```

A stage line may run to several sentences; the block is the derivation, not a summary of it. The DATE must be the date in `history/endstate.toml` (`saigon_falls_date`); where the derivation moves it, edit the chapters that fight it (the amend file, or `fie.py chapters` in a review) and `history/endstate.toml` with a `[[history]]` entry, and record the reversal of the position that held the old date in a `<!-- positions -->` block. Where Saigon does not fall, write `- DATE · none · <the outcome in its own terms>`.

## Where it is done

- **A memorandum's Part 3**, in `## §4.W The whole war`, as `### The end date` after `### The trajectory`: the derivation restated with this memorandum's provision added, the stage its effect reaches, and its share in the sum. The trajectory says where the war ends; the end date shows the working.
- **A memorandum's Part 2**, in `### Against the stack`: which lines of effort the provision acts on and the earliest stage each could reach, so that Part 3 tests that stage first.
- **A checkpoint's Part 2** (step 8c): the derivation for the memoranda since the last checkpoint taken together, every stage fought again where their sum reaches it.
- **A meta-checkpoint's Part 1** (item 9): the derivation audited for a date set at one gate, for lines carried as NONE that the chapters show reached a stage, and for a Stage 2 carried rather than derived.
- **A revision that changes the end state**: the block, restated.
