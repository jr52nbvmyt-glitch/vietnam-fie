<!-- fie v1.0.9 -->
# Vietnam Force-Injection Exercise

A long-running counterfactual: modern forces and capabilities are injected into the Vietnam War from 1 January 1964, one provision at a time, and COMUSMACV reports in numbered memoranda on how each one changes the war. This repository is the whole record — the rules, the procedures, the war as it now stands, every memorandum, and the scripts that keep the books.

Why it is built this way: [DESIGN.md](DESIGN.md).

## Running a memorandum

| You send | You get back |
|---|---|
| A provision — any description of units, weapons, systems, programmes or capabilities | **Part 1:** stories of the thing itself, then §1, a compact dossier |
| `CONTINUE` | **Part 2:** stories of it in this war, then short working notes (§2, §3) and the war brief |
| `CONTINUE` | **Part 3:** §4 the course of the war and the revised phases, §5, §6 — plus the updated **War History** and **Trajectory Log** |

**Send each `CONTINUE` in a new thread.** Every part reads what it needs from the repository, so a fresh thread costs far less than carrying the earlier parts along. Effort: medium for Part 1 (research), high for Parts 2 and 3.

## In a new-style project

Attach the repository to the project, put the workers on Opus 5.5 (high, or xhigh for Parts 2 and 3) and the coordinator on whatever is cheapest, and paste the instructions text. Send a provision in the main chat; the coordinator opens a thread for the memorandum. Read each part from its thread; for `CONTINUE`, the coordinator starts a fresh thread for the next part. The coordinator runs one piece of work at a time, and every thread pushes straight to `main`. Project memory may hold your preferences, never the war: figures, findings, events and positions come only from this repository.

## Other commands

| Command | What it does |
|---|---|
| `BASELINE` | Writes the historical war as the starting chapters. Once, before anything else (three parts) |
| `TNA` | The Theater Needs Assessment and the gap register. Once, after BASELINE |
| `CHECKPOINT` | Every ten memoranda: state of the war, one phase's coherence review, an interaction sweep, calibration, trajectory, the bill (two parts) |
| `META` | Every third checkpoint: an audit of the analysis itself, then unexplored terrain (two parts) |
| `VETO <event ID>` | Removes a free-play event and reruns its consequences |
| `ERRATUM <what is wrong>` | Records a correction to a finished memorandum |
| `STUDY <two or three areas>` | Instead of a memorandum: a deep account of each area — the air war, CIDG, the anti-VCI campaign, the Delta, the maritime war — as the record now stands, phase by phase, with its variables judged. One part per area. It describes the war and never changes it; later memoranda are written against it and add dated entries to it, and checkpoints fold them in |
| `STATUS` | Where things stand |

## What to read

- `build/memos/NNN/` — each memorandum, part by part, and complete as `MEMO-NNN.md`
- `build/WAR-HISTORY.md` — the whole war as it now stands; ◆ marks what the latest memorandum changed
- `build/memos/NNN/CHANGES.md` — what each memorandum did to the war: every changed event before and after, new and cancelled events, headline variables that moved
- `history/TRAJECTORY-LOG.md` — one paragraph per memorandum: the arc of the war across all provisions
- `build/ENEMY.md` — the enemy's war: every event where Hanoi held the initiative, in order
- `build/MENU.md` — the latest review's menu of provisions that would bite hardest
- `build/studies/<slug>.md` — each study, with its current values and the entries memoranda have added since · `build/STUDIES.md` — the index
- `build/INDEX.md` — every provision in theater · `build/EVENTS.md` — every event · `build/LEDGERS.md` — what pushes each world variable

## Layout

| Path | Holds |
|---|---|
| `instructions/` | The text for the claude.ai project's instructions field |
| `rules/` | `RULES.md` (role and standing rules) and `CONFIG.toml` (settings, floors, limits) |
| `procedures/` | One file per command |
| `schema/` | `FORMATS.md` (every record format) and `VARIABLES.toml` (the world variables) |
| `templates/` | Starting files for manifests, parts and chapters |
| `history/` | The war: chapters, phases, end state, and the registers |
| `memos/`, `reviews/`, `revisions/`, `errata/` | The record of each piece of work |
| `studies/` | The studies: one file per area of the war |
| `build/` | Generated views. Never edited by hand |
| `scripts/fie.py` | The bookkeeping script |

## Changing the system

Change rules, procedures, formats or scripts only at a checkpoint, never in the middle of a memorandum. Then bump `VERSION`, the `<!-- fie vX -->` header of every Markdown file in `rules/`, `procedures/`, `schema/` and `instructions/` (and `CLAUDE.md`, `README.md`, `DESIGN.md`), the `version` keys in `CONFIG.toml` and `VARIABLES.toml`, and the version in the project's instructions field. `fie.py status` reports any file left behind.
