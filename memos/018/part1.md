# Memorandum 018 — Part 1 of 3 · §1 Provision dossier
<!-- audit -->
*Audit — Memo 018, Part 1/3 · v1.0.9 · provisions: 3 (P018a, P018b, P018c) · dossier fields: 16/16, 16/16, 16/16 (floor 16) · tagged figures: 363 · untagged warnings: 2 · sources: 13 · designations: ~38 (floor 20) · variables pushed: 14 · structural deviation: none*

Two kinds of aircraft have been given to me, and one instruction about the future. Sixty-four Army MQ-1C Gray Eagles go to the corps and the divisions. Forty-eight Air Force MQ-9A Reapers go to MACV. And I am told to begin at once the work of making the Gray Eagles Vietnamese. I treat the three as three provisions: P018a for the Gray Eagle force, P018b for the Reaper force, and P018c for the programme that hands the Gray Eagles to the Republic. The programme gets its own number because it is a different kind of thing from an aircraft. It is a school, a set of release decisions and a promise of spares, and it will succeed or fail on terms that have nothing to do with the airframe.

My readings of the grant, stated once. Both forces arrive on 1 January 1964, the campaign's default, because no date was given [U]. Both come in their 2026 configurations: the Gray Eagle Extended Range, which is the Army's current aircraft [S2] [S4], and the Reaper Block 5, which is the Air Force's [S7]. Both use GPS and military satellite communications under the standing condition on space constellations (CONFIG `space_constellations`, errata E01 and E02); neither brings user equipment to any historical unit [U]. Munitions come at realistic production rates (A2). Airframes do not. The Army stopped buying Gray Eagles in 2025 and the Air Force stopped buying Reapers before that [S4] [S7], so I read the grant as the fleet: an aircraft lost is gone, and the force shrinks by its accidents and its losses from the day it arrives. If that reading is wrong it changes every figure from 1968 on, and I flag it here rather than bury it.

## §1.1 General Atomics MQ-1C Gray Eagle Extended Range, US Army, 2026 configuration, in five companies at corps and division level — P018a

### D1 · Designation, manufacturer, in-service date, quantity, unit organisation

The Gray Eagle is a patient aircraft with a missile on each wing, and patience is the thing this theater has never been able to buy. A Bird Dog pilot can watch a valley for three hours and must go home. A Gray Eagle can watch it for a day and a half.

**Designation and manufacturer.** MQ-1C Gray Eagle Extended Range (GE-ER), built by General Atomics Aeronautical Systems of San Diego, with ground control stations by Textron and the Tactical Common Data Link by L-3 Communications [S1] [S3]. It is a single-engine, heavy-fuel, medium-altitude, long-endurance aircraft flown from the ground by Army soldiers, armed and sensor-carrying [S1].

**In service.** The MQ-1C first fought in Iraq with the 1st Infantry Division's aviation in June 2010, and the first full company deployed in June 2012 [S2]. The Extended Range version first flew in production form on 29 October 2016 and entered service from 2018 [S2]. The Army ended new procurement in 2025 and is keeping and upgrading the newer aircraft while it looks for a runway-independent successor [S4]. In 2026 this is a mature aircraft at the end of its production life, which is what makes the grant's arithmetic hard: 204 were built in all [S2], and I have 64 of them.

**Quantity.** 64 aircraft [U].

**Organisation in theater.** The Army's company is nine aircraft, five ground control stations, six ground data terminals, a mobile ground control station, three satellite ground data terminals, one automatic takeoff and landing system and 128 soldiers [S1]; deployed, it adds a platoon and goes to twelve aircraft [S2]. I organise the 64 as five deployed companies of 12 and a theater float of 4 [E: the deployed company standard, S2]. "Corps and division level" in January 1964 can only mean the ARVN's four corps, because no American division is in the country until 1965 [H]. So each company begins in general support of one corps, flown and commanded by Americans, its product passed through the corps senior adviser; as American divisions arrive, a platoon of the corps' company is task-organised to each, and the company stays a corps asset [E: my organisation].

| Company | Corps area | Base | First task |
|---|---|---|---|
| A Company | I Corps | Da Nang | The coastal lowlands of Quang Nam and Quang Ngai, the Que Son valley, the approaches from the A Shau |
| B Company | II Corps | Pleiku | The Highlands' roads, Route 19 and the Mang Yang pass, the border approaches of Kontum and Pleiku |
| C Company | III Corps | Bien Hoa | War Zones C and D, the Iron Triangle's edges, Route 13, the Saigon ring |
| D Company | IV Corps | Binh Thuy (Can Tho) | The canals and rivers of the Delta, the U Minh's edges, the Plain of Reeds |
| E Company, float and depot | General support, MACV | Nha Trang | Reinforcement of any corps; the training base of P018c; the four spare aircraft |

A company of twelve with five ground control stations sustains two continuous orbits and surges to three for a few days [E: 12 aircraft at about 80% availability (S2), five stations (S1), and missions of a day or more]. The theater therefore holds about ten places under continuous watch at any hour of the year, and about fifteen for a week. Ten places is a great deal against a war that history watched in snapshots. It is also very few against a country of 44 provinces and a border of more than a thousand kilometres [H].

### D2 · Crew and complement; personnel spaces against the ceiling

Each ground control station is crewed by two soldiers, an aircraft operator and a payload operator, both of the Army's unmanned aircraft operator specialty, under a warrant officer or officer mission commander for the company's flights [E: Army practice; the operator specialty is described in S13]. A continuous orbit needs four to five crews in rotation across twenty-four hours and seven days [E: two-soldier crews on eight-to-ten-hour shifts with rest]. The company's 128 soldiers for nine aircraft [S1] become about 165 for twelve with the added platoon [E: S2's added platoon].

| Element | Strength | Tag |
|---|---|---|
| Five companies at about 165 | ~825 | [E: S1 and S2] |
| Float and theater depot detachment, Nha Trang | ~80–100 | [E: engine and sensor repair, crash recovery] |
| Contractor field service representatives (aircraft, engine, sensor, data link) | ~40–60 | [E: Army practice for fielded unmanned aircraft] |
| Corps and division exploitation and liaison cells, five corps-level and up to six divisional | ~100–140 | [E: imagery analysts and liaison teams carrying video receivers] |
| A provisional battalion headquarters under MACV J-3 | ~50–60 | [E: command, airspace coordination, communications] |
| **Total** | **~1,050–1,200** | [D] |

CONFIG sets no troop ceiling, so these spaces cost no combat battalion. They cost the training pipeline instead. The Army in 1964 has no unmanned aircraft operators, and every one of these soldiers arrives as a 2026 soldier with his 2026 training; the replacements in 1965 do not exist. I read the grant as including the force's rotation, as earlier grants of whole units have been read [M014] [M017]. If it does not, the pipeline must be built in 1964 from scratch, and the 21-week operator course [S13] is the first thing that limits the force.

### D3 · Weapons and payload

The Gray Eagle carries four AGM-114 Hellfire missiles on its wing stations [S1] [S3]. The GBU-44/B Viper Strike glide bomb is an alternative [S2]. Its internal payload is 400 pounds and its centreline hardpoint takes 500 pounds, either an external fuel pod or a sensor [S3].

The Hellfire is a laser-guided missile with a range of about 8 kilometres and a warhead of about 9 kilograms in the multi-purpose variants of the 2020s [E: the published AGM-114K/R family figures]. It kills a truck, a sampan, a crew-served weapon, a small group standing together in the open, or a man in a doorway. It does not kill a dug-in company: four missiles a sortie against a battalion in a bunker complex are a nuisance. Each aircraft designates its own target with its own laser, and it can also designate for other aircraft carrying laser-guided bombs, for the AC-130J's Griffin and Hellfire [M015], and for any laser weapon that later reaches the theater.

The payload's second item is the communications relay [S1]. The aircraft can carry a radio relay over the hills and canopy that break line of sight between a patrol and its base. Against the VHF-FM manpack sets the RVNAF builds and carries, the AN/PRC-10 and AN/PRC-25 class radios of P008b [M008], a relay at 15,000 feet over the Annamite chain gives a company in a valley a voice it does not have from the valley floor [E: VHF-FM line-of-sight geometry; the relay's frequency coverage of the 30–76 MHz band of the PRC-25 is an estimate]. That is a small, unglamorous thing, and it may save more men than the Hellfires.

### D4 · Sensors: triple canopy, night, monsoon

**The sensors.** An electro-optical and infrared turret under the nose, with daylight television, thermal imaging and a laser designator and rangefinder: the AN/AAS-52 Multi-spectral Targeting System family on the aircraft as built [S2]. A synthetic aperture radar with ground moving-target indication in the enlarged nose, the AN/ZPY-1 STARLite [S2]. The Army's Gray Eagles have also carried a Tactical SIGINT Payload and a jamming pod [S2]; I do not read them into this grant, and the dossier assumes the turret, the radar and the relay.

**Against stated targets, in the clear.** From 12,000–15,000 feet the turret detects a man in the open on infrared at about 6–9 kilometres slant range, recognises him as a man at about 3–5, and can tell a rifle on his shoulder from a hoe at about 1.5–2.5 [E: the performance class of MTS-family turrets; no published range was found]. A truck is detected at 10–15 kilometres and identified at 4–6 [E: same basis]. The radar images the ground through cloud and darkness and tracks a moving vehicle or boat at about 20–30 kilometres; it detects men walking only poorly, and not at all among other movement [E: Ku-band tactical SAR/GMTI of this size class].

**Under triple canopy.** Neither sensor sees through closed canopy. The infrared sees heat through gaps: a cooking fire at dusk, a vehicle engine on a trail where the canopy thins, men crossing a stream or a clearing. The radar's Ku-band signal is stopped by the leaves [E: the physics of Ku-band in forest]. So the Gray Eagle does what every sensor in this record has done under canopy: it watches the edges, the fords, the clearings, the paddies the enemy must cross to reach the hamlets, and it sees nothing in the base area itself (POS003-1).

**At night.** Night is where the aircraft is strongest. The infrared is better at night than by day, because the ground cools and men and engines do not; the enemy moves at night precisely because history's eyes could not see then. A main-force battalion breaking contact at dusk across open paddy, which history lost the moment the light went, stays on the screen for as long as it is in the open. This is the single most important fact in this dossier.

**In monsoon.** The turret cannot see through cloud. In the northeast monsoon, from October to January on the coast of I and II Corps, the cloud base sits at about 300–1,000 metres for days at a time [E: climatology of the central coast; the record's own night under the cloud at Hoai Nhon (EV015-2)]. To use the turret the aircraft must come down under it, into the range of every 12.7mm machine gun in the district. The radar works through cloud but sees only movement, not identity. Heavy rain attenuates the Ku-band radar and the Ku-band satellite link together [E: rain fade at Ku-band]. The aircraft has no ice protection fitted and lightning protection is listed only as a growth option [S3], so thunderstorm and icing layers are flown around, not through. In the monsoon the Gray Eagle is a radar with a weapon it cannot aim at anything it cannot identify.

### D5 · Performance

| | Figure | Tag |
|---|---|---|
| Maximum endurance | 42 hours | [S3] |
| Endurance with a sensor pod and two Hellfire (Improved Gray Eagle, 2014 demonstration) | 36.7 hours | [S2] |
| Endurance planned here with four Hellfire, turret and radar | 24–30 hours | [E: weight and drag of four external stores against S2 and S3] |
| Maximum speed | 167 knots true | [S3] |
| Cruise and loiter | about 100–130 knots | [E: loiter practice of the class] |
| Maximum altitude | 29,000 feet | [S3] |
| Working altitude over the South | 10,000–18,000 feet | [E: above the 12.7mm envelope, low enough for the turret] |
| Maximum take-off weight | 4,200 pounds | [S3] |
| Engine | 180-horsepower heavy-fuel piston engine burning jet fuel | [S3] |
| Line-of-sight control range | about 200 nautical miles | [S2] |
| Range under satellite control | about 2,500 nautical miles | [S1] |
| Span, length | 58 feet, 28 feet | [S3] |

Protection is none. The aircraft has triple-redundant avionics and flight controls and redundant control surfaces [S3], which keep it flying after a failure, not after a hit. It has no armour, no threat warning and no countermeasures. Its protection is altitude and the enemy's lack of anything that reaches it.

At 110 knots a Gray Eagle from Pleiku reaches the tri-border in about forty minutes and Kontum's western border in about thirty [E: distance at loiter speed]. From Binh Thuy it reaches the Ca Mau peninsula's tip in about an hour [E: same].

### D6 · Communications, datalink, and talking to ARVN

**Architecture.** Each company controls its aircraft from ground control stations over the Tactical Common Data Link within line of sight, out to about 200 nautical miles from a ground data terminal on a hill or tower [S1] [S2], and beyond line of sight through its three satellite ground data terminals [S1]. Takeoff and landing are automatic: the Gray Eagle's automatic system had made 20,000 launches and recoveries by 2013 and landed in a 26-knot crosswind [S2]. With satellite control a company at Pleiku can fly an aircraft over the Laotian panhandle or the Cambodian border without a terminal forward of the base.

**Getting the picture to the man who needs it.** The Army's way is the One System Remote Video Terminal, which lets a ground unit see the aircraft's video and, at the highest level of interoperability, point its sensor [S2]. The grant gives the aircraft and their companies, not the terminals that 2026 brigades would hold, so I assume each company's liaison cells carry a small number of video receivers to corps, division and selected regimental command posts [E: my reading of what a deployed company brings]. The American adviser at an ARVN regiment will not have one, and the patrol leader will not. He hears the aircraft on the radio.

**Talking to ARVN.** Voice: the operators talk to the ground on VHF and UHF through the aircraft or through the company's ground radios [E: Army practice], and an ARVN battalion is reached through its American adviser's radio, in English. A Vietnamese liaison officer in each company's operations cell, from the corps headquarters, would let the company talk to ARVN directly; I order that from the first week [E: my order]. Video: an ARVN corps commander can sit in front of the corps cell's screen. The risk is the one every provision since memorandum 003 has met. The Joint General Staff and the corps headquarters are penetrated, and what the corps sees the enemy may learn (the INTEL.penetration ledger). The video shows what the aircraft is watching, which tells the enemy where we are looking; the weapons-release net shows when we will fire. Video goes to ARVN corps; target folders and release decisions do not, until the transfer programme (P018c) changes the terms.

**Talking to the rest of the force.** To the AC-130J Ghostriders, the strike aircraft and the artillery, the company passes a GPS coordinate and a laser spot [M015]. The guns of 1964 do not have GPS and fire on map grids that the record found wrong by up to 300 metres in the mountains [X-005]; a coordinate from the aircraft must be converted to the artillery's grid by the fire direction centre, which costs minutes and a margin of error the Hellfire does not have.

### D7 · Domain conditions

**Basing.** The Gray Eagle needs a paved or matted runway of roughly 1,000–1,500 metres for the automatic system, with a surveyed approach [E: the class's practice; no published figure found]. Da Nang, Pleiku, Bien Hoa, Binh Thuy and Nha Trang all have it [H]. Each company needs hangars or shelters for twelve aircraft, revetments for the ground control stations and data terminals, and fuel and ammunition points [E: staff estimate]. These are airfields the Front attacks: Bien Hoa's mortar attack of 1 November 1964 is cancelled in this war's record (EV000-7), but the airfields remain sapper and mortar targets, and from 1967 the 122mm rocket reaches them from 10–11 kilometres [H]. A Gray Eagle on the ground is a light, expensive glider full of fuel; a mortar round in the hangar line costs a quarter of a company. Five more airfield packages also crowd ramps the AC-130J wing already shares at Bien Hoa, Nha Trang and Da Nang (studies/air-war) [M015].

**Survivability over the South.** The enemy's weapons in the South in 1964–67 are small arms, 12.7mm DShK machine guns and, later, some 14.5mm ZPU [H]. The 12.7mm's effective slant range is about 1,500–2,000 metres [E: published effective ranges]. At 10,000–18,000 feet the Gray Eagle is out of reach of everything the Front owns until the SA-7 Strela-2 appears in 1972, whose reach is about 2,300 metres in altitude [E: published figures for the Strela-2]. The aircraft is therefore immune over the South in clear weather. It stops being immune the moment the cloud forces it down, which is exactly when the Front attacks (EV015-4).

**Survivability over the Trail and the North.** Over the panhandle from 1965 the threat is the 37mm M1939, effective to about 3,000 metres, and the 57mm S-60, effective to about 5,000–6,000 metres [E: published effective ranges]. A Gray Eagle at 20,000 feet is above both, and from there its turret can still find trucks at night and its Hellfire can still be dropped into range [E: effective ranges above]. Over the North the SA-2, radar-laid 85mm and 100mm guns and the MiGs kill a 110-knot aircraft with no warning system, and the Gray Eagle does not go there [E: the North's 1965–72 defences against the type's speed].

**Paddy, canopy, laterite.** Not applicable to the aircraft. The relevant ground fact is that its bases and its relief roads must be held.

### D8 · Logistics footprint

**Fuel.** The aircraft burns jet fuel in a diesel. With 900 pounds of internal fuel for a maximum of 42 hours [S3], it burns about 20–25 pounds an hour [D]. A company flying two continuous orbits uses about 1,000–1,300 pounds a day, about 150–200 US gallons [D]. That is a rounding error in the theater's fuel.

**Munitions.** Hellfires at perhaps one to three shots a company a day in an active corps [E: my estimate of engagement rates for a two-orbit company], a few hundred to a thousand a year across the five companies [D]. The constraint is the release decision, not the stock.

**Spares and specialists.** Every spare comes from the United States: engines, sensor turrets, radars, data link modules, propellers, avionics [E: staff estimate]. The 2011 test reliability was poor, a mean time between failures of 25 hours for the aircraft against 100 required [S2]; the Extended Range claims improved reliability [S3], and the Army ran its fleet at over 80% availability by 2012 [S2]. I plan on about 75–85% availability in theater, falling in the wet season [E: S2's 80% against forward conditions]. The engine, the sensor turret and the data link are depot items that the RVN's electronics industry (P008b) can neither make nor repair at board level in 1964; it can make cables, connectors, power supplies and shelters [M008].

**What RVNAF cannot supply.** Everything that flies except the fuel. The ground equipment, the satellite service, the cryptographic keys and the contractor engineers are American.

### D9 · Transferability to ARVN

**It can be transferred, and on an ARVN corps it would do more good than almost anything else the record has given the Republic.** The reasons are three. The Gray Eagle is an Army aircraft flown by enlisted soldiers in two-soldier crews from a truck-mounted station, not a jet needing a pilot trained for two years; the 2026 operator course is 21 weeks [S13]. Its automatic takeoff and landing removes the hardest skill [S2]. And it fits the place where the ARVN is weakest: watching its own flanks and roads at night without an American overhead.

**The training pipeline.** The ARVN of this record already holds what such a pipeline needs at its base: privates and NCOs trained on the 2026 programmes since 1957 [M009] [M010], officers educated before each promotion [M007], and an electronics workforce that has built radios since 1964 [M008]. The missing pieces are English, the technical courses and the release culture. The programme that builds them is P018c (§1.3): English preparation of about six months, the operator and repairer courses, partnered platoons inside the American companies from about 1966, the first Vietnamese company about mid-1967, the last transfer by about the end of 1971 [E: P018c D5].

**What happens to it once transferred.** It flies as long as three American things keep coming: spares and contractor support, satellite service and keys, and Hellfires. All three are appropriations. In history the aid vote of 1974 cut the RVNAF's spares to the point where the VNAF grounded aircraft and the ARVN rationed artillery [H]. A Vietnamese Gray Eagle company in 1974 under that vote would fly from its float and its cannibalised airframes for some months and then stop. And it flies only as long as its aircraft last: 64 was the fleet, and a fleet losing three or four airframes a year from 1964 (D11) has perhaps 25–35 left in 1973 [E: D11's rate over nine years].

### D10 · Employment envelope

**It performs to specification** in the dry season over open ground, at night, against an enemy moving between the canopy and the hamlets, inside about 200 nautical miles of a ground terminal or anywhere under satellite control, above 10,000 feet, and when someone is ready to act on what it sees inside an hour [S2] [E: D4 and D7]. It is excellent at route overwatch ahead of a convoy, at watching a landing zone before the helicopters arrive, at watching an outpost under attack and the road its relief must use, at following a unit that has broken contact across paddy, and at holding a target that a signal, a source or a patrol has located (POS017-2).

**Performance collapses** under closed canopy, entirely; under low cloud, where it becomes a radar without identity or must descend into the guns; in heavy rain and thunderstorms, which close the radar, the satellite link and the aircraft's own flight envelope together; over the North and over defended parts of the Trail below 20,000 feet; and wherever no reaction force, gun or aircraft can arrive before the enemy reaches the trees again [E: D4 and D7].

**Over weeks.** A company sustains two orbits for months, because its crews are rotated and its aircraft fly long missions on little fuel [E: staff estimate]. The dimension that wears is the operators' attention: hours of watching empty paddy and canopy, with a fleeting chance of a shot at the end, degrade judgment faster than they degrade the aircraft [E: the documented experience of US unmanned aircraft crews; no source consulted measured it]. A company used every night for every outpost call will spend its orbits on alarms. A company used against a plan will watch the places that matter.

**Electronic warfare.** The enemy of 1964–75 has no capability to jam a Ku-band satellite link or a CDL data link and no means of spoofing GPS [E: the enemy's known equipment]. It can listen to the voice nets in the clear, and it does [M017].

### D11 · Failure modes

**What breaks first** is the link in the wet season: rain fade on the satellite and data links, a lost-link that sends the aircraft home on its preprogrammed route, and an orbit empty for the hours of the storm [E: staff estimate]. Second is the engine: a piston engine at the end of its overhaul interval in a humid, sandy environment [E: staff estimate]. Third is the base: a mortar round in the hangar line or the ground control stations, which takes a company down for days.

**Partial failure** looks like a company with eight of twelve aircraft flyable and one orbit instead of two. That is the normal state of the wet season, not an emergency [E: staff estimate].

**Total failure** of a company is a base overrun or burned, or a cryptographic compromise that grounds the satellite link until new keys arrive. The corps then reverts to history's eyes for days: the O-1 Bird Dog, the OV-1 Mohawk, the patrol [H].

**Losses.** I found no published mishap rate for the Gray Eagle. At about 88,000 flight hours a year across ten orbits [D], an accident rate of a few per 100,000 flight hours, typical of medium-altitude unmanned aircraft, costs about two to four airframes a year destroyed [E: the order of magnitude of US unmanned-aircraft destroyed-aircraft rates]. Combat losses over the South should be few until 1972; under the cloud, and over the Trail below 20,000 feet, they will not be zero [E: D7]. I plan on three to four aircraft lost a year, with the four-aircraft float absorbing the first year [E: staff estimate].

**A crashed aircraft is a technology loss.** A Gray Eagle that comes down in Laos or in a VC base area carries a 2026 turret, radar, data link and cryptographic equipment [E: staff estimate]. The enemy will carry its pieces to Hanoi and Hanoi will give them to Moscow, and Moscow in 1965 will learn more from a crashed MQ-1C than from any other object in the theater. The aircraft must be destroyed where it falls, by an air strike if necessary, and that rule must be standing from the first day.

### D12 · Degradation curve

**Month one** is the best month of the force's life for its aircraft and its crews: new airframes, a full float, 2026 crews at full proficiency [E: staff estimate]. The worst thing about month one is that no one in Vietnam knows how to use it. The corps senior advisers and the ARVN corps commanders have never seen full-motion video, and the first weeks will be spent watching things that do not matter.

**Month twelve.** Crew proficiency at the flying task stays high, because the task is routine and the crews fly constantly. Proficiency at the war rises steeply, because by the end of 1964 the operators know their corps' roads, fords and village patterns by sight [E: staff estimate]. Mission-capable rates fall from about 85% to about 75–80% in the first wet season, as the engines and sensor turrets meet humidity and dust [E: S2's availability against forward conditions]. Spares depth is what declines first: every spare crosses the Pacific, and the depot at Nha Trang will learn within months which items to stock three deep. The float of four is exhausted by the end of the first year if losses run at three to four [E: D11].

**After year one** the force is a wasting asset in numbers and an appreciating one in skill. By the end of 1967 the theater holds about 50–54 aircraft, not 64, and four companies at full strength or five at short strength [E: three to four lost a year from 1964].

### D13 · Comparative benchmark

**Against history's battlefield surveillance.** The Army's OV-1 Mohawk carried side-looking radar, infrared and cameras over the South, and 65 were lost in the war; the O-1 Bird Dog, the eyes of every forward air controller and artillery observer, lost 476 across the US services (studies/air-war) [H]. A Mohawk sortie was three to four hours, a Bird Dog's about the same, and neither could see the ground at night except as infrared film developed later or flares dropped now [E: endurance of the types]. A Gray Eagle orbit is 24 hours a day of live infrared video [D: D1]. One Gray Eagle company in a year provides about 17,500 hours of continuous watch [D: two orbits]; an Army observation company of history in a year flew a fraction of that over the same corps, almost all of it by day [E: sortie length and night limitations of the O-1 and OV-1]. The margin is a multiple of five to ten in hours over the ground and of something larger at night, where history had almost nothing [E: staff estimate].

**Against history's drones.** The Ryan Model 147 Lightning Bug flew 3,435 sorties over China, North Vietnam and North Korea in eleven years from August 1964, mostly with film, and 578 were lost [S11]. Five Gray Eagle companies fly that many sorties in about four months and see live [D: ten orbits of roughly a day each]. The comparison is unfair to the Lightning Bug, which flew over the North's defences, but it states the scale.

**Against this war's own instruments.** The RQ-4B Global Hawk sees movement in the open across 20,000–40,000 square kilometres with radar and has no camera and no weapon [M003]; the Gray Eagle sees perhaps a hundredth of that area at once, in colour and infrared, with identity and a missile. The two are complementary: the Global Hawk says something is moving on the road; the Gray Eagle goes to look. The AC-130J Ghostrider sees and shoots at night with better turrets and much more firepower [M015], but its sortie is about five to six hours and it is the most valuable aircraft over an outpost under attack; the Gray Eagle is the aircraft that watches the outpost before the attack and the relief road during it, so that the gunship is sent where the attack is, not where the call came from [E: staff estimate].

### D14 · Negative specification
<!-- card:negative P018a -->
The Gray Eagle cannot see under closed canopy, by camera, infrared or radar; it sees the enemy only where he comes into the open. It cannot see through cloud with its turret, and in the northeast monsoon on the coast it must descend under a 300–1,000-metre cloud base into 12.7mm range or work by radar alone, which shows movement without identity [E: coastal climatology]. It cannot tell a cadre from a farmer and does nothing against the VCI unless someone else has named the house. It is not a strike aircraft: four Hellfires kill a truck, a boat, a gun or a few men, never a dug-in unit. It does not fix a unit; it watches it, and the watch is worth what a gun, a gunship or a lift company can deliver before the unit reaches the trees. Ten continuous orbits is the theater's total, not ten per corps. It cannot fly over the North or the defended passes below 20,000 feet [E: the enemy's guns]. It cannot be replaced: an aircraft lost is gone, and the force shrinks by about three to four aircraft a year. Its video cannot go to ARVN below corps without going to the enemy. Transferred, it flies only on American spares, satellite service, keys and Hellfires.
<!-- /card -->

### D15 · What it denies the enemy
<!-- card:denies P018a -->
The night and the open ground between the canopy and the hamlets, wherever an orbit is: the withdrawal across paddy after an attack, the ambush laid beside a road, the crossing of a river, the approach to an outpost and the column waiting for its relief. Within an orbit, breaking contact at dusk stops being free.
<!-- /card -->

### D16 · Honest verdict
<!-- card:verdict P018a -->
The Gray Eagle gives each of the four corps something history never gave them: a continuous, live, night-capable watch over the places the enemy must cross, with a missile attached. It will make breaking contact in the open costly for the first time, protect convoys, landing zones and relief columns from ambushes laid outside the trees, and make the night defence of posts better aimed. Its effect is concentrated on the main-force war's edges and the outposts' nights; it does nothing under the canopy, little in the monsoon cloud and nothing against the infrastructure alone. Ten orbits is a real but bounded force in a country this size, and it is a wasting one in airframes. A strong provision for finding and holding the enemy in the open, and the provision most likely in this record to become a real Vietnamese capability, if the transfer is built and paid for.
<!-- /card -->

<!-- card:figures P018a -->
- Quantity: 64 MQ-1C Gray Eagle Extended Range [U]; five companies of 12 at Da Nang, Pleiku, Bien Hoa, Binh Thuy and Nha Trang and a float of 4 [E: deployed company of 12, S2]
- Company: 9 aircraft, 5 ground control stations, 3 satellite terminals and 128 soldiers [S1]; about 165 with 12 aircraft [E: staff estimate]
- Orbits: about 2 continuous per company, 10 for the theater; surge 3 per company for days [E: S1, S2 availability]
- Endurance: 42 h maximum [S3]; 24–30 h with four Hellfire, turret and radar [E: staff estimate]
- Speed 167 KTAS maximum [S3]; ceiling 29,000 ft [S3]; working altitude over the South 10,000–18,000 ft [E: staff estimate]
- Control: line of sight about 200 nm [S2]; satellite about 2,500 nm [S1]; automatic takeoff and landing [S2]
- Weapons: four AGM-114 Hellfire [S1]; Hellfire range about 8 km [E: AGM-114K/R family]
- Sensors: AN/AAS-52 class EO/IR turret with laser designator; AN/ZPY-1 STARLite SAR/GMTI [S2]; communications relay [S1]
- Personnel: about 1,050–1,200 US spaces [E: staff estimate]
- Losses: about 3–4 airframes a year, none replaced [E: no published mishap rate found]; about 50–54 left at the end of 1967 [E: staff estimate]
<!-- /card -->

## §1.2 General Atomics MQ-9A Reaper Block 5, US Air Force, 2026 configuration, as MACV's armed reconnaissance group — P018b

### D1 · Designation, manufacturer, in-service date, quantity, unit organisation

The Reaper is a hunter. It flies higher, faster and farther than the Gray Eagle, carries three times the weapons, sees better and costs about a third of what a manned strike aircraft costs to keep over a target [S9]. In the wars of 2001–2020 it was the instrument that followed a man from his house to his meeting for a week and then struck him on the road. In 2025–26 it was also the instrument that an enemy with modern missiles shot down in numbers [S7] [S10]. Both facts matter here.

**Designation and manufacturer.** MQ-9A Reaper, Block 5, built by General Atomics Aeronautical Systems [S5]. Honeywell TPE331-10GD turboprop of 900 shaft horsepower [S5]. Multi-Spectral Targeting System B (MTS-B) turret and a synthetic aperture radar [S5] [S6], the AN/APY-8 Lynx in Air Force service [E: the radar's usual designation; S5 names only "synthetic aperture radar"].

**In service.** Initial operational capability October 2007 [S5]. The Air Force held 351 in 2022; after the losses of 2023–26, including a reported 45 in the operations against Iran in 2026, about 135 remained in service in May 2026, and production has ended [S7]. Forty-eight is about a third of the Air Force's remaining fleet [D].

**Quantity.** 48 aircraft [U].

**Organisation.** I take the Reapers as a provisional group of three squadrons of 16 under MACV's air component, 2nd Air Division and later Seventh Air Force [H], with group operations and its mission control at Tan Son Nhut [E: my organisation].

| Squadron | Base | Primary area |
|---|---|---|
| First | Da Nang | I Corps, the DMZ, the Laotian panhandle from Tchepone north to the Mu Gia pass |
| Second | Pleiku | II Corps' border, the tri-border, the panhandle south of Tchepone and the Bolovens |
| Third | Bien Hoa | III and IV Corps, the Cambodian border, the Saigon ring, the coast and the Delta's waterways |

The Air Force maintained 56 continuous lines with 135 aircraft in 2026 [S7], about 2.4 aircraft a line. On that ratio 48 aircraft could support about 20 lines; the limit in Vietnam is crews and launch-and-recovery capacity at three bases rather than airframes, and I plan on 12–14 continuous lines with a surge of about 18 [E: 48 aircraft at about 90% availability (S8), in-theater crews].

### D2 · Crew and complement; personnel spaces against the ceiling

A mission crew is a pilot, a sensor operator and a mission intelligence coordinator, briefed by a mission support analyst [S12] [S5]. In 2026 most Reaper crews fly from the United States by remote split operation, with only the launch and recovery element forward [S5] [S6]. That arrangement rests on a terrestrial and satellite backbone that relays the aircraft's links to Nevada [E: staff estimate]. In 1964 the satellites exist by condition; the fibre, the relay stations and the network do not, and I do not read the condition as building them (E01's distinction between constellations and ground equipment) [U]. So the whole group lives in Vietnam: mission control at Tan Son Nhut, launch and recovery at each base.

| Element | Strength | Tag |
|---|---|---|
| Mission crews for 12–14 lines, about 10 three-person crews a line | ~400–450 | [E: 24-hour lines, shift and rest] |
| Launch and recovery elements, three bases | ~120–150 | [E: staff estimate] |
| Maintenance and contractor field engineers | ~550–650 | [E: the 432nd Maintenance Group's 400 airmen for a larger fleet flying from home (S8), scaled for forward basing] |
| Processing, exploitation and dissemination cell, in shifts | ~350–420 | [E: analysts and screeners on the 2026 model] |
| Group and squadron headquarters, weather, intelligence, communications, security, weapons loading | ~550–650 | [E: staff estimate] |
| **Total** | **~2,000–2,300** | [D] |

No troop ceiling applies. The pilots are the scarce item: in 2026 they are rated officers and enlisted pilots trained for a year or more, and the force has none in reserve in 1964. As with the Gray Eagle, I read the grant as including the force's rotation.

### D3 · Weapons and payload

The Reaper carries about 3,750 pounds of payload [S5]: AGM-114 Hellfire missiles, the 500-pound GBU-12 Paveway II laser-guided bomb, the 500-pound GBU-38 JDAM and GBU-54 Laser JDAM, and the GBU-49 Enhanced Paveway II [S5]. The standard armed load here is four Hellfires and two 500-pound bombs, GBU-12 or GBU-38 [E: a common operational load among the types in S5].

That load is a step above the Gray Eagle's. A GBU-12 or GBU-38 destroys a bunker, a ferry, a truck park's vehicles in one spot, a building, a small bridge or a gun position, which a Hellfire does not. The GBU-38 needs only a coordinate and works through cloud, which means a Reaper with a radar track or a coordinate from the coordinate cell [M005] can strike a fixed target in the monsoon. The aircraft lases for its own weapons and for any other aircraft with laser bombs.

The Reaper has no gun and no rocket, and its six weapons are what it has for a mission of 14–20 hours [E: D5].

### D4 · Sensors: triple canopy, night, monsoon

**The sensors.** The MTS-B turret combines an infrared sensor, colour and monochrome daylight television, short-wave infrared, an image-intensified television, a laser rangefinder and designator and a laser illuminator [S5] [S6]. The synthetic aperture radar images the ground through cloud and tracks moving targets [S5].

**Against stated targets.** From 20,000–25,000 feet the MTS-B detects a truck at night at 15–20 kilometres slant range and identifies it at 6–9, detects a man in the open at about 8–12 and tells a weapon from a tool at about 3–4 [E: performance class of the MTS-B; no published range was found]. The radar finds moving vehicles at 30–50 kilometres and images fixed targets in any weather [E: the Lynx class]. The short-wave infrared sees through haze and smoke better than the thermal channel [E: staff estimate].

**Under triple canopy.** No better than the Gray Eagle: nothing through closed canopy, heat through gaps, a radar stopped by leaves. The short-wave channel does not change that. In the panhandle the open stretches of road, the fords, the passes and the cuts where the canopy has been cleared or bombed are visible; the bypasses under trees are not (studies/air-war) [M003].

**At night.** As with the Gray Eagle, night is its best time, and the Trail's traffic moves at night. A truck's engine and exhaust stand out on infrared from 20,000 feet [E: thermal contrast at night]. History's night sensors on the Trail were the AC-130A's night observation and infrared devices, the Igloo White seismic and acoustic sensors and the Black Crow ignition detector [H]; the Reaper sees the truck itself and can follow it.

**In monsoon.** Cloud blinds the turret. The southwest monsoon over the panhandle, from May to September, closes most of the road season anyway, which is why the Trail ran in the dry season [H]. In the northeast monsoon over I Corps and the coast, the Reaper can work by radar and strike fixed targets with the GBU-38 on coordinates, but it cannot identify a moving target under cloud and must not fire on one. It is somewhat better in weather than the Gray Eagle because it is faster, has more power and can climb over weather to reach its area [E: staff estimate]; it is not an all-weather hunter.

### D5 · Performance

| | Figure | Tag |
|---|---|---|
| Endurance, maximum | up to 27 hours | [S7] |
| Endurance, extended-range configuration | up to about 30 hours | [S9] |
| Endurance with four Hellfire and two 500-pound bombs | about 14–20 hours | [E: drag and weight of six external stores] |
| Cruise speed | about 200 knots | [S6] |
| Ceiling | up to 50,000 feet | [S6] |
| Typical working altitude | 20,000–30,000 feet | [S10] |
| Range | 1,000 nautical miles (extended range 1,400) | [S5] |
| Maximum take-off weight | 10,500 pounds (extended range 11,700) | [S5] |
| Fuel | 4,000 pounds (extended range 6,000) | [S5] |
| Span, length | 66 feet, 36 feet | [S5] |

At 200 knots a Reaper from Da Nang reaches Tchepone in about 30 minutes and the Mu Gia pass in about an hour; from Bien Hoa, the Fishhook's border in about 20 minutes [E: distance at cruise]. With 14–20 hours of endurance armed, a sortie gives about 12–17 hours on station within 200 nautical miles of its base [D].

Protection: none. No threat warning is fitted by default, and the podded self-protection systems that exist are not standard [S10].

### D6 · Communications, datalink, and talking to ARVN

**Architecture.** The Reaper is flown by line of sight from its launch-and-recovery station for takeoff and landing, and beyond line of sight through a Ku-band satellite link for the mission [S5] [S6]. Here both elements sit in Vietnam (D2). With the satellite link, mission control at Tan Son Nhut can fly a Reaper anywhere its fuel reaches: the panhandle, the Cambodian border, the Gulf of Tonkin. The satellite link adds about 1.5–2 seconds of delay to the crew's control of the sensor [E: geostationary round-trip latency], which matters for a moving target in a turn and not otherwise.

**The video.** The video goes to the group's exploitation cell and to the requesting headquarters by satellite and by the ground network: MACV, Seventh Air Force's command post, the airborne battlefield command and control centre over Laos, the corps headquarters [E: staff estimate]. History's forward air controllers in O-1s, O-2s and OV-10s had no video receivers, and the grant gives none; the Reaper talks to them by voice on UHF and VHF through the aircraft's radios [E: the aircraft's radio fit]. A forward air controller can therefore direct a Reaper's weapons, or a Reaper can mark a target for him with its laser and its description, but they cannot share a picture.

**Talking to ARVN.** Through the American advisers and the combined command's air support channels, in English [M012]. A VNAF liaison officer in mission control from the first month speeds the passing of ARVN requests and VNAF strikes [E: my order]. The release of Reaper weapons stays with American crews and American clearance in 1964–73, and the province chief's or district chief's clearance governs fire in the South, as it governs the gunships' [X-015].

**Clearance outside the South.** Strikes in Laos are cleared by the ambassador in Vientiane under the rules the record holds, from the opening of armed reconnaissance in December 1964 [H] (CONFIG `laos_ground` MODELLED; `bombing_north` terms). The Cambodian base areas may be watched from the border but not struck while `cambodia_air` is MODELLED: the turret's slant range lets a Reaper over Tay Ninh look perhaps 10–15 kilometres into Cambodia, and the radar farther [E: slant range from 20,000–25,000 feet]. An overflight of Cambodia for reconnaissance is a political decision with a political price; I do not assume it.

### D7 · Domain conditions

**Basing.** The Reaper needs a paved runway of about 1,500–1,800 metres and a launch-and-recovery station [E: the type's practice]. Da Nang, Pleiku and Bien Hoa all have runways that served jets [H]. It needs hangars and shelters, revetments for its ground stations, and security against sappers and rockets: sixteen Reapers on a ramp are worth about half a billion dollars [D: $30–50 million each, S7].

**Survivability over the South.** Immune at 20,000 feet to everything the Front owns until 1972, and above the SA-7's reach after it (as for the Gray Eagle, D7 of §1.1) [E: published effective ranges].

**Over the Trail.** The 37mm and 57mm guns of the panhandle do not reach 20,000–25,000 feet with effect [E: their effective ranges]. The 85mm and 100mm guns do, in the North and wherever Hanoi moves them into Laos [E: the KS-12 and KS-19 reach well above 25,000 feet]; and in history SA-2 battalions came into the passes and the panhandle late in the war [H]. The record has the enemy moving 37mm battalions to the crossings a year early in response to the gunships (studies/air-war) [X-015]; against Reapers, he would bring the heavy guns and, when he can, the missiles. Until he does, the Reaper over the panhandle is safe at altitude in clear weather.

**Over the North.** No. The SA-2, the radar-laid heavy guns and the MiG-21 will kill a 200-knot aircraft with no warning receiver at a rate the 2025–26 experience makes plain. The Houthis, with far less than Hanoi's 1966 air defence, brought down at least 12 and probably 18 or more Reapers in about eighteen months [S10]. The Reaper may cross the DMZ into Route Package 1 before the missiles arrive in 1965, and for a combat search-and-rescue overwatch where the risk is worth an airframe. It does not go to Hanoi.

### D8 · Logistics footprint

**Fuel.** JP-8 or JP-4 [E: staff estimate]. With 4,000 pounds of fuel for a mission of up to 27 hours [S5] [S7], about 150–250 pounds an hour [D]. A group flying 13 lines uses about 50,000–75,000 pounds a day, about 7,500–11,000 US gallons [D]. That is about the fuel of five to eight F-4 sorties [E: F-4 sortie fuel], negligible against the theater's air war.

**Munitions.** At perhaps two to four weapons a line a day in an active season, 10,000–15,000 weapons a year [E: staff estimate]. Hellfire production in the 2020s ran in the thousands a year [E: no source consulted]; the realistic production limit (A2) is felt, not binding, and the 500-pound bombs are plentiful.

**Spares and specialists.** Everything from the United States: engines, turrets, radars, satellite terminals, avionics. Mission-capable rate about 90% at home in 2013–14 [S8]; forward, in a humid climate with long supply lines, about 80–85% [E: staff estimate]. Contractor field engineers are essential at each base [E: staff estimate].

**What RVNAF cannot supply.** All of it, including the pilots. The Reaper is not part of the transfer programme, and should not be (D9).

### D9 · Transferability to ARVN

**I do not recommend transferring the Reaper, and the grant does not ask for it.** The Gray Eagle is an Army aircraft flown by enlisted crews; the Reaper is an Air Force aircraft whose pilots are trained to the standard of an instrument-rated aviator, whose weapons include 500-pound bombs, and whose most valuable missions over Laos depend on American clearance and American intelligence. The VNAF of this record has its own heavy new instrument in the AC-130U gunships of P015b, which it has been building a wing to fly since 1967 [M015]. Its pilot pipeline is its binding constraint, and a second high-skill aircraft would compete for the same men.

If a transfer were ordered, the VNAF could fly the Reaper from about 1970 with pilots drawn from its multi-engine force after a training pipeline of about two years [E: staff estimate], and the aircraft would face the same three dependencies as the Gray Eagle (spares, satellite, weapons), with a fourth: the release of the 500-pound bomb and the Laotian target to a Vietnamese crew, which the ambassador in Vientiane would not grant [E: staff estimate]. In 1974 under the aid vote they would stop flying first, because they cost the most.

### D10 · Employment envelope

**It performs to specification** in the dry season over the panhandle's open roads and fords at night; over the Cambodian border's crossings; over the South's open country in clear weather; on a house, a boat or a vehicle that someone else has named, for as many days as it takes to learn the pattern of life; and over a downed crew in Laos while the rescue forces come. It performs within about 200 nautical miles of its bases at full station time, and to the extent of its fuel anywhere the satellite reaches.

**Performance collapses** under canopy, entirely; in the southwest monsoon over the panhandle, which closes the season as well as the sky; under low cloud, except for strikes on coordinates; against moving targets it cannot identify, which it must not strike; over the North and any defended part of Laos; and where clearance takes longer than the target stays still.

**Over weeks.** The Reaper force's unusual strength is persistence over weeks on one problem. The counter-network campaigns of 2003–20 depended on it: an aircraft that watched one compound for ten days learned more than any number of single passes [E: the documented practice of the F3EAD cycle, which P012b is built on [M012]]. Here the problem is that the infrastructure's houses look like every other house and its couriers walk, under trees and among people. The pattern of life is readable in a hamlet in the open Delta and almost unreadable under the rubber or the canopy.

### D11 · Failure modes

**What breaks first** is the satellite link in rain, as for the Gray Eagle, and with it the mission beyond line of sight [E: staff estimate]. Then the turboprop and the turret, at forward rates [E: staff estimate].

**Partial failure** looks like a group flying 9–10 lines instead of 13, with the panhandle uncovered on the nights of a storm front [E: staff estimate].

**Total failure** comes from a base attack (three bases carry the whole group), from a cryptographic compromise, or from the loss of mission control at Tan Son Nhut. Tan Son Nhut must therefore have a second control site, at Da Nang [E: my order].

**Losses.** Accidents at a few per 100,000 flight hours on about 110,000 hours a year [D: 13 lines] cost about two to three airframes a year destroyed [E: US unmanned-aircraft destroyed-aircraft rates, order of magnitude]. Combat losses over Laos from 1965–67, to the heavy guns the enemy brings and to the occasional mistake under cloud, I estimate at about 10–14 aircraft across the three years [E: my judgment from the 2025–26 experience against a far weaker defence, S10, and the panhandle's guns]. The force is then about 30–35 aircraft by the end of 1967 [D: 48 less these losses]. It is the most expensive wasting asset in the record.

**A crashed Reaper is a technology loss** of a higher order than a crashed Gray Eagle: its turret, radar, satellite terminal and cryptographic equipment are the 2026 Air Force's [E: staff estimate]. Every loss over Laos or the North must be destroyed on the ground or accepted as a gift to the Soviet Union. This is a real cost, and it is a cost on the technological balance of the Cold War, not only on this war.

### D12 · Degradation curve

**Month one** the group has 48 aircraft, 2026 crews, and in January 1964 almost no targets worth its weapons: there are no trucks on the Trail yet, the main force is in its base areas, and the infrastructure has to be found by someone else before the Reaper can follow it [H]. Its first year is a watch over the South and the border, and its best work is learning the country.

**Month twelve** proficiency at the war is high and rising; the crews know the roads of the panhandle and the border's crossings. Availability falls from about 90% to about 80–85% under forward conditions [E: S8 against forward conditions]. What declines first is the stock of aircraft, not their availability: by the time the Trail's traffic grows in 1965, two to three Reapers will have been lost to accidents [E: staff estimate].

**After 1965** losses over Laos accelerate the decline, and the force is a group of two squadrons in all but name by 1968 [E: D11].

### D13 · Comparative benchmark

**Against history's armed reconnaissance on the Trail.** History's night truck-killers were the AC-130A and later the AC-130E Spectre, the B-57G and the fighters with flare ships, cued by Igloo White's sensors [H]. In this war the gunships are the 64 AC-130J Ghostriders, which engaged about one track in three within twenty minutes on the Global Hawk's radar in 1965–66 (studies/air-war) [X-015]. A Ghostrider sortie is about five to six hours and its crew is nine [M015]; a Reaper line is 24 hours for a crew of three in a building. The Reaper carries about a tenth of the gunship's firepower and sees about as well. Its margin over the gunship is persistence and expendability: a line on a ford all night, every night, at no risk to a crew, and a lost aircraft rather than a lost crew of nine [E: staff estimate]. Its margin under the gunship is firepower: one truck, perhaps two, per weapon, and six weapons a sortie.

**Against the fighter on road reconnaissance.** An F-4 on armed reconnaissance spent 20–40 minutes over the road and saw little at night from 500 knots [E: sortie profiles]. Its losses on the Trail were heavy throughout [H]. A Reaper line replaces perhaps two to four fighter sorties a night of road reconnaissance in watch-time and a fraction of one in weapons [E: staff estimate].

**Against this war's own instruments.** The RQ-4B shows movement over a very large area without identity or weapon [M003]; the Reaper confirms and kills inside it. The U-2S finds the new road and the new park [M003]; the Reaper watches it for days. The Gray Eagle does the Reaper's work on a smaller scale and closer in; the Reaper has the speed and endurance for the border and the panhandle, which the Gray Eagle has only under satellite control and at lower speed.

**Against history's drones.** The Lightning Bug's 3,435 sorties in eleven years [S11] are about what the Reaper group flies in eight to nine months, with live video, a weapon and recovery on a runway rather than by helicopter snatch [D: 13 lines of about a day each].

### D14 · Negative specification
<!-- card:negative P018b -->
The Reaper cannot see under canopy and does not see the Trail's bypasses, parks and depots under the trees. It cannot identify a moving target under cloud and must not strike one. It carries six weapons a sortie: it kills trucks one or two at a time and does not reduce the tonnage arriving in the South by more than a few percent, because the Trail's capacity exceeds its need and its repair is fast (A7). It cannot survive over the North or against the SA-2, the MiG-21 or radar-laid 85mm and 100mm guns; it has no threat warning [S10]. It cannot strike in Cambodia while cambodia_air is MODELLED, and in Laos only what the ambassador clears. It cannot name a VCI cadre; it follows one that a source or a signal has named, and only in the open. It has no remote split operation in 1964: its crews, maintainers and analysts all live in Vietnam. It cannot be replaced: about 30–35 of 48 remain at the end of 1967. It is not for transfer to the VNAF.
<!-- /card -->

### D15 · What it denies the enemy
<!-- card:denies P018b -->
The night on the open stretches of the Trail and the border crossings: a truck at a ford or a ferry under a Reaper line is watched and struck by the aircraft that sees it. The anonymity of a cadre's house or courier once someone has named it: a named address is watched until it is struck or raided. The safety of a downed American crew's surroundings in Laos for the hours before rescue.
<!-- /card -->

### D16 · Honest verdict
<!-- card:verdict P018b -->
The Reaper gives MACV a persistent armed eye that can stay on one problem for days, and that is new in this war. Its greatest value is likely to be the least visible: confirming and following the targets that the task force, the Activity and Delta have named, so that a raid goes to the right house on the right night, and watching over downed crews in Laos. On the Trail it kills trucks at night with a precision history never had and reduces the tonnage arriving by a few percent, no more. It is blind under canopy and cloud, useless over the North, expensive, irreplaceable and a technology risk every time one falls in Laos. A real improvement in finding, holding and striking in the open, and a modest one in the interdiction arithmetic.
<!-- /card -->

<!-- card:figures P018b -->
- Quantity: 48 MQ-9A Reaper Block 5 [U]; about a third of the USAF's 135 in May 2026 [S7] [D]
- Organisation: three squadrons of 16 at Da Nang, Pleiku and Bien Hoa; mission control at Tan Son Nhut; no remote split operation [E: staff estimate]
- Lines: 12–14 continuous, surge about 18 [E: 90% availability, S8]
- Endurance: up to 27 h [S7]; about 14–20 h armed [E: staff estimate]; cruise 200 kt, ceiling 50,000 ft [S6]; range 1,000 nm [S5]
- Weapons: Hellfire, GBU-12, GBU-38, GBU-49, GBU-54 [S5]; standard load four Hellfire and two 500-lb bombs [E: staff estimate]
- Sensors: MTS-B turret (IR, colour and monochrome TV, SWIR, image intensifier, laser designator) and SAR [S5]
- Crew: pilot, sensor operator, mission intelligence coordinator [S12]
- Personnel: about 2,000–2,300 US spaces [E: staff estimate]
- Cost: $30–50 million each [S7]
- Losses: 2–3 a year to accidents; about 10–14 over Laos in 1965–67; about 30–35 left at the end of 1967 [E: staff estimate]; at least 12, probably 18 or more, lost to the Houthis' weaker defences in 2023–25 [S10]
<!-- /card -->

## §1.3 RVNAF Gray Eagle transfer programme, begun on arrival — P018c

### D1 · Designation, manufacturer, in-service date, quantity, unit organisation

*An institutional provision: the fields keep their numbers and are read as the procedure directs.*

The instruction is to begin at once. I take it literally: the first Vietnamese candidates are chosen in the first month, and the programme's design assumes that the Republic will fly these aircraft itself before the Americans leave, not after.

**Designation.** RVNAF Gray Eagle Transfer Programme, a combined MACV and Joint General Staff programme under the combined command of memorandum 012 [M012] [U]. No real programme of this kind exists. Its models are the Army's 2026 operator and repairer courses [S13], the foreign-military-sales training that the US gives allied air forces flying the Reaper [E: the programmes for the British, French, Italian and other Reaper operators], and the record's own experience in handing the AC-130U to a VNAF that had to build a wing to fly it from 1967 [M015].

**Quantity.** One programme [U]. About 800–900 Vietnamese trained by the end of 1971 [E: five companies of about 140 at Vietnamese manning, a depot and a school cadre, and 20–25% wastage in training].

**Organisation.** A programme office at MACV J-3 with an ARVN deputy; an English-language detachment at Saigon; a Gray Eagle school at Nha Trang with E Company and the four float aircraft as its training fleet; partnered Vietnamese platoons in each American company; and from the first transfer a US advisory detachment in each Vietnamese company [E: my organisation].

**Which service.** The ARVN, not the VNAF. The aircraft are corps and division assets and belong where the ARVN corps commander can task them. This matches the Army's own logic for the Gray Eagle [S1] and keeps the VNAF's scarce aircrew for the gunships [E: staff estimate].

### D2 · Crew and complement; personnel spaces against the ceiling

**US spaces:** about 180–240 [E: staff estimate]. Instructors for operators, repairers, mission commanders and imagery analysts, about 70–90; a programme office of about 20; an English-language detachment of about 30–40, much of it contractor; partnered-platoon cadres in each company, about 40–60; and the advisory detachments of the Vietnamese companies as they form, about 15 each [E: staff estimate]. No ceiling applies.

**Vietnamese:** about 140 a company at Vietnamese manning, lower than the American 165 because the depot and the contractors remain American for years [E: staff estimate]. Five companies, a depot section and a school cadre: about 700 in post, about 800–900 trained [E: staff estimate].

**Where they come from.** Operators from the ARVN's NCOs and junior enlisted, who in this record have been trained on the 2026 basic course and, as NCOs, on the 2026 professional education since 1957 [M009] [M010]. Repairers from the ARVN's signal and ordnance technicians and from the electronics workforce of the plants at Bien Hoa and Go Vap [M008]. Mission commanders from lieutenants and captains of the officer corps educated on the 2026 model [M007]. Imagery analysts from the ARVN's intelligence branch [E: staff estimate].

### D3 · Weapons and payload

*Read as instruments and authorities.*

The programme's instruments are four. **Courses**: English, operator, repairer, mission commander, analyst, and an advanced course for instructors so that the school becomes Vietnamese. **Partnering**: Vietnamese crews flying in American companies under American command before their own companies form. **Release decisions** by Washington, one for each element that a transfer requires: the aircraft and ground stations, the satellite service and cryptographic keys, the Hellfire, and the video and data links to Vietnamese headquarters. **Money**: the aircraft cost nothing to transfer, but their spares, contractor engineers, satellite service and missiles must be funded each year in the military aid to the RVNAF.

The programme can compel nothing from the Joint General Staff. It can withhold an aircraft from a company whose commander is not ready, and it can set standards that a crew must meet to fly; it cannot choose the corps commander, stop a coup or stop the corps commander from using his aircraft as his personal reconnaissance against his rivals [E: staff estimate]. The record's officer board (P007c) helps here: the men who command these companies will have been selected on written criteria [M007].

### D4 · Sensors: triple canopy, night, monsoon

*Read as information inputs.*

The programme learns whether it is working from five measures, each with a weakness. Crew qualification rates on the American standard, which are reliable because the test is flown. Aircraft availability in Vietnamese companies against American ones, which is reliable because the maintenance data are kept by the contractor. Mission outcomes, which are less reliable: the corps' reports of what its aircraft found and struck are produced by the organisation being measured (A13). The advisers' reports on the company's tasking, which are honest in this record's selected advisory corps [M006] and partial. And the counter-intelligence record of the companies, which is the measure that matters most and the one most likely to be learned late.

### D5 · Throughput and capacity

*Read as throughput and the rate limit.*

| Stage | Length | Throughput | Tag |
|---|---|---|---|
| Selection and English, Saigon | about 24–30 weeks | about 200–250 candidates a cohort, three cohorts a year | [E: the length of an intensive military English course for candidates with some English] |
| Operator course on the 21-week 15W model, then Gray Eagle qualification | 21 weeks [S13] plus about 8–10 | about 40–60 a cohort at Nha Trang; the first cohort of about 40 at Fort Huachuca | [S13] [E: staff estimate] |
| Repairer course | about 15–20 weeks | about 30–40 a cohort | [E: the Army's unmanned aircraft repairer course] |
| Mission commander and analyst courses | about 12–16 weeks [E: Army course lengths of the type] | about 15–20 a cohort [E: five companies' needs] | [E: staff estimate] |
| Partnered platoon in an American company | about 6–12 months [E: a wet and a dry season] | one Vietnamese platoon of about 30 a company [E: the added platoon of S2] | [E: staff estimate] |

The rate limit is English and the first instructors. The courses are taught in English because the ground stations, technical orders and checklists are in English, and every candidate must reach a working level before the technical course begins [E: staff estimate]. The Vietnamese instructors who would let the school teach in Vietnamese exist only from about the third cohort [E: staff estimate].

**The schedule I am ordering.**

| Date | Step | Tag |
|---|---|---|
| January–February 1964 | Programme office; selection of the first 250 candidates; English begins | [E: staff estimate] |
| Autumn 1964 | First cohort of about 40 operators to Fort Huachuca; Nha Trang school opens with E Company | [E: staff estimate] |
| Mid-1965 | First Vietnamese operators qualified | [E: staff estimate] |
| Early 1966 | Partnered Vietnamese platoons in all five companies | [E: staff estimate] |
| Mid-1967 | First Vietnamese company, IV Corps, D Company's aircraft, under the corps commander with a US advisory detachment | [E: staff estimate] |
| 1968–1969 | Second and third companies, III and II Corps | [E: staff estimate] |
| 1970–1971 | Fourth and fifth companies, I Corps and the general-support company; the depot transferred; American companies withdrawn | [E: staff estimate] |

IV Corps goes first because its air threat is the lowest, its terrain the most open, its distances short and its corps commander's adviser network strong [E: staff estimate]. I Corps goes last because it faces the PAVN divisions and the heaviest guns. The order is mine, and Part 3 must test it against the war.

### D6 · Communications, datalink, and talking to ARVN

*Read as the reporting chain and interface with the GVN and RVNAF.*

The programme reports to COMUSMACV through J-3 and to the Chief of the Joint General Staff through his deputy for operations, on a single combined schedule [E: staff estimate]. Each Vietnamese company reports to its corps commander. The interface that matters is the one that does not exist yet: the Vietnamese company's video and target data must reach the ARVN division and regiment, and the American adviser must still see them, without either becoming a channel to the enemy. I plan the corps cell as combined from the start, Vietnamese and American at the same screen, so that the transfer moves the hands on the controls and not the picture [E: staff estimate].

### D7 · Domain conditions

*Read as reach and the security it needs.*

The programme operates at five airfields and one school, all on bases the government holds by day and night [H]. It reaches the provinces only through the companies' aircraft, which need no ground access. Its security preconditions are three. The bases must be held against sappers and mortars, which in IV Corps by 1967 they mostly are in this record [X-009]. The companies' men must be vetted against the Front's agents; a Vietnamese operator who passes his video or his orbit schedule to the district committee does more damage than a lost aircraft. And the cryptographic keys must be held by an American custodian in each company until the release decision says otherwise [E: staff estimate].

### D8 · Logistics footprint

Two dependencies grow as the programme succeeds. **The depot**: a Vietnamese depot at Bien Hoa beside the electronics plants can take over cables, connectors, power supplies, airframe repair and ground equipment by about 1969, and can never make or repair at component level the engine, the turret, the radar or the data link [M008] [E: staff estimate]. Those stay American, through contractors, for the life of the fleet. **The money**: spares, contractor engineers, satellite service and Hellfires cost about US$15–25 million a year for five companies in 1960s dollars [E: a rough scaling of 2020s support costs for a fleet of this size; no source consulted gives it]. That is small against the RVNAF's aid, and it is the first line a Congress cutting aid in 1974 will cut, because it cannot be seen [E: staff estimate].

### D9 · Transferability to ARVN

The programme is transferability. The question here is what remains American when it is done, and the answer is the list in D8: the engine, the sensors, the satellite, the keys, the missiles and the money. The ARVN will fly the aircraft, maintain them at line level, task them, and fire their weapons. It will not sustain them. That is the same honest limit that bounded the VNAF's gunships in this record (POS015-4) [M015], and it is the limit that the Republic's history keeps reaching.

### D10 · Employment envelope

The programme works where the corps commander wants it to work, where the companies' men are vetted, where the American advisers keep watching after the aircraft change hands, and where the aid vote keeps the spares coming. It fails where the corps commander uses the aircraft for his own politics, where the companies are penetrated, where the training is hurried to meet a withdrawal schedule, and after any aid cut.

### D11 · Failure modes

**The first failure is quiet.** A Vietnamese company's availability falls from 75% to 50% over a year [E: staff estimate], because the line maintenance is done to the letter but not the spirit and the American contractors have fewer each quarter [E: staff estimate]. Nobody reports it, because the company's report is its commander's.

**The second is political.** A corps commander tasks his aircraft to watch his rivals' units in the coup season. The record's Republic is more stable than history's (EVR05-1), but it still had a coup in 1964 (EV000-1) [M001].

**The third is a compromise**: an operator who works for the Front, or a ground station's keys copied. The consequence is grounding until new keys arrive and every orbit schedule assumed known [E: staff estimate].

**The fourth is the aid vote.** If 1974's cut reaches the programme, the companies fly from their spares for perhaps four to eight months and then stop [E: depletion of a float and cannibalisation in a small fleet].

### D12 · Degradation curve

The programme's curve rises, not falls, for its first five years: each cohort is better than the last because its instructors are its own seniors [E: staff estimate]. It falls in the year of each transfer, when the American partners leave and the Vietnamese company meets its first wet season alone. It falls for good when the money stops.

### D13 · Comparative benchmark

**Against history's Vietnamization of technical systems.** History handed the VNAF the A-37, the F-5, the UH-1 and the C-130A, and the RVNAF its artillery and armour, at the pace of the American withdrawal from 1969, with training pipelines of one to two years and contractor support that ran out with the money [H]. Most of it was started in 1969–70 and was not mature in 1972 [H]. This programme begins in 1964, five years earlier, on an aircraft that is easier to fly than any jet, with a transfer schedule that finishes as the American companies leave rather than starting then. That is a margin of about five years of institutional time over history's practice [E: staff estimate].

**Against this war's own handover.** The AC-130U was handed to a VNAF that had no one to fly it on 1 January 1967 and took most of that year to fly its first missions (studies/air-war) [X-015]. This programme puts Vietnamese crews in the American companies two years before any company changes hands.

### D14 · Negative specification
<!-- card:negative P018c -->
The programme does not make the Gray Eagle a Vietnamese capability in the sense that matters in 1975. The ARVN flies, line-maintains, tasks and fires them; the United States keeps the engines, turrets, radars, data links, satellite service, cryptographic keys, Hellfires and contractor engineers, and the money for them must be voted every year. It cannot replace lost aircraft: the fleet transferred is what is left of 64. It cannot stop a corps commander using his aircraft for politics, or keep the Front's agents out of the companies by itself. It does not touch the Reapers. Its schedule (first Vietnamese company mid-1967, last 1971) is a plan, not a result, and it cannot run faster than English and the first instructors allow.
<!-- /card -->

### D15 · What it denies the enemy
<!-- card:denies P018c -->
The certainty that when the Americans leave, the night and the open ground return to him. A Vietnamese corps with its own aircraft still watches the road behind a withdrawing column and the paddy around an attacked post, for as long as the spares come.
<!-- /card -->

### D16 · Honest verdict
<!-- card:verdict P018c -->
Begun in 1964, this is the best-placed transfer of a technical capability in the record. The aircraft is suited to it, the ARVN of this record has the trained NCOs and technicians to absorb it, and starting five years before history's Vietnamization gives it time to become routine rather than a crash course. It can give each ARVN corps its own night watch by 1971. It cannot give the Republic the means to sustain that watch alone; the aircraft fly on American spares, satellites, keys, missiles and money. It turns a capability that would have left with the Americans into one that leaves with the aid appropriation, which is a real gain and a precise statement of the risk.
<!-- /card -->

<!-- card:figures P018c -->
- One programme from January 1964 [U]; ARVN, not VNAF [E: staff estimate]
- Trained: about 800–900 Vietnamese by 1971; about 140 a company at Vietnamese manning [E: staff estimate]
- Pipeline: English about 24–30 weeks; operator course 21 weeks [S13] plus 8–10 weeks qualification; repairer about 15–20 weeks [E: staff estimate]
- Schedule: first operators mid-1965; partnered platoons early 1966; first Vietnamese company (IV Corps) mid-1967; all five by the end of 1971 [E: staff estimate]
- US spaces: about 180–240 [E: staff estimate]
- Sustainment kept American: engine, turret, radar, data link, satellite, keys, Hellfire, contractor engineers [E: staff estimate]
- Support cost about US$15–25 million a year for five companies, 1960s dollars [E: staff estimate]
- Without spares after an aid cut: companies fly 4–8 months and stop [E: depletion of float and cannibalisation]
<!-- /card -->
