<!-- R11 part 1 -->
# R11 — Lighter packs for Parts 2 and 3 (v1.0.9)

*A revision of the method, made on the user's approval of 15 December 2026 and kept within version 1.0.9. It changes only what the Part 2 and Part 3 context packs carry. No event is created, altered or cancelled, no end vector moves, no settled position is reversed, no register is edited, no check is changed, and the end state in `history/endstate.toml` is unchanged.*

## Why

The packs had grown far past the repository's own limit (`pack_chars = 140000` in `rules/CONFIG.toml`): rebuilt for memorandum 038 with the script as it stood, the Part 2 pack was 569,607 characters and the Part 3 pack 324,571. Every tool call in a part re-sends the pack, so its size is most of a part's cost. A read-only assessment (14 December 2026) sorted the packs' contents into what can be cut with almost no loss, what can be cut with some risk, and what must stay. The user approved the first group only. This revision makes those three cuts and nothing else.

## What changes

| File | Change |
|---|---|
| `scripts/fie.py` | Three cuts, in `cmd_pack` for Parts 2 and 3 only, with three new helpers (`provision_index_short`, `drop_reversed`, `persons_short`). The full provision index (`build/INDEX.md`), the registers in `history/`, and the checkpoint, meta-checkpoint and study packs are unchanged. |
| `procedures/PART2.md` | Step 3's list of what the pack holds names the short provision index, where the full lines are, and that reversed originals are left out. |
| `procedures/PART3.md` | Step 2 says the same of positions, and that a recurring person's full entry is read with `fie.py grep` before that person acts in a changed chapter. |

**1. The provision index, short form (Part 2).** Each line kept the provision's whole designation, quantity note and ceiling spaces, about 1,250 characters a line. It now carries the ID, the designation up to its first parenthesis, colon, semicolon or bracketed tag (at most 110 characters), the quantity up to its first tag or semicolon (at most 100), the systems, the arrival date, the status (with any recorded status change) and the memorandum. That is what §3 *Prior provisions* asks for (every earlier provision by ID and designation) and what A1 and A3a need to know (whether a provision is in theater, and from when). The full lines stay in `build/INDEX.md`, and `fie.py grep <ID>` finds a provision's full entry in its memorandum.

**2. Reversed positions (Parts 2 and 3).** The register keeps a position and its reversal (REV) as separate lines, and both were loaded. A position is now left out of the pack when a REV line that reverses it is loaded in the same pack. Every REV line stays, including those a later REV supersedes, because the later ones cite them ("REV037-1's parts stand"). Each REV restates the part of its original that stands ("The method of POSMT01-3 stands: …", "The first half of POS004-3 stands: …", "What stands of POS011-2: …"), so the dropped original adds nothing a reader of the pack needs; it remains in `history/positions.md`. An original whose reversal is not loaded (its variables fall outside the memorandum's) is kept.

**3. Recurring persons, name, role and origin (Part 3).** The register's one-line history of each person is left out of the pack; the name, the role (which carries the rank and post) and the origin stay. The pack and `procedures/PART3.md` tell the writer to read a person's full entry before that person acts in a chapter being changed, so that a fate already written is not contradicted.

## What was not cut

The risky cuts in the assessment are not made: the studies' since-entries, the standing directives (split by part), the shortened notes of the variable ledgers, and positions narrowed to the variables the memorandum pushes. Nothing behind the stack check, the whole-war sweep or the cross-check against earlier memoranda is touched: the earlier cards, the variable ledgers in full, the memorandum's own card and its `card:stack` block, the chapter digests, the whole-war ledger and its categories, the trajectory log, the errata and the gap register are loaded exactly as before.

## The test

The two packs of memorandum 038 were built with the script before and after the change, and compared section by section.

| Pack | Before | After | Cut |
|---|---|---|---|
| Part 2 | 569,607 | 472,898 | 96,709 |
| Part 3 | 324,571 | 292,371 | 32,200 |
| Both | 894,178 | 765,269 | 128,909 |

| Section | Before | After |
|---|---|---|
| Part 2 provision index | 108,036 | 17,279 |
| Part 2 settled positions | 76,408 | 70,456 |
| Part 3 settled positions | 76,420 | 70,468 |
| Part 3 recurring persons | 48,208 | 21,960 |

The figures are characters as the script counts them, from packs rebuilt on 15 December; the assessment's estimate of about 145,000 was measured on memorandum 037's packs, whose provision index and registers were shorter and whose routing differed.

What the comparison showed:

- Both packs keep the same section headings in the same order (44 and 22), and the same `loaded:` line that the audit reads. Every section other than the three above is byte for byte the same (43 in Part 2, 21 in Part 3).
- The provision index keeps all 86 provisions in the same order, with the systems, arrival, status and memorandum identical on every line; the longest short line is 282 characters.
- Of 146 positions on 038's variables, 135 are kept unchanged and 11 originals are left out, each with its reversal loaded beside it: POSMT01-1 (REVMT02-3), POSMT01-3 (REV011-1, REV023-2), POSMT01-5 (REV011-2), POSCP02-1 (REVR01-1), POS011-2 (REV023-1), POS013-1 (REVMT02-2), POS013-3 (REV022-1, REV028-2, REV031-1, REVCP08-1, REV037-1, REV038-1), POS014-1 (REVMT02-1), POSCP06-2 (REVMT03-1), POS029-2 (REVMT03-2) and POSMT03-5 (REVR09-2). Every REV line is kept.
- The persons section keeps all 184 people in the same order, with name, role and origin identical to the register's.
- `fie.py check` on Parts 2 and 3 of memoranda 036, 037 and 038 gives exactly the same output before and after the change. All three Part 2s pass with no error or warning, and 038's Part 3 with no error and three warnings. The Part 3s of 036 and 037 report errors under both versions alike: they are finished parts checked against chapters that later memoranda have since changed, and this revision does not touch them.

## Effect on the record

None on the war. The first pack built under R11 is the next memorandum's Part 2. The packs already in `build/packs/` stand as the threads that wrote those parts read them.
