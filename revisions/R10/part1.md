<!-- R10 part 1 -->
# R10 — The whole war, every time (v1.0.9)

*A revision of the method, made on the user's rulings of 4 December 2026 and kept within version 1.0.9. It changes what every later memorandum, checkpoint and meta-checkpoint must do. No event is created, altered or cancelled, no end vector moves, no settled position is reversed, and the end state in `history/endstate.toml` is unchanged.*

## Why

The user's rulings, after erratum E09 and revision R09:

> We need to ensure that this doesn't happen again and that we are continually evaluating the overall, cumulative trajectory, not just piecing together a set of vignettes and variables.

> I mean, just basically do what you do now but taking into account the whole war, interactions, cumulative effects, etc.

**The record has judged its provisions one at a time and patched the gap one directive at a time.** Each memorandum does its own provision thoroughly: a dossier, ten channels, a chronicle of the phases it changes, a rung call. What no memorandum was required to do, in one place and every time, is add the provision to everything already in theater and ask what the whole war now looks like. The record noticed this repeatedly and each time issued a directive for the piece it had just found missing. DIRMT01-2 asked for running sums; DIRMT01-5 asked that provisions working through the same mechanism be judged together. CP06's DIRCP06-1 then let six memoranda (025–030) each report that its provision alone did not move the date of the fall, and none added them up, until MT03 fought 1976 again with the whole stack and the fall moved from 3 to 7 May 1976 (MT03 M-1, M-8). DIRMT03-1 fixed that for Phase VII only. MT03 Part 2 then built the first war-long ledger, and DIRMT03-6 fixed it at five lines; the user's questions showed it had left out nine (the leadership lost with the senior cadre, the opening strike, the men and tons held in Laos and on the Cambodian route, the Front's lost recruits, the men taken alive, the other allies and the civilians across the borders, the American wounded and prisoners, the Republic's amputees, and the leaked antimalarial), which E09 recorded and R09 added (DIRR09-1).

The pattern is the failure. A directive names what was missed last time; nothing makes the analysis look for what will be missed next time. The cure is not another directive for another line but a standing place in every memorandum where the whole war is judged, a fixed list of what "the whole war" includes so that each category is looked at every time, and a check that refuses the part when either is missing.

## What changes

| File | Change |
|---|---|
| `rules/RULES.md` | A new rule, **A9a — The whole war, every time.** A memorandum does what it does now for its own provision, and then judges the war whole, in four steps: *the stack* (the decisive events and the critical path to the end state judged against everything in theater together, and the chapters changed where the sum moves one), *interactions* (what the provision and the earlier ones do together, followed to the end of the war, with the same result never claimed twice), *the ledger* (the whole-war ledger restated in full with this memorandum's increments by year, and swept against every effect category), and *the trajectory* (where the war ends, derived from the whole and not carried, and the course across recent memoranda). |
| `rules/WHOLEWAR.toml` | New. The sixteen effect categories every sweep covers, W01–W16: the enemy's permanent losses; his men taken alive, rallied or deserted; his leadership and cadre quality; his manpower draw and regeneration; his logistics, sanctuary and interdiction; his decisions, learning and timing; the outside powers; American lives, wounded and prisoners; South Vietnamese military lives and strength; the other allies; civilians on every side of every border; the countryside and its economy; the Republic as a state; the American clock; early effects carried forward; and leaks, gifts to the enemy and double counting. Each category names what was missed before (the E09 lines among them), so that it is looked for every time. |
| `procedures/PART2.md` | A new required heading in §2 Part A, **`### Against the stack`**: for each variable the provision pushes, the sum of every earlier provision's push from the variable ledgers in the pack, where this provision lands on it (compounding, saturating, substituting, interfering), and the decisive events the stack could now reach. Its sums and events go in a `card:stack` block, which carries into Part 3 on the card. |
| `procedures/PART3.md` | A new required section, **`## §4.W The whole war`**, between §4.H and §4.N, with `### The stack`, `### Interactions`, `### The ledger` (holding a `wholewar` block, the ledger restated in full, and a `sweep` block, one line per category) and `### The trajectory`. The stack test is decided before the amend file is written, so that an event the stack moves is changed in the chapter. §4.N makes its rung call from §4.W. |
| `procedures/CHECKPOINT.md` | A new step **8b — The whole war**: the memoranda since the last checkpoint taken together, every decisive event in the phases they touched fought again with the whole stack, the ledger restated and reconciled across them (the same life, ton or cadre counted once), and every category swept across all of them. |
| `procedures/META.md` | A new Part 1 item, **8 — The whole against its parts**: the ledger and the sweeps tested for omission and double counting, and the categories themselves questioned. |
| `schema/FORMATS.md` | The new file `history/WHOLE-WAR.md`, the `card:stack`, `wholewar` and `sweep` markers, and the new required headings. |
| `templates/part2.md`, `templates/part3.md` | The new headings and blocks. |
| `scripts/fie.py` | The checks and the packs below. |

## The checks

The script now enforces the method rather than leaving it to memory:

- **Part 2**, from memorandum 031: refused without `### Against the stack` in §2 Part A.
- **Part 3**, from memorandum 031: refused without `## §4.W`, any of its four subsections, exactly one non-empty `wholewar` block, or a `sweep` line for each of the sixteen categories in the form `- W03 · CHANGED|NIL · <what, or why not>`. A sweep line too short to carry a figure or a reason is warned. The audit line reports how many categories the memorandum changed.
- **Checkpoints**, from CP07: Part 2 refused without its `wholewar` block and a full sweep. **Meta-checkpoints**, from MT04: warned if Part 1 carries no sweep.
- **The ledger as a record.** On finish, the latest `wholewar` block is written to `history/WHOLE-WAR.md`, replacing the one before, so that the ledger has one current copy and every memorandum starts from the last one's. Every Part 2 and Part 3 pack and every checkpoint and meta-checkpoint pack now loads it with the categories.

Memoranda 001–030 and the reviews already finished are not checked against the new requirements, and stand as written.

## How it relates to the standing directives

Nothing is retired. DIRMT01-2 and DIRMT01-5 (running sums; mechanisms judged together), DIRMT03-1 (the stack test on the critical path of 1976), DIRMT03-6, DIRMT03-7, DIRMT03-8 and DIRR09-1 (the ledger's lines, interdiction in men, strength present for duty) are each a piece of A9a, and from memorandum 031 they are carried out in §4.W, where they are checked, rather than scattered through §4.N. DIRMT03-1's stack test is widened from Phase VII to every decisive event of the war.

## Effect on the record

None on the war. The first memorandum to carry §4.W is 031; the first checkpoint to carry step 8b is CP07. The ledger they start from is the one MT03 built and R09 completed, carried below unchanged and quoted, not restated from memory, so that `history/WHOLE-WAR.md` exists before memorandum 031 opens.

## The ledger as it stands

<!-- wholewar -->
*As revision R09 left it (revisions/R09/part1.md §10, quoted unchanged), with the cost of the extra year and the rule for combining lives from MT03 Part 2 §1, also quoted unchanged. No figure is changed by R10. Memorandum 031 restates this ledger with its increments by year.*

**The North's side.** MT03's 52,000–58,000 extra permanent losses (killed in battle, lost on the Trail and among its porters, crippled), plus about 6,500–7,500 cadres and fighters taken alive and kept (line 5) and about 300–450 rear-service men on the Cambodian route (line 3), less about 3,000–4,000 men the leaked antimalarial kept alive on the march (line 9), come to about **56,000–62,000** more permanent losses than history's from 1964 to the spring of 1975, low confidence: it could plausibly be two-thirds or half again [D] [X-R09]. Beside them stand draws that were not losses: about 17,000–20,000 southern recruits the Front never raised and the North replaced (line 4), about 1,500–2,000 northern cadres sent to stand in for the southern ones (line 1), about 3,500–5,000 of Group 559's people held in Laos at the end of 1967 (line 3), and about 250,000–300,000 more labour-years of repair and carrying in 1965–66, mostly from people the army did not draw on (line 2).

**Tested against the North's classes.** The North had about 120,000 fit young men coming of age each year and replaced 291,000 losses in 1968 alone [E: MT03 Part 2 source H4, the NSSM 1 summary of 1969]. The permanent losses, the replaced recruits and the replacement cadres together are about **74,000–84,000** men over eleven years, about two-thirds of one year's class [D] [X-R09]. MT03's test holds on the larger figure as it did on the smaller: the loss was absorbed within the flows of 1968, 1973 and 1974, and the reprieve of a year gave Hanoi one more class, about 120,000 men, before the dry season of 1976, more than the whole widened ledger took. The men held in Laos were released by the end of the bombing of the Trail in 1973, the divisions held at home in 1965 came south on history's course (POSCP03-1), and the labour of 1965–66 was the North's farms' and Beijing's cost, not its army's. The leadership lost in the held belt was the leadership of a war that 1975 and 1976 did not turn on.

**The allied side.** About 5,800–6,800 American lives (REVMT03-2) and about 29,000–35,000 South Vietnamese soldiers', territorials' and constables' (POSMT03-3), unchanged; about 100–200 Korean, Australian, Thai and New Zealand lives beside them; about 1,500–2,000 of the South Vietnamese saved living as amputees, inside their figure; American hospitalized wounded between about 2,000 fewer and 4,000 more than history's, about 250–450 more American amputees, and about 50–70 fewer Americans taken prisoner.

**The civilians.** MT03's credit side stands: Route 7's 146,000, Son My's 347–504 and the refugees of 1967–72 (POSMT03-5). Its spent side was only the South's; it now holds about 2,500–3,500 more North Vietnamese civilians killed in 1965–68, about 2,000–2,500 more Cambodians in 1964–69 and about 400–600 more Lao in 1964–72, about **5,000–6,500** in all, beside the South's net of about nil in the main-force years and the reprieve's cost (REVR09-2).

**The cost of the extra year** (reviews/MT03/part2.md §1, *The cost of the extra year*, as MT03 left it):

The South Vietnamese army fought about eight months after history's war ended and then fought and lost a five-corps campaign. Through the rains of 1975 the front was about a third of 1974's length and the fighting was the plateau's line, the Delta's posts and the raids round the capital (EVMT02-2, EV011-3); at about the rate of 1974's war of attrition on that front, about 8,000–10,000 RVNAF dead [E: 1974's roughly 30,000 a year on about a third to two-fifths of its front, for eight months]. The campaign of 1976 cost the coast's regiments below Ca Na, Xuan Loc's twenty-nine days, the Airborne's road, the capital's belt and the Delta's last week (EVCP06-6, EVCP06-7, EVMT03-1, EVCP06-8, EVCP06-9): about 14,000–17,000 more [X-MT03]. About **22,000–27,000** South Vietnamese soldiers died in a year that history's soldiers did not fight, low confidence; it could plausibly be two-thirds or half again [X-MT03]. That is most of the 29,000–35,000 the provisions saved in 1964–74. They are not the same men: the men the plate saved at Ap Binh Thanh in 1965 lived ten years they would not have had, and many of them were among those who came out of Xuan Loc. But in number, the Republic's army spent in its last year most of what the provisions had saved it in ten, and bought with it a date, not an outcome.

The North paid too. Xuan Loc and the coast cost the 4th Corps about two-fifths of its infantry and 40–55 tanks, and the belt, the plateau and the Delta cost the other corps less (EVCP06-7, EVMT03-1); about 22,000–27,000 PAVN killed and wounded in the campaign of 1976 [X-MT03]. The civilians paid about 1,000–1,200 more killed and wounded a year through the rains (POSCP05-1), the shells on the camp at Long Binh and the roads of April 1976, about 8,000–12,000 killed and wounded in the campaign at low confidence [X-MT03], and 280,000–340,000 more displaced at the end of June 1976 than history's at the same date (P7 end vector). No American died.

**How the lines combine** (reviews/MT03/part2.md §1, *The interactions*):

**Lives are sub-additive: the same man is saved once.** The memoranda's American claims sum to about 8,400–11,000 and the chapters' year-by-year account to about 5,800–6,800; their South Vietnamese claims sum to about 38,000–82,000 and the year-by-year account to about 29,000–35,000. The gap is overlap. The plate, the tourniquet and the lifesaver save different men in the same fight, as memoranda 026 to 029 each checked; but the gunship, the orbit, the A-29C and the squad gun save the same men in the same ambush, and each memorandum counted them. Taking the stack whole, about a third of the claims were the same men counted twice [D].

<!-- /wholewar -->

## The record's registers

<!-- directives -->
- **DIRR10-1** · Every memorandum from 031 judges the war whole in `## §4.W The whole war` (RULES A9a): the decisive events and the critical path to the end state tested against everything in theater together, with the chapters changed where the stack moves one; the interactions with earlier provisions followed to the end of the war, nothing claimed twice; the whole-war ledger restated in full in a wholewar block with its increments by year; a sweep line for every category in rules/WHOLEWAR.toml; and the trajectory derived from the whole, not carried. DIRMT01-2, DIRMT01-5, DIRMT03-1 (widened to every decisive event), DIRMT03-6, DIRMT03-7, DIRMT03-8 and DIRR09-1 are carried out there (the user's rulings of 4 Dec 2026; R10)
- **DIRR10-2** · Every checkpoint from CP07 takes the memoranda since the last one together (CHECKPOINT step 8b): it fights again with the whole stack every decisive event in the phases they touched, restates the whole-war ledger reconciled across them, and sweeps every category across all of them, correcting a NIL the record has since shown was reached (R10)
- **DIRR10-3** · An effect a memorandum finds in its own §2 or §4 that changes a quantity of the whole war (men, lives, tons, cadre, time, money, territory) enters the ledger the same memorandum restates, in the category it belongs to; a category no sweep line fits is reported in the trajectory and proposed to the user as an addition to rules/WHOLEWAR.toml, made by revision; every META asks whether the categories are still the right ones (META Part 1 item 8) (R10: E09's nine lines were effects the memoranda had found and the ledger never carried)
<!-- /directives -->
