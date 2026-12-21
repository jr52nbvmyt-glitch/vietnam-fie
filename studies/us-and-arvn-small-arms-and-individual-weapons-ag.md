+++
audit = "Audit — Study ST03, Part 1/1 (us-and-arvn-small-arms-and-individual-weapons-ag) · v1.0.8 · words: 11,344 · tags: 9 · chapter entries judged: 0 · study values: 12 · questions for the record: 8"
area = "US and ARVN small arms and individual weapons against the enemy's and against history"
slug = "us-and-arvn-small-arms-and-individual-weapons-ag"
tags = ["ARVN.effectiveness", "RFPF.effectiveness", "ARVN.self_sufficiency", "ENEMY.engagement_control", "FIX.capability", "US.casualties", "VC.main_force", "VC.local_force", "INTL.communist_aid"]            # variables and facets from schema/VARIABLES.toml that this area covers; a variable covers its facets
written = "ST03"     # the study run that wrote this text
as_of = "024"
folded = "CP06"
rerun = true
rerun_reason = "CP11: the war of record (W04) arms the squads with memoranda 025-027 and 042's kit, which replaced the armour, the M60, the M79, the sniper rifle and the shotgun that the study still teaches, and loses weapons with the provinces of 1975-78. The study has no Primer or Inventory (R06). 24 since-entries wait"

# The study's own judgments, for variables and facets that are NOT headline variables (those live in the
# chapters' end vectors and are judged there with an amend file). One table per phase, as at the phase's end
# against the historical state: "<key>" = { low, high, conf, note } and, where a real indicator exists,
# ind = "<figure> [H3]" or "<figure> [X-ST02]".

[values]
[values.P1]
"RFPF.effectiveness" = { dlow = 4, dhigh = 10, conf = "low", note = "measured by its one facet, outpost defence: a few more of every ten attacked RF and PF posts hold than history's by July 1965, nearly all of the gain in the held belt of III and IV Corps", ind = "posts with their PF platoon and a reaction force within an hour held about 19 attacks in 20 in 1964–65 [X-009], against about 9 in 10 with the rifles alone and about 4 in 5 on the old weapons [X-004]" }
"RFPF.effectiveness.outpost_defence" = { dlow = 4, dhigh = 10, conf = "low", note = "the rearmed and trained PF platoon beside the post breaks the rifle assault (Long Huu, November 1964); the Front stops assaulting such posts from December 1964 and takes the posts without platoons, the constables and the militia instead, so the national figure moves far less than the held belt's (EV002-2, F004-1)", ind = "about 85 police posts overrun or abandoned and about 300 weapons lost by July 1965, almost all in posts without their platoon [X-002]" }

[values.P2]
"RFPF.effectiveness" = { dlow = 10.6, dhigh = 13, conf = "low", note = "outpost defence binds; the same move (EV015-4)" }
"RFPF.effectiveness.outpost_defence" = { dlow = 10.6, dhigh = 13, conf = "low", note = "per cent of attacked outposts that hold: the study's figure and about half a point to a point from the cloud net over the posts of Binh Dinh and Phu Yen (EV015-4)" }
"FIX.capability" = { dlow = 8, dhigh = 10, conf = "low", note = "points more of located main-force units engaged before they break contact by 1967: ten Gray Eagle orbits following withdrawals across paddy, river and scrub, the OA-1Ks over open ground net of the controllers the removal took, the 160th's blocking teams, and 3–4 points from pursuits that catch mauled units at the border (EV000-23, EV008-4, EV021-5, F019-1, F021-3); the shares overlap at the Ia Drang and are reconciled in the chapter (CP06 Part 1 §3); low confidence, it could plausibly be half or double" }
"RFPF.effectiveness.reaction" = { dlow = -0.4, dhigh = -0.3, conf = "low", note = "hours sooner for a relief to reach an attacked outpost on a watched road, because a relief that knows its road is clear moves at once and one that knows it is not stops short (EV008-4)" }

[values.P3]
"RFPF.effectiveness" = { dlow = 6, dhigh = 14, conf = "low", note = "measured by outpost defence: the district towns and their RF companies held the first wave of Tet more often than history's; the self-defence groups outside every grant paid in August–October", ind = "about two-thirds of the 64–72 district towns attacked at Tet were penetrated, against nearly all historically [X-004]" }
"RFPF.effectiveness.outpost_defence" = { dlow = 6, dhigh = 14, conf = "low", note = "the RF company on its compound wall with carbines, a borrowed squad gun and ammunition kept for the second rush (Cai Lay, 31 January 1968); in the third offensive the posts were attacked about a third less often and held about as often as in May, because the Front went for the self-defence groups instead (EV000-42, EV009-4)", ind = "self-defence groups in Hau Nghia, Long An and Dinh Tuong: about 600–900 members killed and 1,500–2,000 old Garands and carbines taken, Aug–Oct 1968 [X-009]" }

[values.P4]
"RFPF.effectiveness" = { dlow = 3, dhigh = 9, conf = "low", note = "measured by outpost defence: the margin narrows as the historical territorials draw the M16 in 1969–70, and is held up by the radio, the Vietnamese district guns and the VNAF gunships rather than by the rifle", ind = "historical rearmament of the RF and PF with the M16, M79, M60 and LAW expected complete by the end of 1969 [S1]" }
"RFPF.effectiveness.outpost_defence" = { dlow = 3, dhigh = 9, conf = "low", note = "the carbine's advantage over history's territorial rifle is gone by 1970; what still holds a few more posts in ten is the call for fire on a Vietnamese net and the VNAF's gunship wing from 1969 (EV008-7, EV015-6)" }
"FIX.capability" = { dlow = 3.5, dhigh = 4.5, conf = "low", note = "points: the five Vietnamese Gray Eagle companies keep the orbits through the drawdown, III Corps' under the Joint General Staff from September 1970; the pursuit's share ends with Cooper–Church (EV018-7, EV014-11)" }

[values.P5]
"RFPF.effectiveness" = { dlow = 3, dhigh = 9, conf = "low", note = "measured by outpost defence; the Easter Offensive was decided by armour, artillery and air, and the territorial war beneath it ran on the margins of 1971" }
"RFPF.effectiveness.outpost_defence" = { dlow = 3, dhigh = 9, conf = "low", note = "the record holds no territorial event in 1972 that measures the posts; the range is carried from 1971 because nothing in the record moved it, at low confidence" }

[values.P6]
"RFPF.effectiveness" = { dlow = 4, dhigh = 11, conf = "low", note = "measured by outpost defence: in 1973–74 the Republic's posts fought with radios on the air and Vietnamese gunships over the Delta, which history's posts after the cease-fire did not have; the rifle itself is equal to history's", ind = "Chuong Thien in the spring of 1974: about 46 of 64 attacked canal posts holding [X-015]" }
"RFPF.effectiveness.outpost_defence" = { dlow = 7, dhigh = 10, conf = "low", note = "the rice war's posts of Chuong Thien, about 49 of 64 holding, re-judged narrow around its midpoint (A12b) (EV015-8)" }
+++
# US and ARVN small arms and individual weapons against the enemy's and against history — the war as it stands after memorandum 024

## Summary — the state of the area now

The Vietnam War was fought, at its bottom, by men carrying a rifle, a few grenades and whatever their squad could share: a machine gun, a grenade launcher, a rocket, a mine. This study first sets out what those men carried, on both sides and in every kind of force, and what each weapon could and could not do. It then follows the weapons through the six phases of this war as the record has it.

History's soldiers did not fight evenly armed. In January 1964 the Republic's regular infantry carried the American weapons of the Second World War and Korea: the eight-round M1 Garand, the light M1 and M2 carbines, the Browning Automatic Rifle (BAR) and the M1919 machine gun [M004] [M010]. Its Regional and Popular Forces carried the same weapons or older, and its CIDG strikers, police and hamlet militia carried what was left [S4] [S12]. Against them the Front was part-way through a rearmament with the Chinese and Soviet 7.62x39mm family: the AK-47 and its Chinese copy the Type 56, the SKS carbine, the RPD light machine gun, and the B40 rocket launcher [S1] [S3]. Historically the ARVN's infantry did not draw the M16, the M60 machine gun, the M79 grenade launcher and the M72 LAW until 1968, and the territorials until 1969 [S1]. The American soldier was better armed than either, but his M16 jammed in 1966–67 until a congressional inquiry forced the fixes of the M16A1 [S2].

This war changed four weapons and left the rest of the soldier's load alone. From 6 January 1964 every rifle and carbine in American and RVNAF hands, including those of the Regional and Popular Forces, was replaced by the M4A1 carbine with a red-dot sight. Every American and ARVN regular infantry squad also gained a belt-fed M249 light machine gun in place of its automatic rifle, and a marksman with a scoped M110A2 rifle (P004a, P004b, P004c) [M004]. From the same month every pistol and revolver in American and RVNAF hands, and every policeman's, was a Glock 21 with glowing sights and a light on its rail (P016a) [M016]. The territorials kept the BAR as their automatic weapon (E04). The pistol, the grenade, the M60, the M79, the LAW, the Claymore, the shotgun, the mortar and the mine were history's, on both sides, throughout. So were the weapons of everyone the provision did not cover: the CIDG, the police, the Combat Youth and the People's Self-Defense Force, who inherited the Garands and carbines the army handed in. The enemy's weapons were history's too, with one addition: the 10,000–30,000 of the Republic's new carbines he had taken by the end of 1965 (F004-7) [X-004].

The record's verdict, stated in memorandum 004 and never reversed, is that the small arms changed how the fights the enemy accepted went, and never which fights he accepted (POS004-1). The margin over history was large for the territorials, who were not outgunned in the five years in which history's countryside was lost. It was large for the ARVN's regular infantry until history's army caught up in 1968, and modest for the Americans, whose own historical rifle was fixable and was fixed. The record puts the lives saved at about 1,000–2,500 American and 10,000–25,000 South Vietnamese over the war (F004-13) [X-004]. Those are judgments built on rates, not counts.

The enemy answered the rifle within a season. He stopped assaulting rearmed posts and attacked those the rearmament did not reach: the constables, the CIDG camps and the militia with the handed-down Garands. He moved his war from the rifle assault to the mortar, the sapper and the mine (F004-1, F004-2). From 1969 history's army carried the same class of rifle, and the remaining margin was the squad gun, the marksman and practice (POS004-2). In 1974 the margin became a cost, when an army built around the belt-fed gun met the ammunition ration (F004-15). The end state, rung (b), a reprieve of about a year, was decided far above the squad.

**At CP06 (memoranda 018–024).** No memorandum after 017 changed what the American or Vietnamese infantryman carried; four changed the fights he was in. The Gray Eagles' orbits decided which fights happened on watched ground, as at Ap My Loi on 9 March 1967, where the 247th RF Company's trucks stopped 600 metres short of an ambush and lost four men instead of thirty-one (EV008-4). The OA-1Ks kept a battalion breaking contact across open ground in their turrets, and could not separate the knots of men in Albany's elephant grass, where the squad gun and the carbine decided the fight as before (EV000-23). The pursuit across the border caught mauled units, the 33rd Regiment at the Chu Pong (EV000-23, EV021-5). And from mid-1966 the Bien Hoa arsenal's cartridges were filled with Vietnamese ball powder, so that in the ration of 1974 the squad gun's monthly allowance was about 500–600 rounds instead of 400 (EV000-89). In 1976 the M4A1s and M249s of the 18th Division at Xuan Loc fought on those rounds until the arsenal's lines stopped on 22 April (Phase VII).

## The weapons: what the soldiers carried and what each could do

### How the fight was fought

Most of the war's small-arms fighting happened at very short range. In this country engagements were fought at about 10–30 metres and almost never beyond 100 metres [M004·S8]. That fact governs everything below. A rifle's effective range on paper mattered less than how fast a man could get his first aimed shots off, how many rounds he could fire before he reloaded, and whether his weapon worked after a night in the rain. The exceptions were the open country of the Delta paddies and the coastal plain, the hills around the firebases, and the perimeters of posts under flare light, where a man could be seen and shot at 300–800 metres [M004].

The second thing to know is that most killing was not done with rifles. Artillery, mortars, mines, booby traps and air power killed more men on both sides than small arms did, and the enemy's mines and booby traps were the commonest killer of American and South Vietnamese soldiers in some districts and years (EV009-2). The rifle decided the first seconds of a contact. It did not decide whether a contact happened.

### Who carried what in January 1964, as history had it

| Force | Individual weapon | Squad automatic weapon | Crew and support weapons | Source |
|---|---|---|---|---|
| US Army and Marine infantry (arriving 1965) | M14 rifle; the M16 from 1965–67 | M14 on automatic in each fire team | M60 machine gun, M79 grenade launcher, M72 LAW, 90mm recoilless rifle, mortars | [S2] [S4] |
| ARVN regular infantry, Airborne, Rangers, Marines | M1 Garand; M1 and M2 carbines | BAR, one per squad | M1919 machine gun, 60mm mortar, rifle grenades, bazookas, 57mm and 75mm recoilless rifles | [M004] [M010] [S4] |
| Regional Forces (Civil Guard until 1964) | M1 Garand; M1 and M2 carbines | BAR | Few; a machine gun or a mortar at the larger posts | [M004] [S1] |
| Popular Forces (Self-Defense Corps until 1964) | M1 and M2 carbines; some Garands | An old M1918A2 BAR in some platoons | Almost none | [M009] [S1] |
| CIDG camp strike forces | Carbines | BAR | .30-calibre machine guns, rocket launchers at the camps | [S12] |
| National Police and Police Field Force | M1 or M2 carbine; .38 revolver; M1911A1 pistol for officers | None at the village post | M3A1 sub-machine guns in station armouries | [M002·S1] |
| Hamlet militia and Combat Youth | Whatever was handed down: old carbines, French MAS-36 rifles, MAT-49 sub-machine guns | French FM 24/29 light machine guns in some | None | [S4] |
| VC village and hamlet guerrillas | A mix: captured American carbines, French rifles, home-made shotguns and copies, the SKS as main forces passed it down | None, or a captured BAR | Home-made mines and grenades | [S3] [S4] |
| VC local-force companies and battalions | SKS, captured carbines and Garands, the K-50 sub-machine gun | RPD or captured BAR | 60mm mortars, B40s | [S3] [S4] [S14] |
| VC main-force regiments | Type 56 and AK-47 assault rifles, SKS | RPD | B40, 57mm and 75mm recoilless rifles, 60mm and 82mm mortars, 12.7mm machine guns | [S1] [S3] |
| PAVN regiments entering the South | AK-47 and Type 56 | RPD | B40, later the B41; mortars; 12.7mm DShK | [S3] [S13] |

### The rifles and carbines

The table gives each weapon's characteristics. What they meant in a fight is in the phase sections.

| Weapon | Who carried it | Calibre and feed | Weight | Effective range | What it was like to use | Source |
|---|---|---|---|---|---|---|
| M1 Garand | ARVN, RF, history's PSDF | .30-06; 8 rounds in an en bloc clip | about 4.3 kg empty | long; the hardest-hitting rifle in the war | Semi-automatic only, long for a small man, and empty after eight shots with a loud ping as the clip ejected | [M004] |
| M1 and M2 carbines | ARVN, RF, PF, CIDG, police, militia, VC guerrillas | .30 carbine; 15 or 30 rounds | about 2.5 kg | about 200–300 m | Light and handy; the M2 fired automatic; weak at penetrating cover | [M004] |
| M14 | US infantry until 1966–67; history's US sniper rifle as the M21 | 7.62x51mm NATO; 20 rounds | about 4.5 kg empty | long | Accurate and powerful, hard to control on automatic, heavy ammunition | [M004] [S4] |
| M16 and M16A1 | US forces from 1965–67; history's ARVN from 1968 and territorials from 1969 | 5.56mm; 20 rounds | about 3 kg | about 450 m | Light, fast-firing; the early rifles jammed for want of chromed chambers, cleaning kits and the right powder until 1967 | [S2] [S1] [E: standard published figures for the M16A1] |
| M4A1 with URG-I and CompM5 red dot (this war) | Every US and RVNAF rifleman, RF and PF from January 1964 | 5.56mm M855A1; 30 rounds | about 4.1 kg ready to fire | about 500 m point | A dot sight the eye picks up at once; the sight runs about 50,000 hours on a battery; the M855A1 penetrates 3/8-inch steel at about 400 m | [M004] |
| AK-47 and Chinese Type 56 | VC main force, PAVN; all VC battalions by autumn 1967 | 7.62x39mm; 30 rounds | 3.47 kg empty | about 350 m | Robust, automatic, iron sights; forgiving of mud and neglect | [S7] [S4] |
| SKS and Chinese Type 56 carbine | VC main force early; guerrillas once the AK came | 7.62x39mm; 10-round fixed magazine loaded by stripper clip | 3.85 kg | about 400 m | Semi-automatic, accurate, slow to reload; China made fibreglass stocks for Vietnam because wood rotted | [S8] |
| French MAS-36 | VC guerrillas, history's hamlet militia | 7.5mm; 5-round bolt action | heavy | long | A bolt-action rifle of 1936, left over from the French war | [S4] |

### The automatic weapons and machine guns

| Weapon | Who carried it | Calibre and feed | Weight | Rate of fire | Source |
|---|---|---|---|---|---|
| BAR (M1918A2) | ARVN regular squads (history), RF and PF outposts (both wars), CIDG | .30-06; 20-round magazine | 8.8 kg | 300–650 rounds a minute in two settings | [S9] |
| M249 (this war) | One per ARVN squad, two per Army squad, three per Marine squad, from 1964 | 5.56mm; 200-round belt or 30-round magazine | 7.5 kg empty, 10 kg with a belt | 100 rounds a minute rapid, 50 sustained; 700 m | [M004] |
| M60 | US platoons and companies (both wars); history's ARVN from 1968 | 7.62x51mm NATO; belt | 10.5 kg | 550–650 rounds a minute; about 1,100 m | [S5] [S1] |
| M1919 Browning | ARVN platoons and posts until 1968 | .30-06; belt | heavy, on a tripod | sustained fire | [M010] [S4] |
| RPD | The VC and PAVN squad's light machine gun | 7.62x39mm; 100-round belt in a drum | 7.4 kg | 650–750 rounds a minute | [S13] |
| K-50M sub-machine gun | VC guerrillas and couriers, PAVN | 7.62x25mm pistol round; 35-round box or 71-round drum | 3.4 kg | very high; effective about 150–200 m | [S14] |
| DShK 12.7mm | VC main force and PAVN, against aircraft and posts | 12.7mm; belt | on a wheeled or tripod mount | reaches aircraft at about 1,500 m | [M003] [M015] |

### Grenades, grenade launchers and rockets

| Weapon | Who carried it | What it did | Source |
|---|---|---|---|
| Hand grenades (US M26; enemy Chinese and home-made) | Everyone | Thrown 30–40 m; the commonest close-range killer in bunker and trench fighting | [S4] [E: standard throwing distances] |
| M79 grenade launcher ("Thumper") | US fire-team grenadiers (both wars); history's ARVN from 1968 | Single-shot break-action, 40mm grenade, 2.7 kg, effective to about 350 m; fills the gap between the hand grenade and the mortar | [S6] [S1] |
| M203 | US grenadiers from 1969 | A 40mm launcher clamped under the M16; standardised in 1969 | [S6] |
| Rifle grenades (M7 and M8 launchers) | ARVN and territorials, history's early war | Fired from the Garand's muzzle with a blank cartridge | [S4] |
| M72 LAW | US forces (both wars); history's ARVN from 1968 | 66mm one-shot disposable rocket, 2.5 kg, effective about 200 m, penetrates about 200–300 mm of armour depending on model | [S10] [S1] |
| Bazookas (M9, M20) | ARVN early | The Korean War's rocket launchers, replaced by the M67 and the LAW | [S4] |
| B40 (the Vietnamese RPG-2) | VC and PAVN | 40mm tube firing an 80–82mm warhead, effective 100–150 m, up to about 180 mm of armour; the bunker-slit and post-wall weapon | [S15] |
| B41 (RPG-7) | PAVN and main force, later in the war | The RPG-2's longer-ranged, harder-hitting successor | [S3] |

### Pistols, sub-machine guns and shotguns

| Weapon | Who carried it | Note | Source |
|---|---|---|---|
| M1911A1 .45 pistol | US and ARVN officers, machine gunners, crews | History's standard sidearm of both armies throughout; in this war replaced from January 1964 | [S4] |
| Glock 21 Gen5 MOS .45 pistol, tritium night sights, SureFire X300T light | US and RVNAF officers, gunners, crews and tunnel teams; every National Policeman and Field Force man | This war's sidearm from January 1964: 13 rounds, 1,095 g loaded, 650 lumens on two 123A lithium cells; the same .45 ball as the M1911A1 and M3A1 | [M016·S1] [M016·S2] |
| .38 revolvers (Smith & Wesson Model 10 and others) | Police, aircrew, the American tunnel rats, ARVN officers | Lighter than the .45; a policeman's weapon | [S4] [M002·S1] |
| M3 "grease gun" and Thompson | US crews and support troops; ARVN and police in station armouries | .45 sub-machine guns of 1942 and 1928 | [S4] |
| Swedish K and other special weapons | CIA-armed raiding units, special forces | Chosen for raiding, not issued to line units | [M006] [S4] |
| Pump shotguns (Ithaca 37, Remington 870, Stevens 77E) | US point men, Marines, ARVN units; the Stevens was popular with the ARVN for its size | About 70,000 Stevens 77Es were bought for Southeast Asia | [S4] |

Memorandum 016 replaced the pistol row of this table from January 1964. About 60,000–65,000 Glocks were issued by the end of 1964 and about 235,000–245,000 were in hands at the peak (EV004-1, F016-1) [M016]. The police kept the carbine and the shotgun (E05), the CIDG, the PRUs, the militia and the PSDF kept what they had, and about 9,000 of the old pistols went down to village chiefs and the Combat Youth. The pistol's effects were at the door, the tunnel and the last few metres, and they are told in the phases below.

### Mines and directional mines

| Weapon | Who used it | What it did | Source |
|---|---|---|---|
| M18A1 Claymore | US and ARVN, in Vietnam from 1966 | A curved plate of C-4 behind about 700 steel balls, fired by a hand "clacker" into a 60-degree fan; optimum effect at 50 m | [S11] |
| M14 and M16 anti-personnel mines | US and ARVN at perimeters | A blast mine and a bounding fragmentation mine | [S4] |
| The Front's directional and command mines (the DH-10 and the MDH-C40 copy of the Claymore) | VC and PAVN | Fired by a battery and a length of wire | [M008] [S11] |
| The Front's home-made mines and booby traps | VC guerrillas above all | Made from duds, scrap and captured explosive; the leading cause of American casualties in parts of Quang Nam | [M004] (EV009-2) |

### Marksmen and snipers

History's American sniper worked in a two-man team at battalion level with an M21 (a scoped M14) in the Army or a Remington M40 in the Marines; there were a few hundred of them [M004] [S4]. This war's squad marksman is a different thing. One man in every American and ARVN regular squad carried the M110A2, a suppressed 7.62mm semi-automatic rifle with a 1–6x scope. He was trained for two to four weeks and expected to hit a man at 600–800 metres, about ten to twenty times as many marksmen as history had snipers [M004]. The Regional and Popular Forces never received the marksman's rifle [M004]. The enemy had snipers of his own with scoped bolt-action rifles [M004].

### What this war replaced, and what it left alone

| Weapon class | History | This war | Who it reached |
|---|---|---|---|
| Rifle and carbine | Garand and carbines to 1968 (ARVN) and 1969 (RF and PF); M14 then M16 for the Americans | The M4A1 with red dot from January 1964 | US forces, RVNAF, RF, PF. Not the CIDG, police, militia, Combat Youth or PSDF |
| Squad automatic weapon | BAR (ARVN); automatic M14 or M16 (US) | The M249 from January 1964 | US and ARVN regular squads. Not the RF or PF, who kept the BAR |
| Squad marksman | None; a few battalion snipers | The M110A2 from January 1964 | US and ARVN regular squads |
| Platoon machine gun | M1919 then M60 (ARVN, 1968); M60 (US) | Unchanged | — |
| Grenade launcher | M79, then M203 from 1969 (US); M79 from 1968 (ARVN) | Unchanged; whether the M203 fitted the new carbine is unrecorded (Q-7) | — |
| Rocket and anti-armour weapon | M72 LAW (US throughout; ARVN from 1968); TOW from 1972 | Unchanged | — |
| Pistol | M1911A1, M1917 and .38 revolvers | The Glock 21 with night sights and light from January 1964 | US forces, RVNAF, RF, PF, National Police and Field Force. Not the CIDG, PRUs, militia or PSDF |
| Sub-machine gun, shotgun | M3, pump shotguns | Unchanged | — |
| Grenade, Claymore, mines | M26, M18A1 Claymore, M14 and M16 mines | Unchanged; from 1965 the Bien Hoa arsenal made grenade coils, Claymore back plates and mine bodies | [M008] |
| The enemy's weapons | AK-47, SKS, RPD, B40, B41, K-50, mortars, mines | Unchanged, plus 10,000–30,000 captured M4A1s by the end of 1965 | (F004-7) [X-004] |

### A note on the scenes

Each phase below carries one or two scenes. Each is told from one person's eyes, at one place and moment that the record holds. Where the record names the person, the scene uses that name; where it holds the moment but not the name, the study gives the person a name and marks it † at its first use. The scenes add no event to the war. A sentence or two after each says what it shows.

## P1 · Phase I — The advisory war and escalation (Jan 1964 – Jul 1965)

The rearmament arrived on the campaign's first working day. MSTS *Private Joe P. Martinez* berthed at the Khanh Hoi wharves in Saigon on 6 January 1964 with the first carbines, sights, squad guns and marksman's rifles (EV004-1) [X-004]. MACV called the issue Operation IRON GATE for its first rule: no new weapon left a depot until the old one came in through the gate in exchange. Its second rule was the zeroing range. Every company fired its carbines at 25 metres until the dot sat on the point of aim, on a five-day course for an infantry company and three days for a Popular Forces platoon, which Lieutenant Colonel Arthur L. Venn refused to shorten (EV004-1) [X-004]. The Delta divisions and the territorials around Saigon drew first, the general reserve next, and I and II Corps from April. Khanh's coup of 30 January stopped the issue for nine days (F004-5).

| IRON GATE by 30 June 1964 | Figure |
|---|---|
| Carbines issued | about 310,000, of which 180,000 to the RF and PF [X-004] |
| Squad guns to the regular infantry | about 2,900 [X-004] |
| Marksman's rifles to the regular infantry | about 1,800 [X-004] |
| Old weapons handed in | about 290,000, of which about a third went to the police, the Combat Youth and the hamlet militia, over MACV's objection [X-004] |
| A PF platoon at Can Duoc hitting a 100-metre target | about one shot in four with Garands; most of its rounds by the third morning with the carbines [X-004] |

The handed-down third mattered more than anyone thought in 1964. It drew the line along which the enemy would fight the territorial war: on one side the posts with modern carbines, on the other the constables with the carbines of 1950 and the militia with Garands (EV002-2). The recruits who carried the new weapons had met the carbine and the squad gun in the fourth week of their basic course since 1957 (EV009-1) [M009].

The enemy of 1964 was itself mid-rearmament. His main-force regiments were taking the 7.62x39mm family, and in this war some of it came by sea. The trawler run ashore at Vung Ro on 19 February 1964 had Type 56 assault rifles and carbines, B40 launchers, 82mm rounds and about 400,000 rounds of 7.62mm in its after hold (EV003-1) [X-003]. The Front's local forces and guerrillas still carried a mixture of French rifles, captured carbines, home-made weapons and the SKS [S3]. The Long An committee called the government's new carbines "a trick to buy the puppet soldiers' loyalty" and ordered its companies to capture one for study (EV004-1).

### A scene: the first carbine, Rach Kien, 22 March 1964

Le Van Ut† had carried the same rifle for three years, a French bolt-action gun with a stock his father had rewired, and he knew it the way he knew his own feet. Five rounds, then the bolt, then five more if he had them. On the morning of the ambush he had nine.

The district company had lain since before light in the cane along the Rach Kien road, and the order from the committee was specific: kill if they must, but bring back one of the new rifles. When the government squad came along the road in the open, the company's machine gun opened from the far end of the cane, and Ut fired his five and worked the bolt and fired again, and the soldiers on the road did not go down the way soldiers usually went down. They went off the road into the ditch and fired back at once, short bursts, and they kept firing while he was still reloading. He heard the difference before he understood it: the government fire did not stop to reload.

It was over in a few minutes. The squad pulled back along the ditch toward the post, and one man stayed on the road. Ut reached him first. The rifle under the dead soldier was short and black and lighter than his own, and there was a little window on top of it. When he lifted it to his eye in the bright morning there was a red dot floating in the glass, sitting on whatever he looked at. The curved magazine held more rounds than he had fired all year, and the cartridges in it were smaller than his.

He carried it back to the company commander wrapped in a rice sack, as he had been told. The commander turned it over for a long time and then said what Ut had already worked out on the road: they would need these men's bullets to use it.

The scene shows the gap the rearmament opened: a guerrilla with a five-shot bolt-action rifle against a squad that kept firing without a pause. It also shows the first cost: every carbine the Front took came with a sight that ran for years on a battery and a need for the Republic's own ammunition (F004-7, F004-11).

### At the post wall

At the post wall the change was decisive in the first year. Of the posts in the held belt that had their PF platoon and a reaction force within an hour, the record puts about nine in ten holding with the rifles against about four in five on the old weapons. With the radio and the territorial course behind the rifles, it puts the figure at about nineteen in twenty, the combined judgment that revision R05 set in place of the separate estimates (EV002-2) [X-009]. The outposts kept the BAR as their automatic weapon: the squad gun and the marksman stayed with the regulars (EV004-1, E04).

### A scene: Long Huu, 17 November 1964

Corporal Pham Van Tho had made his men fire the new carbines until the dots sat where they looked, in March, on the range at the edge of the paddy, and he had made them do it again in July when two of them had knocked their sights against the post wall. At the Ben Tre centre the instructors had taught him three things he repeated until the platoon was sick of them: fire in pairs, one man shooting while the other changes magazines; never both empty at once; and keep a third of the ammunition for the second rush, because there is always a second rush.

At 0140 he heard the wire. The flare showed men on the bund, a lot of them, coming up out of the paddy in a line with the water shining on their legs. His BAR gunner on the corner opened first, the heavy steady thud of the old Browning, and then the carbines along the wall, and Tho watched the pairs do what he had made them do. One man fired; the other knelt, dropped his magazine, slapped in a fresh one, and came up firing as his partner went down to reload. The fire along the wall never stopped. In the flare light the line on the bund broke up into men lying down and men going back.

The radio operator was already calling. Tho heard him give the post's name and the words for an attack, and heard the district answer. He counted magazines along the wall in the dark by touch. When the second rush came, smaller and slower, there were still enough to meet it, and it did not reach the bund. Two of his men were hit on the wall, and the ones beside them did what the course had taught and put the tourniquets on high and tight. The boats came up the Ham Luong at 0320. Both wounded men were alive.

The scene shows the outpost's margin in this war: a rifle with thirty rounds and a fast sight, fired in pairs by men trained to keep ammunition for the second assault, beside a radio that brought help. The record credits the carbine, the radio and the course together, and does not separate them (EV002-2).

### The enemy's answer and the main-force battles

The Front learned faster than MACV expected. From December 1964 its district companies stopped assaulting posts with platoons. They went for the posts settled without platoons, the constables on the roads, the CIDG camps and the militia with the handed-down Garands. Against posts that held they used the 60mm mortar from 300 metres and the mine on the path to the morning market (F004-1, F004-2). About two-thirds of the constables killed in 1965 died outside their posts [X-004].

In the main-force battles the squad weapons changed the losses and not the results. The record's restated figures, set once by revision R05 with each provision's share named, are these:

| Battle | Enemy and his weapons | What the new squad weapons did | Losses, this war against history | Source |
|---|---|---|---|---|
| Binh Gia, 31 Dec 1964 | 271st Regiment in the rubber at 20–40 m with Type 56s, SKSs, RPDs and recoilless rifles | Three squad guns a platoon put a base of fire into the trees; the 4th Marine Battalion closed into two perimeters | about 50–60 killed against 122 | (EV000-9) [X-004] [X-010] |
| Ba Gia, May 1965 | 40th Battalion's machine-gun teams | Marksmen killed them at 300–400 m under illumination; about 230 weapons lost, mostly carbines with sights | a defeat at a smaller price | (EV000-17) [X-004] |
| Dong Xoai, 9–13 Jun 1965 | 272nd and 271st Regiments | The 7th Airborne's surviving companies turned their squad guns into the rubber; about 290 of 470 reached Thuan Loi against about 150 | allied dead about 230–240 against 416, of which the carbines and squad guns account for about 115 | (EV000-18) [X-015] |

Each is still a defeat, because the enemy chose the field and the corps fed its reliefs in piecemeal. Where the rearmament did not reach, nothing changed. At Nam Dong the CIDG strikers carried the carbines and BARs they had always carried, more than 100 deserted or went over, and the inner perimeter of Americans and Nungs held (EVCP01-3) [H4]. At Song Be the Rangers, with carbines and squad guns since February 1964, took their losses in the first hour to mortars, recoilless rifles and sappers inside the wire, which no rifle reaches (EVCP01-3). By the end of 1965 the Front held between 10,000 and 30,000 of the Republic's new carbines, the best rifles any guerrilla in the country carried (F004-7) [X-004].

The pistol's first season, 1964–65, was paid for at the bottom of the war. The light used as a torch sprang ambushes on its owners, about 100–120 more negligent discharges happened at the holster in 1964 than history's, and by the end of 1965 about 1,000–1,200 Glocks were with the Front, taken from overrun posts, killed officials and deserters (EV016-1, EV002-2, F016-7, F016-14) [X-016]. One of them, taken at Long Dinh in October 1964, killed the district chief of Cai Be in his bedroom in March 1966 (EV002-3). Every pistol lost went to the Front's security sections, and it changed the manner of their killings, not their number (POS016-2).

**At CP06.** At Ba Gia in July 1965 the 1st Battalion, 51st Regiment, warned by an orbit, fought from a ridge rather than in column and lost about 180 weapons rather than 384 (EV000-17). On the monsoon coast Tam Quan held on 14–15 December 1964 under four DAPs from Qui Nhon flying below the cloud (EV015-1).

## P2 · Phase II — The main force war (Aug 1965 – Dec 1967)

The American rifleman arrived in this phase, and what he carried is the clearest difference from history. History's American infantry landed with the M14 and took the M16 in 1965–67, a rifle delivered without chromed chambers, cleaning kits or instructions and on a powder that fouled it [S2]. The stoppages that followed led to a House subcommittee's hearings from May to August 1967 and to the M16A1 [S2]. In this war every American battalion landed with the M4A1 and its 2026 upper, two squad guns in every Army squad, three in every Marine squad and a marksman in each [M004]. The rest of his load was history's.

| The American rifle squad, 1966 | History | This war | Source |
|---|---|---|---|
| Rifleman | M14, then the early M16 | M4A1 with red dot | [S2] [M004] |
| Automatic rifleman | M14 or M16 on automatic, 20-round magazines | M249, belt-fed | [M004] |
| Grenadier | M79 | M79 | [S6] [M004] |
| Marksman | None in the squad | M110A2 with 1–6x scope | [M004] |
| Platoon machine gun | M60 | M60 | [S5] [M004] |
| Each man | M26 grenades, often a Claymore, an M72 LAW in the squad | the same | [S4] [S10] [S11] |
| Officers and gunners | M1911A1 pistol | Glock 21 with night sights and light | [S4] [M016] |

The squad gun was built for the Ia Drang and helped less there than it should have. At X-Ray, 14–16 November 1965, the perimeter held as it held historically. At Albany on 17 November the 2nd Battalion, 7th Cavalry was ambushed in column in tall grass, and the companies strung out behind the head were broken into knots of men who could not see each other at 20 metres (EV000-23). The record's restated figure for the campaign's American dead is about 165–170 against 237, of which the squad guns account for about 30 [X-R05]. The B3 Front's after-action study noted that the Americans now carried "a light machine gun in every cell", so the assault must be made from closer still, at night, or not at all (F004-10). That is the enemy reading the weapon correctly, and choosing.

### A scene: the saddle between the 881s, late April 1967

Lance Corporal Dale Kessler† lay behind a fallen tree on the saddle with the scope's illuminated reticle on a black slot in the far hillside, and waited for it to move. Below him his squad had stopped in the elephant grass, two of them down, because the slot was a bunker aperture and there was a machine gun inside it.

He had been the squad's marksman since the battalion's training at Pendleton, mostly because he had shot the best groups, and in Vietnam he had found out what the job really was. Under the trees it was nothing; the rifle was long and the magazine small, and he fought as a rifleman. Out here, in the open on the hills, it was everything. The slot was about 450 metres away. He could see the gun's barrel when it fired, a short flicker in the shadow.

He fired twice into the slot. The flicker stopped. Down the slope the squad leader's voice came up, and the riflemen started to crawl again, and the squad guns opened on the next bunker along to keep heads down while they went. Kessler shifted to the next aperture and settled.

At night, back in the perimeter, the men cleaned their carbines in the mud with a care that was mostly habit. The rifles did not jam more than the old M14s had. They did not talk about the rifles much. They talked about the bunkers, which the rifles could not touch, and which fell, one at a time, to the bombs, the eight-inch guns, the LAWs and the flamethrower.

The scene shows what the American got from the rearmament: a rifle that worked and a marksman who could reach a bunker's gunner at 400–500 metres in open country. It also shows its limit: no rifle broke a bunker, and the Hill Fights' Marine losses fell by about 30 dead, from 155 to about 125 (EVCP02-3) [X-004].

### The ARVN in the main-force war

For the ARVN the phase showed what the squad weapons did in the hands of trained men under schooled sergeants. Historically the ARVN fought these years with the Garand, the carbine and the BAR, against an enemy carrying the AK-47 and the RPD, and Westmoreland asked repeatedly for M16s for it [S1]. In this war its squads had carried the carbine, the belt-fed gun and the marksman since 1964.

### A scene: Hau My, 16 November 1966

Sergeant First Class Tran Van Loc was four men behind the captain on the canal dike when the tree line on the left opened, and he saw the captain go down in the first burst. The fire came from two directions at once, the left and the front, in an L, and between the long bursts of the machine guns on the arms he heard the heavier crack of the recoilless rifle at the corner. The two forward platoon leaders were hit in the next minute. There was nobody above him.

He had been taught what to do, and so had the six young sergeants and corporals who led his squads, and he did not have to shout most of it. The squads went off the dike on the right, the side away from the long arm, into the water and the mud. Each squad leader put his belt-fed gun on the edge of the dike and turned it on the tree line, and the guns fired in long, steady bursts while the riflemen crawled. The marksmen did not fire; it was 50 metres to the trees and there was nothing to aim at but the muzzle flashes.

Loc took the radio from the captain's operator. He gave the battalion the company's position the way the senior course had drilled it, in a form the gunners could plot, and called the battery at Cai Be onto the tree line 150 metres beyond his own men. Then he waited, counting belts. The first rounds came eleven minutes after the ambush opened, walking into the trees, and then the carriers came up the next dike, and the fire from the tree line slackened and stopped. The enemy battalion had gone back into the flooded reeds.

Fourteen of the company were dead. Every rifle, every squad gun and the radio came off the dike with the living.

The scene shows the squad gun at its best: a base of fire that held the enemy in contact while the rest of the system, the radio and the guns, arrived. On the historical course the record expects 40–60 dead and the guns and the radio left on the dike (EV010-3) [X-010].

### The territorials, the leak and the enemy's turn to the mine

At Bau Bang on 21 May 1966 two RF companies riding trucks on Route 13 met the 272nd Regiment's ambush, got off on the side away from the fire, returned it in pairs from the ditch, and the rear company put its BARs into the tree line in the first two minutes (EV007-3) [X-009]. The RF lost about 32 dead rather than about 40. Erratum E04 and revision R04 corrected this event and STILL WATER's cordons (now part of EVR05-3): the Regional Forces never drew the squad gun. The correction sharpens the point. The RF losses fell because of the territorial course, not the weapon [M009].

The rearmed territorials were good enough to be borrowed. In April 1966 IV Corps formed 34 RF companies of Chuong Thien, Ba Xuyen and Bac Lieu into mobile groups for the U Minh. Behind them 23 PF outposts and six police posts fell between May and August, against seven outposts in the same months of 1965, and about 300 weapons were lost, most of them carbines (EV004-2) [X-004].

The weapons also became evidence. Every crate under IRON GATE carried its lot number, and every carbine and sight a serial on the muster roll (F004-14). On 12 July 1966 a 9th Division company picked up about 900 bright 5.56mm cases behind a VC firing position near Cao Lanh, all of one lot that Captain Robert Halloran's own battalion had drawn in May. The Commission traced about 1.4 million rounds from the Sa Dec ammunition supply point to two Cholon dealers and a Front purchasing agent at about 18 piasters a round, and seven men were convicted in March 1967 (EV004-3) [X-004]. The leak moved rather than stopped, and the Front's agents paid more for untraceable Chinese 7.62mm than for the Republic's 5.56mm.

The enemy's biggest decision about the area in this phase was his own. The Quang Da Special Zone's directive for 1966 concluded that its companies lost more than they gained in firefights with units that returned aimed fire in the first seconds. It ordered every lowland guerrilla platoon to make mines and booby traps its principal work (EV009-2) [X-009]. In Dien Ban the 1st Battalion, 26th Marines lost about two-thirds of its dead to devices in its first year, against about two-fifths before the directive. The rifles had won the firefight, and the enemy stopped offering it. In Hanoi in the spring of 1967 a study group of the General Staff concluded that the ARVN, "re-equipped from the first year with American automatic weapons of a new type", no longer broke in close combat; its officers were arrested in December for reasons unconnected with the study, and the offensive was planned on the assumption that the ARVN would dissolve (EV000-37) [X-004].

By the autumn of 1967 every VC battalion had been re-equipped with Soviet-design weapons, the AK-47 and the B40 among them [S4]. The SKS passed down to the guerrillas, and the K-50 stayed with couriers and cadres [S3] [S14].

In 1966–67 the light did its work in two places the study's other weapons never reached. The tunnel teams of Cu Chi went down able to see what they were shooting at and lost about a third fewer men, and about 10–15 fewer Americans died in 1967 (EVCP05-2) [X-016]. At the night check the constable lit the face at the door before he decided, and about 150–200 fewer civilians a year were shot by mistake while more cadres were taken alive at their doors, about 25–35 a year of them listed cadre of district rank or above (EVCP05-2, POS016-1) [X-CP05]. Memorandum 017 changed nothing in either army's small arms. The Activity's own men carried their 2026 weapons in the few close-target reconnaissances and raids they joined, no event turned on them, and three of them were killed in 1967, two at An Ninh Tay on 15 March and one by a mine west of Trang Bang on 27 October (EVCP05-1).

**At CP06.** The weapons did not change; where they were used did. Posts within reach of the guns and an orbit held more often and their reliefs came sooner, since a relief that knew its road was clear moved at once and one that knew it was not stopped short (EV008-4); the Front took seven posts in Binh Dinh in November–December 1966 instead of about eleven, under the DAPs' cloud flying (EV015-4). At the Ia Drang the 2nd Battalion, 5th Cavalry was landed 6 km inside Cambodia on 19 November 1965 and caught the 33rd Regiment's rear at the foot of the Chu Pong, at a cost of 17 American dead, and the campaign's American dead are about 162–175 against history's 237 (EV000-23). In 1966 there were 45 pursuits in III and II Corps, about half of them fights; the Marines' two crossings of the Ben Hai cost 25 dead and were not repeated (EV021-5). On the Cu Mong pass a convoy's escort fought for forty minutes with its own weapons because no eye was overhead (EV019-2).

## P3 · Phase III — Tet and its aftermath (Jan 1968 – Dec 1968)

Tet tested the margin at scale, and it showed most plainly in the district towns. Historically the first wave penetrated nearly all of the 64–72 district towns it attacked; in this war the attackers got inside about two-thirds (EV000-42) [X-004]. At Cai Lay on 31 January the 311th RF Company held the district compound all night against a battalion of the 261st with its carbines and one squad gun lent by the 7th Division. It fired in pairs and kept ammunition for the second rush, and at 0600 it still had a third of its basic load (EV000-42) [X-009]. The record puts the ARVN's killed in the first wave at about 2,150 against 2,788, and credits the rifles with about 290 of the difference (EV000-42) [X-004].

At Hue the squad weapons made the city cheaper to retake and no faster. The Marines had two or three squad guns in each squad and a marksman who could put rounds into an upper-floor window at 200 metres from cover (EV000-44) [X-004]. What took the blocks was what took them historically: 106mm recoilless rifles, the Ontos, gas, grenades and men going through walls. The record puts the dead at about 370 ARVN and 200 American against 458 and 250, of which the rifles account for about 85 [X-R05].

Historically 1968 was the year the ARVN was rearmed. By mid-1968 every ARVN infantry battalion carried the M16, the M60, the M79 and the LAW [S1]. The general mobilisation of June 1968 is where history's rearmament ran out of rifles: the RF and PF raised that summer drew carbines and Garands and waited until 1969 (EV000-51) [S1]. In this war about 260,000 carbines were already in the depots at Long Binh and Da Nang by June, and the new RF companies and PF platoons drew them from their first month (EV000-51) [X-004]. The old weapons went, with the Garands the Combat Youth already held, to the new People's Self-Defense Force, whose members had a few days of instruction from the district chiefs.

The enemy's third offensive went exactly there. COSVN's Military Affairs Committee ordered its subregions to avoid the RF and PF posts that had held in February and May and to strike the new self-defence groups (EV009-4) [X-009]. From 17–18 August through September the local-force companies attacked about 30 groups in Duc Hue and Trang Bang and overran about two-thirds. Across Hau Nghia, Long An and Dinh Tuong about 600–900 members were killed and about 1,500–2,000 of their weapons taken, almost all of them Garands and carbines of 1950 (EV009-4) [X-009].

### A scene: a hamlet gate near Rach Kien, 2–3 September 1968

Truong Van Hoa† taught the second and third grades, and since July he had also been the leader of the hamlet's self-defence group, because he could read the instructions. The group was Hoa, some farmers and their older sons. They had a handful of Garands, a few carbines and a box of clips, and Hoa had learned from the district's three days of instruction how to load the Garand: you pressed the clip of eight down into the rifle until the bolt slammed forward, and you kept your thumb out of the way. After the eighth round the empty clip flew out with a ring you could hear across a paddy. Everyone knew that sound, including the men who came at night.

The PF corporal from the post at the canal bridge had come out one evening in August and shown him something the district had not. He showed him the flare, how to hold it and fire it straight up, and he said: when you fire it, we come. Do not shoot at the paddy when we come across it.

They came at about one in the morning, from two sides. Hoa heard firing from the far end of the hamlet, rapid and continuous, more rounds in a minute than his group had fired all summer, and then the boy beside him at the gate fired his Garand eight times very fast and the clip pinged out, and somebody in the dark laughed. Hoa fired the flare. It went up red over the hamlet and hung there.

He did not know how long it was. Afterwards they told him sixteen minutes. He saw the PF platoon come across the paddy in the light of their own flares in pairs, one pair running while the other fired, the carbines crackling in short strings, the old Browning thudding from the dike. The attackers at the gate turned to face them and then were gone into the dark. Two of his group were dead. Four were wounded, and the PF soldiers knelt beside them with tourniquets and did not leave until the bleeding stopped.

The scene shows the line IRON GATE drew in 1964, between the rearmed and the handed-down, as the line the enemy fought along in 1968. The trained platoon with modern carbines could not arm the self-defence group, but it could come to its call, and in Long An after 24 October that became the province's rule (EV009-4) [X-010].

The phase ends with the gap closing from history's side. By 1968 the PAVN carried the AK-47 throughout its infantry, and the guerrilla and local forces were moving from the SKS and captured weapons toward the AK as the North's supply allowed [S3]. In this war they also carried the carbines they had taken, and fired whatever 5.56mm the leak and the battlefield gave them.

## P4 · Phase IV — Vietnamization and drawdown (Jan 1969 – Dec 1971)

Phase IV is the phase in which the area stops being a difference, and the record says so plainly. Memorandum 004's null for the phase reads that "the rearmament does not bite in Phase IV because the historical army catches up with it here" [M004]. Historically the Improvement and Modernization programme of 1969 completed the RVNAF's rearmament: the M16 for the regulars and then the territorials, with the M60, the M79 and the LAW, and about 350 mobile advisory teams to help the territorials use them [S1]. In this war CP04 made that event (EV000-56) say what the programme bought instead: no new rifle, but replacement carbines and sights, M855A1 for the territorial expansion, and M60s [X-CP04].

| The squad in 1970 | ARVN, history | ARVN, this war | RF and PF, history | RF and PF, this war |
|---|---|---|---|---|
| Rifle | M16A1 | M4A1 with red dot, carried since 1964 | M16A1, drawn in 1969 | M4A1, carried since 1964 |
| Automatic weapon | M16A1 on automatic; M60 in the platoon | M249 in each squad; M60 in the platoon | M16A1 on automatic; some M60s | BAR, and M60s from the programme |
| Grenade launcher | M79 | M79 | M79 | M79 |
| Marksman | None | M110A2 in each squad | None | None |
| Anti-armour | M72 LAW | M72 LAW | M72 LAW | M72 LAW |
| Source | [S1] | [M004] [X-CP04] | [S1] | [M004] [X-CP04] |

What remained of the margin was what memorandum 004 named: the squad gun, the marksman and practice (POS004-2). The American squad of 1969 differed from history's mainly in the same two weapons, since the historical M16A1 of 1969 was a reliable rifle [S2]. From 1969 history's American grenadier carried the M203 under his M16A1 [S6]; whether this war's grenadier did the same on the new carbine, or kept the M79, the record does not say (Q-7).

The incursion into Cambodia in May 1970 and Lam Son 719 in February–March 1971 were decided by the frontier constraints, command failures and Washington's timetable. The record holds no event in which a squad weapon changed either, and this study finds none [M004]. That is why this phase has no scene: a scene must tell a moment the record holds, and the record holds no small-arms moment in these three years. The area's activity was below the battles. In 1970–71 the territorial post's call for fire passed from American to Vietnamese guns (EV004-2, EV008-7), and from 1969 the VNAF's AC-130U wing answered the posts the American gunships had answered (EV015-6). The study holds the territorial posts a few points above history in 1971 when the rifle no longer is, because the margin had moved from the man on the wall to what he could call.

The enemy's rifles in the phase were his historical ones. By 1970 the communist inventory was mostly standardised on the 7.62x39mm family even at the village guerrilla level [S3]. A guerrilla platoon with captured carbines depended on the Republic's ammunition; a local force that could draw 7.62x39mm from the North, as it could by 1970, had less reason to keep them [S3] [E: the Front's ammunition supply after 1968]. The record does not say how many of the carbines taken in 1964–68 were still in use (Q-4).

American infantry strength fell from the 1968–69 peak through 1971, and with it the share of the small-arms war that was American. Nothing in the record shows a small-arms difference in the American battles of the drawdown that history's M16A1 would not also have produced.

**At CP06.** The Vietnamese Gray Eagle companies kept the orbits over the withdrawals the infantry engaged through the drawdown (EV018-7), and the Navy's raid force carried its own 2026 weapons, which none of the user's replacements touched and none of which passed to the RVNAF or the LDNN (F024-14).

## P5 · Phase V — The Easter Offensive and Linebacker (Jan 1972 – Dec 1972)

The Easter Offensive was decided by armour, artillery, B-52s and the quality of corps command, and the rifle touches none of them. Memorandum 004's null for the phase is the record's judgment and this study endorses it. Quang Tri fell because its defence collapsed at the top; An Loc and Kontum held because the bombers held them [M004]. By 1972 the historical ARVN carried the M16 and the M60, and the gap left was too narrow to change any battle's result.

The individual weapons that mattered in 1972 were the ones this war never replaced. The PAVN brought its divisions south with tanks, the B41 against bunkers and vehicles, the SA-7 against aircraft and the 12.7mm and 14.5mm machine guns in numbers [H]. Against the tanks the ARVN infantryman had the M72 LAW, a weapon both wars gave him, and from 1972 the TOW [S4] [S10].

### A scene: An Loc, 13 April 1972

Private First Class Nguyen Van Danh† had carried two LAWs since the siege began, strapped across his pack, because the sergeant said someone had to and Danh was strong. He had fired one once on a range at Lai Khe. You pulled the pins, pulled the tube out to its full length so the sight popped up, put it on your shoulder, checked behind you, and squeezed the rubber bar on top. Then you threw the tube away. There was nothing to reload.

On the morning of the 13th he heard engines in the north of the town, which was a sound none of them had heard from the enemy before. Then the shelling lifted, and a tank came down the street between the broken shophouses, slowly, its turret turning, with infantry behind it and nobody in front of it but the 5th Division.

His squad was in the ruins of a pharmacy at a corner, and the tank came on to within about fifty metres. The carbines were no use against it; he heard the rounds strike it and whine away. The squad gun fired at the infantry behind it, and the infantry went to ground in the doorways. Danh's sergeant pointed at him and then at the tank, and Danh crawled to the window, extended the first tube with hands that would not quite work, and fired. The rocket went low and burst on the street. He threw the tube down, extended the second, made himself breathe, and fired into the tank's side where the tracks met the hull.

It stopped. Smoke came out of it, then a man, who ran. By the afternoon the division's battalions were forming teams of men with LAWs to hunt tanks in the streets, and Danh's sergeant put his name on one.

The scene shows the area's honest place in 1972: the weapon that stopped the first armoured assault at An Loc was a one-shot rocket both wars issued, not anything this war changed (EV000-76) [H65]. The town itself was held from the air.

For the territorials the year is barely in the record. The posts of the Delta and the Saigon belt fought the Front's local forces as they had in 1971, with the call for fire and the gunships behind them, and the study carries its 1971 range for the posts unchanged at low confidence rather than invent a movement. That is a gap in the area's record, not a quiet year.

The American soldier left the area in 1972, when the last American ground combat units departed in August [H]. History's American dead by hostile action in 1972 were about 300 [H40]. The record does not adjust the figure, and no small-arms difference would show in it.

## P6 · Phase VI — Paris, the endgame, and 1975 (Jan 1973 – Dec 1975)

Phase VI is where memorandum 004's counter-directional finding came due. The ARVN had been built for ten years around the belt-fed gun and the 30-round magazine, four years longer than the historical army (F004-15). On 25 January 1974 supplies of ammunition and fuel were cut, and the Joint General Staff's directive of February limited each squad to its basic load for a month. The squad gun went first, at about 200 rounds a gun a month, which an M249 fires at the rapid rate in two minutes (EV000-89) [X-004]. The marksmen, whose match 7.62mm had its own line, were rationed harder still, and by the summer about half the M110A2s in I and II Corps were in arms rooms (EV000-89) [X-004].

| The squad's ammunition in 1974 | Figure | Source |
|---|---|---|
| Squad gun's ration from February 1974 | about 200 rounds a month | (EV000-89) [X-004] |
| Squad gun's ration from March 1974, with the Bien Hoa arsenal's rounds | about 400 rounds a month | (EV000-89) [X-008] |
| Share of RVNAF 5.56mm and 7.62mm loaded at Bien Hoa | about two-fifths, with imported propellant | (EV000-89) [X-008] |
| Linked 5.56mm hoarded by the 1st, 2nd and 3rd Divisions by the end of 1974 | about 9 million rounds | (EV000-89) [X-004] |
| Fiscal 1975 military aid | about $950 million against history's $700 million | (EV000-89) [X-011] |

Battalion commanders who had learned to break contacts with the squad gun's volume found that the ration let them do it about twice a month. The infantry, rather than fight with aimed rifle fire as its fathers had with the Garand, avoided contacts it could not break with volume (EV000-89) [X-004]. Whether Bien Hoa loaded the M855A1 of the provision or a simpler ball round, the record does not say (Q-5).

### A scene: Hill 1062, a night in September 1974

Corporal Vo Thanh Liem† had one belt for the night. It lay coiled in its pouch beside the gun, two hundred rounds, and the platoon sergeant had said it twice at dusk so that nobody could say afterwards he had not heard: one belt each, and the next resupply when it comes.

Liem had carried the squad gun for four years. He had been taught on it, and then he had been taught by it, in fights where the way out was to put a long burst into the trees and keep it there while the squad moved. He knew how fast it went. At the rapid rate a belt lasted two minutes.

During the day the marksman, Thang, had lain behind the rocks at the crest and fired across the valley at men on the facing slope, five or six hundred metres off, the spotters who called the enemy's guns, and twice Liem had seen a figure on the far slope drop and not get up. In the afternoon the shelling came anyway, big guns from somewhere beyond the hills, and the battalion's own guns answered a few rounds at a time, rationed like everything else.

The first assault came after midnight. Liem heard them on the slope below and waited, because the sergeant's hand was on his shoulder, and when the hand squeezed he fired short bursts, five rounds, six, at the shapes in the flare light, and the riflemen beside him fired single shots. It went against everything the gun had taught him. The assault went back. The second came an hour later, and by the end of it he could feel through the pouch that the belt was more than half gone. When the third came near dawn he fired the last of it in bursts of three and then picked up his carbine.

They held the crest. In the morning they carried the wounded down the back of the hill, and the enemy's guns, which nobody had rationed, began again.

The scene shows the 1974 cost of a decade's habit: a squad built to fight by volume, holding a crest on a belt a night while the enemy's 130mm guns and 122mm rockets were not rationed (EV000-91) [X-004]. The weapons were better than the PAVN's in every fight of the year, and it mattered less than at any time since 1964.

### The last campaign and the end of the area

The record judges that the domestic rounds, the radios and the larger appropriation together saved perhaps 2,500–6,500 of the 30,000 South Vietnamese killed in 1974 [H71]; the small arms are inside that judgment and not separable from it (EV000-91) [X-008] [X-011]. In the territorial war of 1973–74 the post's carbine was by then equal to history's M16; what held 46 of 64 attacked canal posts in Chuong Thien in the spring of 1974 was the call for fire and the Vietnamese gunship (EV015-8) [X-015].

The last campaign took the area's material with it in the north and left it in the south. The 2nd Division in Quang Ngai and Quang Tin came apart in late March 1975, and its squad guns, marksman's rifles and hoard went to the PAVN 2nd Division and 52nd Brigade. The 1st Division's hoard at Hue, about 3 million rounds of linked 5.56mm, was destroyed in place on 17 April when Truong withdrew Hue's garrison (EV000-94) [X-011]. At Pleiku on 2 and 5 April the 44th Regiment's and the 4th Ranger Group's squads broke the 320A's assault battalions on open ground with the squad guns fed (EV000-95) [X-011]. Xuan Loc was not attacked; the 18th Division held it through the rains with its squads, its marksmen and the ammunition the Long Binh depot could send (EV000-96). Checkpoint CP04 reversed the old position that the hoards were lost in a March collapse that this war no longer has (REVCP04-1).

At the end of 1975 the Republic holds III and IV Corps and the coast from Nha Trang south, with the Bien Hoa arsenal loading its rifle and squad-gun cartridges, and an infantry that has carried better individual weapons than its enemy for twelve years. Five PAVN corps are assembled against it, and its fall is expected between February and May 1976 (EV011-3). The area's last word is the record's first: the rifle acts only in a contact, and the enemy still chooses most contacts.

The pistol's light lived on two 123A lithium cells, and the record does not say where those came from after 1973. The battery works at Bien Hoa made dry cells and storage batteries, not lithium primaries, and steel containers in the sun shorten a lithium cell's shelf life (CP05 Part 1 §3). A constable's light in 1974–75 is therefore a question the record cannot answer, and it is carried in G-20 beside the gunship's spares and the optics' batteries.

**At CP06.** From mid-1966 the arsenal's small-arms cartridges were filled with Vietnamese ball powder and its grenades and mortar rounds with Vietnamese TNT and Composition B, so that the ration of 1974 fell on fuzes and cotton linter rather than powder, and the squad gun's monthly allowance stood near the 1973 level (EV000-89, F023-7). The Works' TNT also leaked: about a third of the three tonnes found in Group 10's Rung Sat caches in January 1974 bore its lot marks (EV023-2). In the rice war of Chuong Thien about 49 of 64 attacked posts held (EV015-8).

## P7 · Phase VII — The offensive of 1976 (Jan 1976 – Jun 1976)

The weapons of 1976 were the weapons of 1975, and the rounds were the Republic's own until the last fortnight. The M4A1 with its red dot, the M249 in every ARVN squad and the M110A2 in the marksman's hands, the TOWs and M72s of the 18th Division and the carbines and BARs of the Catholic militia at Ho Nai and Gia Kiem were fed from the Bien Hoa arsenal, which filled them with the Works' powder and ran three shifts until 22 April, when its workers' families joined the road out of Long Binh (EV011-3, EVCP06-7, EVCP06-8) [X-CP06]. No unit of the belt ran short of small-arms rounds before it broke. What failed was the men's will to stay in the line once their families were on the road, not the weapon in their hands.

Xuan Loc was the one fight of the campaign that turned on the infantry's weapons. Three armoured assaults on 11, 14 and 19 March failed short of the town, the A-29Cs taking the tanks forming in the open and the division's TOWs and M72s taking those that reached its edge (EVCP06-7) [X-CP06]. The 4th Corps' infantry came into the town behind its tanks and met M249s firing from bunkers stocked with nine months' rounds from Long Binh.

| | The 18th Division at Xuan Loc, March 1976 (this war) | The 18th Division at Xuan Loc, April 1975 (history) |
|---|---|---|
| Rifle and squad gun | M4A1 with red dot; M249 in every squad (P004a, P004c) | M16A1; M60 per platoon [H] |
| Anti-armour | TOW, M72, and A-29Cs overhead | TOW, M72; VNAF bombing from height [H] |
| Rounds | Nine months' stock from Long Binh, filled at Bien Hoa | Short, after the northern hoards were abandoned [H76] |
| Days held | Twenty-five (EVCP06-7) | Twelve [H76] |

A scene. On the morning of 14 March the squad gunner in the bunker below the Xuan Loc church tower watched the second T-54 stop where the first had burned, forty metres from the wire, and the infantry behind it go to ground in the ditch along the road. He had three hundred rounds in belts and two more cans under the firing step, and he fired short bursts into the ditch until the platoon sergeant tapped his helmet and pointed at the tank's turret, which was turning. He ducked. The TOW team in the next bunker fired first. In the afternoon a truck came up the lane from Long Binh with another twenty cans and took two of the wounded back.

The campaign ended where the weapons did not decide it, in the camps and on the roads (EVCP06-8). After 3 May the stocks of III and IV Corps, which the Republic had kept when it lost the northern hoards, fell to the PAVN whole, with the arsenal that filled them (EVCP06-8, EVCP06-9) [X-CP06].

## Judgments

This re-run rewrites the study's text and judges nothing new. It re-reads every value the study holds and every headline facet ST02 judged in the chapters, and finds each consistent with the record after revision R05. It folds R05's entry into the text: R05's restated figures for Dong Xoai, the Ia Drang, Tet and Hue appear once each, with the rifles' share named, and no study-held value changes.

**Headline facets judged in the chapters by ST02 (not re-judged).**

- **ARVN.effectiveness.small_unit, P1 (+1 to +5 points, low) and P2 (+2 to +7 points, low).** Unit: % of company-and-below contacts the ARVN initiates. The Front's district companies stopped assaulting posts held by rearmed and trained platoons from December 1964 (EV002-2, F004-1), and a 7th Division company took a fight back from an ambush at Hau My (EV010-3). The ranges are small because the rifle does not decide who opens the fight (POS004-1). The P3 value of +3 to +8 was judged by an earlier work.
- **ARVN.effectiveness: binding facet combined_arms**, named by ST02 as DIRR01-3 requires; the parent is left on the ranges other works judged.
- **US.casualties, P1: 1,250–1,335 against history's 1,369 (low)**, a sum of rates and not a measurement (DIRMT01-2).

**Headline facets left unjudged, and why.**

- **ARVN.effectiveness.small_unit, P4–P6.** From 1969 history's army carried the same class of rifle. The record holds no small-unit event in 1969–72 that measures initiation, and the 1974 events show an army avoiding contacts it could not break under the ration, which the record does not quantify.
- **ARVN.effectiveness.night_ops, every phase.** The red dot can be seen in the dark and the target cannot, and the force had no night-vision devices (P004a negative specification). Nothing in the record measures the share of ARVN ambushes and patrols conducted at night.
- **ARVN.effectiveness.anti_armor, every phase.** Its unit is the share of PAVN armoured attacks stopped without US air. The only small-arms evidence is An Loc's first assault, stopped by the LAW, a weapon both wars carried (EV000-76); the siege was decided from the air, so the event cannot carry a range on this facet.
- **ARVN.effectiveness.urban, every phase.** Hue is the one urban battle the area touches, and the marksmen shortened it by nothing (EV000-44).
- **ARVN.effectiveness.combined_arms, fire_coordination and mobile_defence.** Outside the area; no small-arms evidence bears on them.
- **ARVN.self_sufficiency and its facets (maintenance, logistics, fire_support, replacement).** The area bears on logistics through the ammunition dependence and the Bien Hoa cartridge line (EV000-89), on values other works judged in P3 and P6. The record holds no small-arms readiness or replacement figure.
- **ENEMY.engagement_control, P1, P4, P5.** The settled position is that small arms do not change which fights the enemy accepts (POS004-1).
- **US.casualties, P4 and P5.** History's figures are 1,380 (1971) and 300 (1972) [H40]. The record holds no event in the drawdown that shows the provisions' rates operating.

**Study-held values (unchanged from ST02 and CP04).**

- **RFPF.effectiveness and RFPF.effectiveness.outpost_defence, P1–P6**, in % of attacked outposts that hold, as a difference from history's national figure, which the record does not hold: P1 +4 to +10 (Long Huu and the held belt, EV002-2); P2 +6 to +14 (the radio, the gunship and the Dinh Tuong rule, EV008-4, EV015-1; bounded by Chuong Thien, EV004-2); P3 the same (the district towns at Tet, EV000-42); P4 and P5 +3 to +9 (history's 1969 rearmament closes the rifle gap [S1]); P6 +4 to +11 (Chuong Thien in 1974, EV015-8). All low confidence. The parent carries the facet's range because their units are the same.

**Study-held values left unjudged, and why.**

- **RFPF.effectiveness.night_patrol.** The only indicator is Cai Lay's fall of about a third in 1967, in one district, an effect of the radio rather than the rifle (EV008-4).
- **RFPF.effectiveness.reaction.** It turns on the gunship and the district gun, and belongs to a study of fire support.
- **FIX.capability.** The record shows the squad weapons changing loss rates once in contact, not the share of located main-force units engaged before they break contact (POS003-1, POS004-1).
- **VC.main_force and VC.local_force.** The record holds the Front's captured carbines (F004-7) and no strength figure that a small-arms effect could be read from.
- **INTL.communist_aid.** The area touches it only through the Type 56 cargoes of 1964 (EV003-1), with no figure.

**Values carried at CP06.** The seven since-entries of memoranda 018–024 are folded and their value lines carried, each later entry superseding an earlier one for the same variable and phase. *FIX.capability* in P2 is narrowed under A12b to +8..+10 points around memorandum 021's +8.1..+10.1, the shares of the orbit, the armed overwatch, the 160th and the pursuit having been reconciled at the Ia Drang in CP06 Part 1; P4 is carried at +3.5..+4.5. *RFPF.effectiveness* and its outpost defence in P2 are carried at memorandum 020's +10.6..+13 points, outpost defence binding; P6 outpost defence at +7..+10; *RFPF.effectiveness.reaction* in P2 at 0.3–0.4 hours sooner. The study judges no value in Phase VII: the Republic's territorials laid down their arms in May 1976 and no post's defence there measures them. The script's advice to re-run, given on the number of entries, is answered by the fold.

## Questions for the record

- **Q-1** · RESOLVED · erratum E04 and revision R04 corrected EV006-2 and EV007-3 to carbines and BARs; the Regional Forces never drew the M249.
- **Q-2** · RESOLVED · CP04 made EV000-56 HIST-ALT: the programme bought no new rifle in this war, and its small-arms money replaced worn carbines and sights, bought M855A1 for the territorial expansion and added M60s.
- **Q-3** · RESOLVED · CP04 reversed POS004-3 (REVCP04-1): the Hue hoard was destroyed in place on 17 April 1975, what the Highlands and Quang Ngai held went with them in April, and the stocks of III and IV Corps remain the Republic's.
- **Q-4** · STANDS · carried to the gap register under G-10: the record holds no ledger of the Republic's small arms lost after 1966, or of how long the Front kept the captured carbines once the North's 7.62x39mm reached the village level.
- **Q-5** · STANDS · carried to the gap register as G-20: whether Bien Hoa loaded the M855A1 or a simpler ball round, and whether the CompM5's batteries and the TANGO6T scopes were kept up after 1973, is untraced.
- **Q-6** · RESOLVED · erratum E05 (the user's ruling of 25 Nov 2026): the National Police and the Police Field Force keep their historical weapons, the carbine or the pump shotgun and, from memorandum 016, the Glock 21 in place of the revolver; memorandum 004's account and the chapters stand, and the constables' deaths of 1964–65 and the Front's choice of police posts as soft targets (F004-1) need no re-reading.
- **Q-7** · STANDS · CP05 settles the snipers and leaves the grenadiers. P004a replaced the line rifles and carbines, and memorandum 004 itself treats the M21 and the M40 as history's sniper rifles still serving; the record reads the provision that way, and the squad's M110A2 marksman is not a sniper. Whether history's grenadiers of 1969 carried an M203 on an adapted M4A1 or a separate weapon is in no event and decides none; it is left for a re-run.
- **Q-8** · RESOLVED · ST02's own text said the Long Huu post's BARs "had been replaced by carbines with 30-round magazines", which EV004-1 ("the outposts kept the Browning as their automatic rifle") and erratum E04 contradict; this re-run tells the night with the platoon's BAR.

Also checked and found consistent: the American historical baseline (the M14, the M16's 1966–67 failures, the 1967 subcommittee and the M16A1; EVCP02-3 against [S2]); the ARVN's historical rearmament dates (EV000-51 and memorandum 004 against [S1]); the squad-gun counts (one per ARVN squad, two per Army squad, three per Marine squad, against P004c); the marksman ranges in the events (300–800 m) against P004b's practical range; and the weapons the record gives the enemy in each event against [S3] and [S4].
- **Q-9** · CHECKPOINT · the record does not count the small arms and rounds of III and IV Corps that fell to the PAVN in May 1976, with the arsenal that made them (EVCP06-8, EVCP06-9); with Q-4 it is the ledger of the Republic's small arms the record still lacks (G-10).

## Sources

[S1] GlobalSecurity.org, "South Vietnam – New Equipment" (RVNAF equipment and modernization: the AK-47 from 1964, MACV's M16 requests of 1965–67, M16, M60, M79 and LAW to all ARVN infantry battalions by mid-1968, the RF/PF rearmament expected complete by the end of 1969, about 350 mobile advisory teams), https://www.globalsecurity.org/military/world/vietnam/rvn-af-equipment.htm
[S2] "Ichord Report: What If Congress Had Let the M16 Die?", The Armory Life (the House Armed Services Special Subcommittee on the M16 Rifle Program, formed May 1967, hearings 15 May–22 August 1967; findings on ball powder, the unchromed chamber, missing cleaning kits; the M16A1), https://www.thearmorylife.com/ichord-report-congress-m16/ ; the report itself at https://archive.org/details/M16IchordReport1/mode/2up
[S3] Wikipedia, "NLF and PAVN logistics and equipment" (the early mixed inventory of French, captured and Chinese weapons; PAVN refitting with the AK-47; the SKS passed to guerrillas; the RPD; RPG-2/B40 and RPG-7/B41; the M1 carbine as a common weapon captured from the ARVN; the inventory mostly standardized by 1970 even at village level), https://en.wikipedia.org/wiki/NLF_and_PAVN_logistics_and_equipment
[S4] Wikipedia, "List of weapons of the Vietnam War" (users and dates of the M14, M16 and M16A1, M21 and M40, M1911A1 and revolvers, M3 and Thompson, Ithaca 37, Remington 870 and Stevens 77E with about 70,000 procured, M60, BAR, M1919, M79 and M203, rifle grenades, M26 grenade, Claymore and M14 and M16 mines, M72, bazookas and recoilless rifles, TOW from 1972; South Vietnamese militias' MAS-36, MAT-49 and FM 24/29; early VC home-made weapons; all VC battalions re-equipped with the AK-47 and RPG-2 by autumn 1967; the K-50M), https://en.wikipedia.org/wiki/List_of_weapons_of_the_Vietnam_War
[S5] Wikipedia, "M60 machine gun" (10.5 kg, 7.62x51mm, 550–650 rounds a minute, effective range 1,100 m, belt-fed; service from 1960), https://en.wikipedia.org/wiki/M60_machine_gun
[S6] Wikipedia, "M79 grenade launcher" (40x46mm, 2.7 kg empty, effective range 350 m, single-shot break-action; adopted 1960; one grenadier per Army fire team and per Marine squad; the M203 standardised in 1969), https://en.wikipedia.org/wiki/M79_grenade_launcher
[S7] Wikipedia, "AK-47" (7.62x39mm, 3.47 kg without magazine, 600 rounds a minute cyclic, effective range 350 m, 30-round magazine), https://en.wikipedia.org/wiki/AK-47
[S8] Wikipedia, "SKS" (7.62x39mm, 3.85 kg, 10-round fixed magazine loaded by stripper clip, effective range 400 m; the Chinese Type 56 carbine; fibreglass stocks made for Vietnam; one of the Viet Cong's primary arms), https://en.wikipedia.org/wiki/SKS
[S9] Wikipedia, "M1918 Browning Automatic Rifle" (M1918A2: 8.8 kg, .30-06, 20-round magazine, two rates of fire; supplied to the ARVN and Montagnards as surplus), https://en.wikipedia.org/wiki/M1918_Browning_Automatic_Rifle
[S10] Wikipedia, "M72 LAW" (66mm, 2.5 kg, effective range 200 m, penetration 200–300 mm by model, adopted 1963; South Vietnam an operator; captured launchers used by the PAVN), https://en.wikipedia.org/wiki/M72_LAW
[S11] Wikipedia, "M18 Claymore mine" (about 700 steel balls in front of C-4, 60-degree arc, optimum effect at 50 m, command-detonated; the M18A1 in Vietnam from 1966; North Vietnamese MDH-C40 copy), https://en.wikipedia.org/wiki/M18_Claymore_mine
[S12] Shelby L. Stanton, *Special Forces at War: An Illustrated History, Southeast Asia 1957–1975* (Montagnard strikers with carbines and Browning automatic rifles, 1963; camp machine guns and rocket launchers; the M16 reaching the CIDG only late in the war), online copy at https://cristoraul.org/ENGLISH/readinghall/pdf-library/Universal-History/1957-1975_Special-Forces-at-War-SoutheastAsia.pdf
[S13] Wikipedia, "RPD machine gun" (7.62x39mm, 7.4 kg, 650–750 rounds a minute, 100-round belt in a drum; with the Chinese Type 56, the standard light machine gun of the VC and PAVN), https://en.wikipedia.org/wiki/RPD_machine_gun
[S14] Wikipedia, "K-50M" (a North Vietnamese modification of the Chinese copy of the PPSh-41, 7.62x25mm, 35-round box or 71-round drum, 3.4 kg, made 1958–64; PPSh-41 effective range 150–200 m), https://en.wikipedia.org/wiki/K-50M
[S15] Wikipedia, "RPG-2" (40mm tube, 80–82mm warhead, effective range 100–150 m, up to about 180 mm of armour; the Vietnamese B40), https://en.wikipedia.org/wiki/RPG-2

## Since this study

### Memo 025 — Modern permethrin-treated uniforms and camouflage, and modern boots and socks, for US forces and the ARVN, RF, PF and CIDG · 2026-12-02
<!-- since 025 -->
Memorandum 025 (2 December 2026) changes what every American and Vietnamese infantryman wore, not what he carried. From 1 January 1964 every American in the country and every soldier of the ARVN, the Regional and Popular Forces and the CIDG wore the 2026 hot-weather uniform in MultiCam Tropic, factory-treated with permethrin, and the 2026 Jungle Combat Boot with merino-nylon socks, issued under IRON GATE's rule and the muster count (EV025-1) [M025·S1] [M025·S11]. The ARVN's boot on Japanese lasts and history's rotting leather boots of 1965–66 are gone. The boot bought a day in the Delta's water and no more (EV025-2), the cloth cut the forest units' malaria by a quarter to a third (EV025-4), the tread taught the Dien Ban guerrillas where the PF crossed the dikes until the platoons went barefoot again (EV009-2), and from February 1974 the Republic kept the boot for its infantry and Regional Forces, made a canvas boot for its Popular Forces and sewed untreated cotton (EV025-6). The ARVN's strength present (ARVN.self_sufficiency.replacement) and night operations (ARVN.effectiveness.night_ops) are judged in the chapters.
- value · RFPF.effectiveness.night_patrol · P2 · Δ0.7..0.9 · low · night ambushes and patrols a month per PF platoon by the end of 1967 against history's, about 3,400–4,300 more a month nationally: bites cut in the platoon that sleeps beside the paddy and sound feet for the next night, only where the leader sends the platoon out (F025-2)
- value · FIX.capability · P2 · Δ8.5..10.7 · low · points of located main-force units engaged before they break contact by 1967 against history's, the boot's 0.5–0.7 added to the record's +8..+10: a Delta cordon holds about a day longer where the enemy waits in it, net of his breaking out on the first night (F025-3, F025-7, EV025-2)

*Chapter values Memo 025 moved on this study's variables: P1 ARVN.effectiveness.night_ops unjudged → +1.4 to +1.8 against history (low); P1 ARVN.self_sufficiency.replacement unjudged → +1.4 to +1.8 against history (low); P2 ARVN.effectiveness.night_ops unjudged → +1.8 to +2.4 against history (low); P2 ARVN.self_sufficiency.replacement unjudged → +1.7 to +2.3 against history (low); P6 ARVN.self_sufficiency.replacement unjudged → +0.35 to +0.5 against history (low); P6 snapshot ARVN.self_sufficiency.replacement unjudged → +0.8 to +1.1 against history (low).*
<!-- /since -->

### Memo 026 — JPC 3.0 plate carriers with a Level III+ front plate, optional soft side and back armour, and MOLLE load carriage, for US forces, the RVNAF, the CIDG and the National Police · 2026-12-02
<!-- since 026 -->
Memorandum 026 (2 December 2026) changes what every American and Vietnamese soldier wore over his chest and carried his ammunition in, not what he fired. From January 1964 every American, every soldier of the ARVN and the Regional and Popular Forces, every CIDG striker and every constable of the National Police drew a JPC 3.0 carrier with a Level III+ front plate, which stops the AK-47's and RPD's 7.62x39mm, the M193 and M855, and the 7.62x54R LPS, with optional Level IIIA side and back panels and a MOLLE set holding seven M4A1 magazines (EV026-1) [M026·S1] [M026·S3]. The police and the CIDG keep their historical weapons (E05) and now wear plates. The plate saved the defenders of posts and compounds in the first minutes of the rifle rush (EV026-2, EV000-42), and the enemy answered as he had answered the rifle: COSVN's directive of 22 March 1964 to fire low, put the B40 into the slit and send the sapper first (EV026-3), mines on the paths at Cai Be (EV026-6), and the sapper arm of 1967 (EV026-7). In Dien Ban the mine's share of the Marines' dead rose (C009-2). The load set put about 60% more rifle ammunition on the man, which the ration of 1974 cut.
- value · RFPF.effectiveness.outpost_defence · P1 · Δ4.5..10.6 · low · points of attacked outposts that hold by July 1965 against history's, the plate's half a point added: the armoured platoon at Ap Binh Thanh held the rifle rush with one man dead (EV026-2, F026-2)
- value · RFPF.effectiveness.outpost_defence · P2 · Δ11.9..14.9 · low · points of attacked outposts that hold by 1967 against history's, the plate and back panel's 1.3–1.9 added: the Mekong road's platoons at Cai Be lost about 30 men in posts' fights in sixteen months against 55 (EV026-6, F026-2)
- value · RFPF.effectiveness · P2 · Δ11.9..14.9 · low · measured by outpost defence, which binds; the same move
- value · RFPF.effectiveness.outpost_defence · P3 · Δ7..15 · low · points against history's: the RF companies and police on the compound walls of the district towns at Tet in plates, about 200 fewer ARVN dead in the first wave (EV000-42)
- value · RFPF.effectiveness.night_patrol · P2 · Δ0.9..1.2 · low · night ambushes and patrols a month per PF platoon against history's by 1967, the load set's 0.2–0.3 added: a fighting load that does not soak or rot and enough ammunition for a contact without a resupply run (F026-3)

*Chapter values Memo 026 moved on this study's variables: P1 ARVN.self_sufficiency.replacement +1.4 to +1.8 against history (low) → +1.7 to +2.2 against history (low); P1 US.casualties 1,335–1,350 (history 1,369; low) → 1,305–1,320 (history 1,369; low); P2 ARVN.effectiveness.small_unit +2 to +7 against history (low) → +2.5 to +7.8 against history (low); P2 ARVN.self_sufficiency.replacement +1.7 to +2.3 against history (low) → +2.2 to +3 against history (low); P2 US.casualties 8,279–9,092 (history 9,378; low) → 7,530–8,500 (history 9,378; low); P3 US.casualties 14,412–14,525 (history 14,592; low) → 13,120–13,580 (history 14,592; low); P4 US.casualties 1,341–1,388 (history 1,380; low) → 1,255–1,305 (history 1,380; low).*
<!-- /since -->

### Memo 027 — M240L machine gun in place of the M60, a .300 Winchester Magnum sniper system (Mk 13 Mod 7) for every sniper, the M320A1 grenade launcher in place of the M79, and the Benelli M1014 as the only shotgun, for US forces and every Vietnamese force · 2026-12-02
<!-- since 027 -->
Memorandum 027 (2 December 2026) replaces four weapons. The M240L takes the M60's place, the Mk 13 Mod 7 in .300 Winchester Magnum with a Nightforce ATACR 5-25x56 and Mk 248 Mod 1 match ammunition takes every sniper's rifle, the M320A1 under the M4A1 takes the M79 and the M203, and the Benelli M1014 is the only shotgun [M027·S1] [M027·S5] [M027·S8] [M027·S10]. American forces have them from January 1964. The Vietnamese have them on history's dates for the M60 and M79: the ARVN in 1967–68 and the RF, PF and CIDG in 1969. The ARVN's platoon gun of 1964–67 stays the tripod M1919, and EV025-2 is corrected to it (F027-6). The study's table rows change. The platoon machine gun is now "M240L (US from 1964); M1919 then M240L (ARVN, 1968; RF/PF 1969)". The grenade launcher is now "M320A1 under the M4A1 (US from 1964; ARVN 1968; RF/PF 1969); no M203". The sub-machine gun and shotgun row now reads "M3; Benelli M1014 from 1964 (police from 1964)". Q-7 is closed: the grenadier of 1969 carries the M320A1 under the M4A1, and the M203 is never adopted (F027-11). The cases are Phu Long's gate (EV027-1), the dike west of Cai Lay (EV027-5), Con Thien's sniper pairs (EV027-4) and Buon Ea Tieu's final protective line (EV027-7). The limit is Vinh Thuan, where the sappers were inside before the new guns fired (EV026-10).
- value · RFPF.effectiveness.outpost_defence · P4 · Δ5.5..8 · low · points of attacked outposts that hold by the end of 1971 against history's, narrowed under R07 with memorandum 027's 0.6–0.8 added: the territorials' M240L on its final protective line and the grenadier's carbine, shown at Buon Ea Tieu and beaten at Vinh Thuan (EV027-7, EV026-10, F027-5)
- value · RFPF.effectiveness · P4 · Δ5.5..8 · low · measured by outpost defence, which binds; the same move
- value · FIX.capability · P2 · Δ9.6..11.8 · low · against history's by 1967, memorandum 027's 1.0–1.4 added: the platoon gun that does not stop holds the enemy in the first minute, and the grenadier's sighted launcher and the sniper pairs fix him at range on the DMZ (F027-1, F027-2, F027-3; EV027-4)

*Chapter values Memo 027 moved on this study's variables: P1 US.casualties 1,305–1,320 (history 1,369; low) → 1,300–1,314 (history 1,369; low); P2 US.casualties 7,530–8,500 (history 9,378; low) → 7,420–8,410 (history 9,378; low); P3 ARVN.effectiveness -27% to -21% against history (low) → -28% to -22% against history (low); P3 ARVN.effectiveness.small_unit +3 to +8 against history (low) → +5 to +6.5 against history (low); P3 US.casualties 13,120–13,580 (history 14,592; low) → 12,990–13,460 (history 14,592; low); P4 ARVN.effectiveness.small_unit +1 to +5 against history (low) → +3.5 to +4.5 against history (low); P4 US.casualties 1,255–1,305 (history 1,380; low) → 1,245–1,297 (history 1,380; low).*
<!-- /since -->

### Memo 028 — The Defense Intelligence Agency and the National Security Agency of 2026 at full commitment, with their satellites and aircraft, from January 1964 · 2026-12-03
<!-- since 028 -->
Memorandum 028 (3 December 2026) does not change a weapon. It changes when the men carrying them were awake. At Tet the first wave of 30–31 January 1968 came on a night the agency had given three days ahead, against American bases and compounds on full alert and an ARVN with about 60–65% of its men present rather than half (EV028-5, EV000-42, F028-24). That saves about 110–150 American and about 100 ARVN lives, checked against the plates, the rifles and the courses, which save different men in the same fights; the ARVN's first-wave dead are about 1,850 against 2,788. In 1966–67 read orders put American units onto the routes and assembly areas of the B-3 Front's regiments, and the enemy's share of engagements he initiated in Phase II falls by about 1.5–2 points more (EV028-3, F028-1). No value the study holds moves; the chapter values on US.casualties and ENEMY.engagement_control are added by the script.

*Chapter values Memo 028 moved on this study's variables: P1 US.casualties 1,300–1,314 (history 1,369; low) → 1,296–1,311 (history 1,369; low); P2 ENEMY.engagement_control 59–64.5 (history 66; low) → 57.5–63 (history 66; low); P2 US.casualties 7,420–8,410 (history 9,378; low) → 7,350–8,340 (history 9,378; low); P3 US.casualties 12,990–13,460 (history 14,592; low) → 12,850–13,340 (history 14,592; low).*
<!-- /since -->

### Memo 029 — Advanced individual training to the 2026 standard, with One Station Unit Training for infantry, for every US and RVNAF enlisted entrant from 1957, and the infantry phase for the Regional and Popular Forces · 2026-12-03
<!-- since 029 -->
Memorandum 029 (3 December 2026) does not change a weapon. It changes how well the men carrying them were taught. Every American and ARVN infantryman did the twenty-two weeks of One Station Unit Training on the M4A1, the M249 and the M110A2 from 1964, with the M72, the M18A1 Claymore and the M67 grenade; every territorial did a twelve-week infantry phase on the M4A1 and the BAR, which the outposts kept as their automatic rifle (P029a–c, erratum E04, Q-1). Part 1's statement that the territorial phase taught the M249 is wrong against E04 and is corrected in Part 2; the study's account stands. At Ap My Loi at Tet the listening post reported with a count and a heading (EV010-4); at the Ba Lang ford a 5th Regiment squad took a carrying party in the river with its M249 and Claymores (EV029-2); at Hau My the squads' lifesavers kept two men alive (EV010-3). The PF platoon's first hour at the wall holds better, and the platoon patrols more at night.
- value · RFPF.effectiveness.outpost_defence · P2 · Δ13.4..16.9 · low · points of attacked outposts that hold by 1967 against history's: the study's 11.9–14.9 and about 1.5–2 more from the infantry phase, the listening post that knows where it is, the BAR kept in action and the wounded treated in the first hour (P029c, F029-3)
- value · RFPF.effectiveness · P2 · Δ13.4..16.9 · low · measured by outpost defence, which binds; the same move
- value · RFPF.effectiveness.night_patrol · P2 · Δ1.2..1.6 · low · night ambushes and patrols a month per PF platoon by 1967 against history's: the study's 0.9–1.2 and about 0.3–0.4 more from the infantry phase's night patrolling (P029c)

*Chapter values Memo 029 moved on this study's variables: P1 ARVN.self_sufficiency.replacement +1.7 to +2.2 against history (low) → +0.5 to +0.9 against history (low); P1 US.casualties 1,296–1,311 (history 1,369; low) → 1,290–1,305 (history 1,369; low); P2 ARVN.effectiveness.small_unit +2.5 to +7.8 against history (low) → +6 to +8 against history (low); P2 ARVN.self_sufficiency.maintenance unjudged → +3 to +4.5 against history (low); P2 ARVN.self_sufficiency.replacement +2.2 to +3 against history (low) → +2.6 to +3.6 against history (low); P2 US.casualties 7,350–8,340 (history 9,378; low) → 7,070–8,150 (history 9,378; low); P3 ARVN.effectiveness.small_unit +5 to +6.5 against history (low) → +6.5 to +8 against history (low); P3 US.casualties 12,850–13,340 (history 14,592; low) → 12,450–13,080 (history 14,592; low).*
<!-- /since -->

### Memo 030 — JWICS at every headquarters, a fibre backbone with an undersea cable, and Palantir Gotham · 2026-12-03
<!-- since 030 -->
Memorandum 030 (3 December 2026) changes nothing in this study's area. It gives the force a network, a fibre backbone and a data platform, and no weapon, load or individual item; the fights the enemy accepted were found a little more often (F030-5) and went as the study describes (POS004-1).
<!-- /since -->

### Memo 031 — Every EB-66 removed from the war, and sixteen EA-37B Compass Call electronic attack aircraft given to the USAF in their place · 2026-12-04
<!-- since 031 -->
Memorandum 031 (4 December 2026) touches this area's fights only through the radio. From August 1965 the EA-37Bs jammed, by the approval of a board at J-2, the battle nets of PAVN regiments in fights already begun: at LZ Juliet above the Ia Drang on 8 August 1966 the 66th Regiment's order to break contact went by runner and two companies were caught on the valley floor at first light, and at Dak To in November 1967 a company of the 174th Regiment was still on Hill 875's crest when the paratroopers reached it (EV031-2, EVCP02-3). The infantry's own weapons decided those fights as before; what the jammer changed was how long the enemy stayed in them, about 1.0–1.3 points more of located main-force units engaged before they broke contact by 1967 and 0.4–0.6 fewer of engagements the enemy initiated (F031-5) [X-031]. In 1972 at An Loc, a T-54 company that reached the town without its infantry on 11 May was killed by the 5th Division's M72 teams (EV000-76). At Duc Lap in February 1964 the jammer cut a Regional Forces post's PRC-10 for forty minutes and the post held with its Brownings and its mortar (EV031-1). American dead in 1972 are 266–282 rather than 280–292, the Cam Lo shoot-down not happening (EV000-74); 1965–68's figures do not move.
- value · FIX.capability · P2 · Δ10.6..13.1 · low · points more of located main-force units engaged before they break contact by 1967: the record's +9.6..+11.8 and the EA-37B's 1.0–1.3 from battle nets jammed in fights already begun, compounding with the orbits that find the battalion at first light (EV031-2, F031-5)

*Chapter values Memo 031 moved on this study's variables: P2 ENEMY.engagement_control 57.5–63 (history 66; low) → 57–62.5 (history 66; low); P5 US.casualties 280–292 (history 300; low) → 266–282 (history 300; low).*
<!-- /since -->

### Memo 032 — The CIA Directorate of Operations of 2026 at full commitment, from January 1964 · 2026-12-07
<!-- since 032 -->
Memorandum 032 (7 December 2026) touches this area's fights only through warning and the shut door. The clandestine service's penetrations and its counterintelligence, with the decrypts of memorandum 028, took the enemy's agent in the combined staff's plans cell in January 1967 (EV032-4), so that about a fifth fewer of the task force's and raid forces' operations in 1966–68 walked into an enemy that knew they were coming; and the sappers' attack on the compound of 1968 met defenders who had been warned by a clerk at Memot where, not when, and lost seven killed (EV012-7, EV012-8). The weapons that decided those fights are the study's own. The chapters' American dead move from 7,050–8,130 in 1967 and 12,430–13,060 in 1968, a net of about 13–24 and 15–25 fewer, inside the study's rounding [X-032]. The Armor and Special Programs Department's foreign weapons for the irregulars in Laos lie outside the area.

*Chapter values Memo 032 moved on this study's variables: P2 US.casualties 7,070–8,150 (history 9,378; low) → 7,050–8,130 (history 9,378; low); P3 US.casualties 12,450–13,080 (history 14,592; low) → 12,430–13,060 (history 14,592; low).*
<!-- /since -->

### Memo 033 — 75th Ranger Regiment at full commitment, attached to MACV-JSOC · 2026-12-07
<!-- since 033 -->
Memorandum 033 (7 December 2026) brings the 75th Ranger Regiment with its own 2026 small arms and no 6.8mm weapon: the M4A1, the M249 and Mk 46, the Mk 48 and M240L, the Mk 20 and the M3A1 Carl Gustaf, with binocular night goggles and infrared lasers on every weapon [M033·S6] [M033·S7]. It changes no weapon in American or Vietnamese hands outside the regiment. It is the first force in the area that chooses which fights happen: its fights are night raids in the enemy's rear, short and at close range, where night vision and the belt-fed gun decide them, as at the ford on the Suoi Ray behind Binh Gia (EV000-9) and the stream crossing beyond the Ia Drang (EV000-23). The study's verdict that the small arms changed how fights went and never which fights the enemy accepted (POS004-1) stands for every other force.
- value · FIX.capability · P2 · Δ11.6..14.6 · low · the study's +10.6 to +13.1 and the Rangers' hook blocks behind withdrawing units, most of them in 1964–65 before the airmobile division and the pursuit carried the hook (EV000-9, EV000-23, F033-4)

*Chapter values Memo 033 moved on this study's variables: P1 US.casualties 1,290–1,305 (history 1,369; low) → 1,300–1,315 (history 1,369; low); P2 US.casualties 7,050–8,130 (history 9,378; low) → 7,070–8,165 (history 9,378; low).*
<!-- /since -->

### Memo 035 — RVNAF pay overhaul under a UN guarantee, and family housing near the front · 2026-12-08
<!-- since 035 -->
Memorandum 035 changes no weapon and no round; it changes how many of the men trained to carry them stay in the army. Desertion in 1965–67 runs about a quarter to three-tenths below history's, and the 25th Division keeps about 1,100–1,300 more of the men who had taken the twenty-two-week course and drawn the Bien Hoa rifles through the devaluation of 1966 (EV007-4, F035-7). Fewer deserters' rifles reach the Front's district companies. The Popular Forces' outposts gain most: an eighth more of outpost pay and the PF family's house in the hamlet the platoon defends make the post the soldier's village (EC035-9). The manoeuvre battalions are about seven to ten points nearer strength at the end of 1967 and about five to seven when the offensive of 1976 opens (the chapters' end vectors), so that the 18th and the Airborne at Hung Nghia carried more of memorandum 029's riflemen than the record's.
- value · RFPF.effectiveness.outpost_defence · P2 · Δ18.4..23.9 · low · points against history at the end of 1967: the study's +13.4 to +16.9 and about +5 to +7 from outpost pay, the honest pay point and the Popular Forces' families housed in the hamlets their platoons defend (EC035-9, F035-4) [M035·S3]

*Chapter values Memo 035 moved on this study's variables: P2 ARVN.self_sufficiency.replacement +2.6 to +3.6 against history (low) → +7 to +10 against history (low); P5 ARVN.effectiveness.mobile_defence +2.5 to +3.5 against history (low) → 0 to +1 against history (low); P5 ARVN.self_sufficiency.replacement unjudged → +5 to +7 against history (low); P6 ARVN.effectiveness.mobile_defence +8 to +11 against history (low) → +10 to +13 against history (low); P6 ARVN.self_sufficiency.replacement +0.35 to +0.5 against history (low) → +5.5 to +7.5 against history (low); P6 snapshot ARVN.self_sufficiency.replacement +0.8 to +1.1 against history (low) → +6 to +8 against history (low); P7 ARVN.effectiveness.mobile_defence +4 to +6 against history (low) → +5 to +7 against history (low); P7 ARVN.self_sufficiency.replacement unjudged → +5 to +7 against history (low); P7 US.casualties 0 (history 0; high) → 0 (history 0; high).*
<!-- /since -->

### Memo 036 — C-130J with FOPEN radar and LIDAR for foliage-penetrating surveillance · 2026-12-09
<!-- since 036 -->
Memorandum 036 changed nothing in the soldier's weapons. Its effect on the enemy's control of engagements, about 1.5 points by the end of 1967, came from assembly areas seen under the canopy before the move to contact, not from how the fights the enemy accepted were fought (EV036-3, F036-13). The sweeps of 1966–67 walked to mapped camps with the same rifles, squad guns and plates, and the fights there went as the study describes.

*Chapter values Memo 036 moved on this study's variables: P2 ENEMY.engagement_control 57–62.5 (history 66; low) → 55.5–61 (history 66; low); P2 US.casualties 7,070–8,165 (history 9,378; low) → 7,030–8,125 (history 9,378; low).*
<!-- /since -->

### CP08 — Checkpoint · 2026-12-09
<!-- since CP08 -->
CP08 re-judges memorandum 035's addition to the outposts that hold. Every earlier push on the variable assumed a post whose platoon was present: the gunship overhead, the plate, the infantry course, the radio. Memorandum 035's gain is the platoon being present. A post the families keep manned is the same post the gunship then saves, and the record counts it once (POSCP08-2). The net addition is about three to four points by the end of 1967, not five to seven. The re-run should also teach the M240L and the M320A1 in place of the M60 and the M79.
- value · RFPF.effectiveness.outpost_defence · P2 · Δ16.4..20.9 · low · points of attacked outposts that hold by the end of 1967 against history's: the study's +13.4..+16.9 and about +3..+4 from memorandum 035's pay and family quarters, not +5..+7, because the earlier pushes already assumed the platoon present (POSCP08-2)

*Chapter values CP08 moved on this study's variables: P1 ARVN.effectiveness.night_ops +1.4 to +1.8 against history (low) → +1.4 to +1.8 against history (low); P1 ARVN.self_sufficiency.replacement +0.5 to +0.9 against history (low) → +0.5 to +0.9 against history (low); P1 US.casualties 1,300–1,315 (history 1,369; low) → 1,300–1,315 (history 1,369; low); P2 US.casualties 7,030–8,125 (history 9,378; low) → 7,026–8,122 (history 9,378; low); P3 ARVN.self_sufficiency.replacement unjudged → +6 to +8 against history (low); P3 US.casualties 12,430–13,060 (history 14,592; low) → 12,418–13,052 (history 14,592; low).*
<!-- /since -->

### Memo 037 — Gerald R. Ford-class carriers for TF 77: two on Yankee, one on Dixie, one for surge · 2026-12-14
<!-- since 037 -->
Memorandum 037 changed nothing in the soldier's weapons. Its effect on the ARVN in III and IV Corps was on fire, not on rifles or squad guns: a battalion that waited for the Dixie carrier's pair fought the minutes before it came with the M4A1s, M249s and M1919s the study describes, as the 2nd Battalion, 33rd Regiment did north of Kien Long on 22 September 1967 (EV037-2). The chapters' fire-coordination ranges already carry the corps' dependence on American air, and this memorandum adds no separable increment to them.
<!-- /since -->

### Memo 038 — F/A-18E/F Super Hornet air wings for the Ford-class carriers: three squadrons of twelve a wing · 2026-12-14
<!-- since 038 -->
Memorandum 038 changed nothing in the soldier's weapons. Its effect on the ARVN in III and IV Corps was on fire, not on rifles or squad guns: a battalion that waited for the Dixie pair fought the minutes before it came with the M4A1s, M249s and M1919s the study describes, as the 2nd Battalion, 33rd Regiment did north of Kien Long on 22 September 1967, and the pair's first-pass GBU-12s then did in ten minutes what the battalion's own 105mm battery could have begun half an hour earlier (EV037-2). The 1st Cavalry's columns on Route 7 in May 1970 met the rearguards' guns already broken by the pairs (EV000-66). The chapters' fire-coordination ranges already carry the corps' dependence on American air, and this memorandum adds no separable increment to them.

*Chapter values Memo 038 moved on this study's variables: P1 US.casualties 1,300–1,315 (history 1,369; low) → 1,298–1,314 (history 1,369; low); P2 US.casualties 7,026–8,122 (history 9,378; low) → 7,012–8,112 (history 9,378; low); P5 US.casualties 262–279 (history 300; low) → 253–273 (history 300; low).*
<!-- /since -->

### Memo 039 — M777A2 155mm lightweight towed howitzer in place of every M114, with modern 155mm ammunition less Excalibur · 2026-12-15
<!-- since 039 -->
Memorandum 039 changed nothing in the soldier's weapons; its effect on the infantry's war is the fire over it. The Special Zone's sappers in Quang Nam made tripwires from the bomblets of the 11th Marines' DPICM duds from 1966, and a Marine squad on a dike in Dien Ban met them where it had met history's duds (EV009-2). At Xuan Loc in March–April 1976 the 18th Division's infantry fought the 4th Corps' assaults with the rifles and squad guns the study describes under about a third less shelling for three more days, and its 155mm battalion fed the infantry's fights on the Bien Hoa line's domestic shells while it held the long rounds for the 130mm (EVCP06-7, EV039-2). The arsenal's small-arms and 105mm lines stopped on 4 May 1976 with the 155mm line, and were captured intact on 15 May (EVCP06-8). The chapters' fire-support ranges carry the increment; there is no separable change to the study's values.

*Chapter values Memo 039 moved on this study's variables: P2 US.casualties 7,012–8,112 (history 9,378; low) → 6,922–8,052 (history 9,378; low); P3 US.casualties 12,418–13,052 (history 14,592; low) → 12,373–13,022 (history 14,592; low); P5 ARVN.effectiveness.anti_armor +3 to +4 against history (low) → +4 to +5.5 against history (low); P5 ARVN.effectiveness.fire_coordination -7 to -5 against history (low) → -9.5 to -7 against history (low); P5 ARVN.self_sufficiency -2.5 to -1 against history (low) → 0 to +1.5 against history (low); P5 ARVN.self_sufficiency.fire_support -2.5 to -1 against history (low) → 0 to +1.5 against history (low); P6 ARVN.effectiveness -28% to -22% against history (low) → -29% to -23% against history (low); P6 ARVN.effectiveness.anti_armor +2 to +3 against history (low) → +2.5 to +3.8 against history (low); P6 ARVN.effectiveness.fire_coordination -6 to -4 against history (low) → -8 to -5.5 against history (low); P6 ARVN.effectiveness.mobile_defence +10 to +13 against history (low) → +11 to +14.5 against history (low); P6 ARVN.self_sufficiency +11 to +15 against history (low) → +12 to +16 against history (low); P6 ARVN.self_sufficiency.fire_support +13 to +17 against history (low) → +14.5 to +18.5 against history (low); P6 snapshot ARVN.effectiveness.anti_armor +1.5 to +2.5 against history (low) → +2 to +3.2 against history (low); P6 snapshot ARVN.effectiveness.fire_coordination -7 to -5 against history (low) → -9 to -6.5 against history (low); P6 snapshot ARVN.self_sufficiency +10 to +13 against history (low) → +11 to +14 against history (low); P6 snapshot ARVN.self_sufficiency.fire_support +12 to +15 against history (low) → +13 to +16.5 against history (low); P7 ARVN.effectiveness -30% to -25% against history (low) → -30% to -25% against history (low); P7 ARVN.effectiveness.anti_armor +2.5 to +3.5 against history (low) → +3 to +4 against history (low); P7 ARVN.effectiveness.fire_coordination -6 to -4 against history (low) → -7.5 to -5.5 against history (low); P7 ARVN.effectiveness.mobile_defence +5 to +7 against history (low) → +5.5 to +7.5 against history (low); P7 ARVN.self_sufficiency +9 to +12 against history (low) → +10 to +13 against history (low); P7 ARVN.self_sufficiency.fire_support +10 to +13 against history (low) → +11 to +14 against history (low); P7 ENEMY.engagement_control -2 to -1 against history (low) → -2 to -1 against history (low); P7 US.casualties 0 (history 0; high) → 0 (history 0; high).*
<!-- /since -->

### Memo 040 — MACV-JSOC fights the infrastructure and COSVN on McChrystal's model: F3EAD, parallel raids and same-night follow-on raids · 2026-12-15
<!-- since 040 -->
Memorandum 040 added no weapon. Its effect in the area is the operators' fights at the doors of the follow-ons and packages, carried by Delta, DEVGRU and the 75th Rangers with the arms the record already gave them (P014a, P024a, P033a). It cost about 16–21 more American dead in 1965–68: five in CANDLEWICK, six to nine in 1967, and five after Tet in Cholon and the Delta (EV040-1, EV014-6, EV040-4). About 70 of the Front's men were killed at the doors in 1966, each named, and more of the belt's committees met the raids with a platoon or less after Thanh's levy (EV040-2). The chapters carry the American dead, and the script adds the moves.

*Chapter values Memo 040 moved on this study's variables: P2 US.casualties 6,922–8,052 (history 9,378; low) → 6,928–8,061 (history 9,378; low); P3 US.casualties 12,373–13,022 (history 14,592; low) → 12,378–13,027 (history 14,592; low).*
<!-- /since -->

### Memo 041 — The rest of the modern air wing for the Ford-class carriers: Growlers, F-35Cs, E-2Ds, MH-60Ss, MQ-25s and C-2As · 2026-12-16
<!-- since 041 -->
Memorandum 041 added no weapon carried by a soldier. Its effect in the area is the aviators: about 11–16 American lives saved by hostile action over 1965–72, Navy aircrew not lost over the North and men lifted from the Gulf's shallows by the MH-60S pairs, net of the four men of the MH-60S shot down by a 14.5mm battery in the hills of Ha Tinh on 19 August 1967 (EVCP02-4, EV020-3, EV000-75). The MH-60S's GAU-21 and M240D door guns fought on the coast and not in the South. The chapters carry the change in 1967's and 1972's American dead; nothing in the study's account of the infantry's weapons, the ARVN's or the territorials' moves.

*Chapter values Memo 041 moved on this study's variables: P2 US.casualties 6,928–8,061 (history 9,378; low) → 6,921–8,056 (history 9,378; low); P5 US.casualties 253–273 (history 300; low) → 251–271 (history 300; low).*
<!-- /since -->

### Memo 042 — AN/PVS-31A binocular night vision for leaders, machine gunners and special forces, the AN/PVS-14 monocular for every other US and Vietnamese soldier including the RF and PF, and the AN/PEQ-15 aiming laser as standard issue · 2026-12-16
<!-- since 042 -->
Memorandum 042 (16 December 2026) gave every US and Vietnamese soldier on the ground an AN/PVS-14 monocular from January 1964, every squad leader, platoon leader, machine gunner and special forces soldier an AN/PVS-31A binocular, and every M4A1, M249, M240L and M110A2 of those men an AN/PEQ-15 laser [M042·S1] [M042·S2] [M042·S3]. The rifleman aims passively through the CompM5 behind his monocular; the laser's real place is the machine gun's final protective line, as at Buon Ea Tieu in October 1969 (EV027-7, F042-2). The Popular Forces' path ambush became the Delta's routine from 1966 (EV042-3, F042-24), the posts saw first from Ap Binh Thanh in 1964 (EV026-2), and the enemy's sappers held our tubes from 1965 (EV042-2, F042-23). After 1973 the lasers went dark first and the tubes ran on Bien Hoa's AA cells (EV042-5). The night patrol below is the stack's total with this memorandum; the outpost defence saturates with the gunship on clear nights.
- value · RFPF.effectiveness.night_patrol · P2 · Δ3.2..4.1 · low · night ambushes and patrols a month per PF platoon above history's by the end of 1967: the stack's 1.2–1.6 and the monocular's 2–2.5, in about half the held belt's platoons (EV042-3)
- value · RFPF.effectiveness.night_patrol · P4 · Δ3..4 · low · the path ambush at its peak in the Delta in 1969–71, with about 1.25–1.35 million tubes on hand (EV042-4)
- value · RFPF.effectiveness.night_patrol · P6 · Δ1.5..2 · low · at the end of 1975 in III and IV Corps, the tubes about three in five working on the ration (EV042-5)
- value · RFPF.effectiveness.outpost_defence · P2 · Δ19..22.5 · low · points of attacked outposts that hold: the stack's 16.4–20.9 and the tubes' and lasers' 2.5–3.2, cut by a quarter after 1966 by the captured tubes (EV042-2)
- value · RFPF.effectiveness.outpost_defence · P4 · Δ9..11.5 · low · the stack's 5.5–8 and this memorandum's 3.3–4, the sappers inside before the post fires in about one attack in two rather than three in five (EV026-10)
- value · RFPF.effectiveness.outpost_defence · P6 · Δ9..11.5 · low · the Delta's posts on the ration's listening parties at the end of 1975, the lasers mostly dark (EV015-8, EV042-5)
- value · FIX.capability · P2 · Δ13..15.5 · low · points of located main-force units engaged before they break contact: the study's 11.6–14.6 and the binocular's 1–1.5, in open ground on clear nights only, with the orbits and the pursuit
- value · VC.local_force · P4 · Δ-5..-4 · low · per cent of history's local force and guerrillas at the end of 1971, the guerrilla squads and district companies of the held belt killed on the night paths and not replaced (EV042-4)

*Chapter values Memo 042 moved on this study's variables: P1 ARVN.effectiveness.night_ops +1.4 to +1.8 against history (low) → +4.5 to +5.5 against history (low); P1 US.casualties 1,298–1,314 (history 1,369; low) → 1,280–1,297 (history 1,369; low); P2 ARVN.effectiveness.night_ops +1.8 to +2.4 against history (low) → +7 to +8 against history (low); P2 ARVN.effectiveness.small_unit +6 to +8 against history (low) → +7.5 to +9.5 against history (low); P2 ENEMY.engagement_control 55.5–61 (history 66; low) → 53.5–58.5 (history 66; low); P2 US.casualties 6,921–8,056 (history 9,378; low) → 6,620–7,755 (history 9,378; low); P3 ARVN.effectiveness.night_ops unjudged → +7.5 to +9 against history (low); P3 ARVN.effectiveness.small_unit +6.5 to +8 against history (low) → +8 to +10 against history (low); P3 US.casualties 12,378–13,027 (history 14,592; low) → 12,193–12,842 (history 14,592; low); P4 ARVN.effectiveness.night_ops unjudged → +8.5 to +10.5 against history (low); P4 ARVN.effectiveness.small_unit +3.5 to +4.5 against history (low) → +5 to +6.5 against history (low); P4 US.casualties 1,245–1,297 (history 1,380; low) → 1,228–1,280 (history 1,380; low); P6 ARVN.effectiveness.night_ops unjudged → +4 to +5 against history (low); P6 snapshot ARVN.effectiveness.night_ops unjudged → +5 to +6.5 against history (low); P6 snapshot ARVN.effectiveness.small_unit unjudged → +4.5 to +6 against history (low); P7 ARVN.effectiveness.night_ops unjudged → +2.5 to +3.5 against history (low); P7 ARVN.effectiveness.small_unit +3 to +4 against history (low) → +3.6 to +4.8 against history (low).*
<!-- /since -->

### CP09 — Checkpoint · 2026-12-16
<!-- since CP09 -->
CP09 reads the outpost stack of 1966–67 at its lower end. From October 1965 the sappers of Duc Hoa and Duc Hue came over the wall with the defenders' own captured monoculars (EV042-2), and from 1965 they wore the captured plates of the inserts (EV026-7). Memoranda 026 and 042 each discounted their own gain for the enemy's use of their own device, and neither discounted for both together, against the same posts in the same raids. Together they take about half a point to a point and a half off the 1967 figure. The re-run should teach the night equipment beside the rifle: the AN/PVS-14 on the M1 helmet, the AN/PEQ-15 on the M4A1 and M249, the tape over the visible beam from March 1964, and the ban on the illuminator outside the wire from April 1966.
- value · RFPF.effectiveness.outpost_defence · P2 · Δ18.5..21 · low · points of attacked outposts that hold by the end of 1967 against history's: the stack's 19–22.5 read at its lower end, because the Saigon belt's sappers held both the captured plates and the captured tubes and no memorandum discounted for both at once (EV026-7, EV042-2)

*Chapter values CP09 moved on this study's variables: P2 ARVN.effectiveness.fire_coordination -3 to -2 against history (low) → -2.5 to -1.5 against history (low); P2 US.casualties 6,620–7,755 (history 9,378; low) → 6,620–7,755 (history 9,378; low); P5 ARVN.self_sufficiency.fire_support 0 to +1.5 against history (low) → -0.5 to +1 against history (low).*
<!-- /since -->

### Memo 043 — Maritime interdiction authority, 1965–1976: visit, search and seizure of any vessel bound for Cambodia, the Vietnamese coast or Haiphong suspected of carrying war material or persons for the enemy · 2026-12-16
<!-- since 043 -->
Memorandum 043 (16 December 2026) changed no weapon in American or Vietnamese hands. It changed the enemy's: the B-2 Front's main force in III Corps and the upper Delta was short about a third of its Chinese 7.62mm and 12.7mm ammunition, 82mm and 60mm bombs, B40 and B41 rounds and 75mm recoilless rounds in the dry season of 1966–67. That changed what the Americans' and the ARVN's small arms met at Prek Klok, Ap Bau Bang, Suoi Tre and Ap Gu in March 1967 (EV043-5), and what the Popular Forces' posts on the Cai Lon in Long My met that spring. The enemy's engagement control at the end of 1967 is now 53–57.5% against history's 66. The prize court's lot numbers measured the enemy's ammunition pipe at eleven to fourteen months from a Chinese factory to a Front mortar (EV043-3, F043-17).

*Chapter values Memo 043 moved on this study's variables: P2 ENEMY.engagement_control 53.5–58.5 (history 66; low) → 53–57.5 (history 66; low); P7 ARVN.effectiveness -30% to -25% against history (low) → -30% to -25% against history (low); P7 ARVN.effectiveness.mobile_defence +5.5 to +7.5 against history (low) → +5.5 to +7.5 against history (low); P7 ARVN.self_sufficiency.fire_support +11 to +14 against history (low) → +11 to +14 against history (low); P7 ENEMY.engagement_control -2 to -1 against history (low) → -2 to -1 against history (low); P7 US.casualties 0 (history 0; high) → 0 (history 0; high).*
<!-- /since -->

### Memo 044 — Modernized CORDS from 1965 · 2026-12-16
<!-- since 044 -->
Memorandum 044 (16 December 2026) changed how the territorials' weapons were used, not what they were. From September 1965 Mobile Advisory Teams lived in the Regional Force posts of the Delta and the belt, about 380–420 of them by the end of 1966; Team 14 with the 311th RF Company north of My Phuoc Tay re-sited the wire, laid the M18A1 claymores to the sappers' dikes and registered the post's fires with the district's 105mm battery, and the 514th Local Force Battalion attacked none of its five posts for nine months (EV044-2, F044-2, F044-15). About 1–1.5 points more of attacked posts held beyond the stack by 1967, and the PF platoons a team lived with went out about half a night a month more. In April 1966 fourteen RF companies stayed with their provinces instead of going to the U Minh, and about twelve fewer posts and 160 fewer weapons were lost that summer (EV004-2, F044-5). The taught companies, formed into three groups in Dinh Tuong and Kien Hoa in 1974, held the 7th Division's cantonments' ring in April 1976 and freed its 11th Regiment (EVCP06-9).
- value · RFPF.effectiveness · P2 · Δ+14..+17.5 · low · points against history at the end of 1967: the teams' layout and drill added to the record's arms, radios, training and night devices
- value · RFPF.effectiveness.outpost_defence · P2 · Δ+19.5..+22.5 · low · per cent of attacked outposts that hold, against history, end of 1967: about 1–1.5 points beyond the stack from the Mobile Advisory Teams
- value · RFPF.effectiveness.outpost_defence · P4 · Δ+9.5..+12 · low · end of 1971: the taught posts' head start, mostly caught up by history's teams
- value · RFPF.effectiveness.outpost_defence · P6 · Δ+9.5..+12 · low · end of 1975: the layout, wire and registered fires kept by the Delta's posts after the Americans left
- value · RFPF.effectiveness.night_patrol · P2 · Δ+3.5..+4.5 · low · night ambushes and patrols a month per PF platoon against history, end of 1967: about 0.4–0.6 more where a team lived, beside the monocular's

*Chapter values Memo 044 moved on this study's variables: P7 ARVN.effectiveness.mobile_defence +5.5 to +7.5 against history (low) → +5.5 to +7.5 against history (low); P7 ARVN.self_sufficiency.fire_support +11 to +14 against history (low) → +11 to +14 against history (low); P7 US.casualties 0 (history 0; high) → 0 (history 0; high).*
<!-- /since -->

### Memo 045 — Igloo White replaced by 2026 sensors, technology and method · 2026-12-16
<!-- since 045 -->
Memorandum 045 (16 December 2026) changed nothing in the small arms and individual weapons area; its effect on the study's variables comes through warning. The DMZ field and the Highland fence took about a point of engagement control from the enemy at the borders in 1966–67, approaches warned or not made (EVCP02-3, F045-14), and the chapter's Phase II value moves from 53–57.5% to 52–56.5% of engagements the enemy initiated against history's 66%. The rifleman's war at Con Thien, Dak To, Dai Do and Tan Canh was fought with the weapons the record had given him, and the warning did not change who fired first once the fight began. No study-held value moves.

*Chapter values Memo 045 moved on this study's variables: P2 ENEMY.engagement_control 53–57.5 (history 66; low) → 52–56.5 (history 66; low).*
<!-- /since -->

### Memo 046 — Every C-141 Starlifter replaced one for one by the C-17A Globemaster III, held at one fleet of 284, and sixteen C-5M Super Galaxies dedicated to time-sensitive cargo from CONUS to the theater · 2026-12-16
<!-- since 046 -->
Memorandum 046 (16 December 2026) reaches this area only through the RVNAF's maintenance, which the chapters hold. From 1965 to the cease-fire the C-5M lane carried the RVNAF's priority parts, the armourers' and mechanics' among them, in about ten days, adding about 0.3–0.5 points to the RVNAF's major equipment operational by 1967 and 0.5–0.8 by 1971 inside the end vectors' low-confidence ranges (F046-3), compounding with the trades' course of memorandum 029. At the cease-fire the routine parts went back to the sea under the ration, and the depots, stocked thin against the lane, entered 1974 a tenth to a fifth short of high-value parts (F046-21). The snapshot's maintenance facet is now judged at about 2.5–3.5 points above history's at the end of 1974, low confidence, the lane's net share about nil. No individual or crew-served weapon changed, and no small-arms figure moved; the facet is a chapter value and has no value line here.

*Chapter values Memo 046 moved on this study's variables: P6 snapshot ARVN.self_sufficiency.maintenance unjudged → +2.5 to +3.5 against history (low).*
<!-- /since -->

### Memo 047 — A logistics, supply-chain, depot and storage overhaul for the US forces and the RVNAF from 1 January 1964, built from its first day for the American departure, with a brigade-sized US Army Corps of Engineers element to build and run it · 2026-12-16
<!-- since 047 -->
Memorandum 047 (16 December 2026) reaches this area through the posts and the armourers' parts. From 1969 the district basic load put about a fortnight's small-arms and mortar rounds and radio batteries in each district town under the Central Logistics Command's push, so a post under attack at night drew on a stock its district could reach by road or by the gunship's call (EC047-5, EV047-1); about 1–1.5 more points of attacked outposts held at the end of 1971 and again under the ration of 1974, saturating on the radio, the gunship, the monocular and the trained platoon that decide most nights (F047-5). The national inventory found the northern divisions' 9 million hoarded rounds of linked 5.56mm in February 1974 and moved 2–3 million to the Highlands and III Corps by April (EV000-89). No individual or crew-served weapon changed; the armourers' parts came on the inventory's redistribution board from 1969 (EV008-6).
- value · RFPF.effectiveness.outpost_defence · P4 · Δ10.5..13.5 · low · points of attacked outposts that hold against history at the end of 1971: the study's 9.5–12 with the district basic load's 1–1.5 (F047-5)
- value · RFPF.effectiveness.outpost_defence · P6 · Δ10.5..13.5 · low · points of attacked outposts that hold against history at the end of 1974: the study's 9.5–12 with the district basic load's 1–1.5 under the ration, where the stock was the constraint (F047-5, EV000-89)

*Chapter values Memo 047 moved on this study's variables: P4 ARVN.self_sufficiency.logistics unjudged → +3 to +4 against history (low); P4 ARVN.self_sufficiency.maintenance -2 to +3 against history (low) → +1.5 to +4 against history (low); P6 ARVN.self_sufficiency.logistics +8 to +11 against history (low) → +10 to +13 against history (low); P6 ARVN.self_sufficiency.maintenance unjudged → +2 to +3.5 against history (low); P6 snapshot ARVN.self_sufficiency.logistics +8 to +11 against history (low) → +11.5 to +14.5 against history (low); P6 snapshot ARVN.self_sufficiency.maintenance +2.5 to +3.5 against history (low) → +5.5 to +7 against history (low); P7 ARVN.effectiveness -30% to -25% against history (low) → -30% to -25% against history (low); P7 ARVN.effectiveness.mobile_defence +5.5 to +7.5 against history (low) → +5.5 to +7.5 against history (low); P7 ARVN.self_sufficiency.fire_support +11 to +14 against history (low) → +11 to +14 against history (low); P7 ARVN.self_sufficiency.logistics +6 to +9 against history (low) → +8 to +11.5 against history (low); P7 ENEMY.engagement_control -2 to -1 against history (low) → -2 to -1 against history (low); P7 US.casualties 0 (history 0; high) → 0 (history 0; high).*
<!-- /since -->
