# Memorandum 020 — Part 1 of 3 · §1 Provision dossier
<!-- audit -->
*Audit — Memo 020, Part 1/3 · v1.0.9 · provisions: 1 (P020a) · dossier fields: 16/16 (floor 16) · tagged figures: 345 · untagged warnings: 0 · sources: 10 · designations: ~62 (floor 20) · variables pushed: 7 · structural deviation: One provision (P020a), as the user directed, for a unit that brings four aircraft types: each of the sixteen fields treats the regiment and then each type in turn (MH-47G, MH-60M and its DAP variant, MH-6M, AH-6M) under its own sub-heading, so that every helicopter has a full dossier inside the one provision*

The provision gives me the 160th Special Operations Aviation Regiment (Airborne), the Army's Night Stalkers, in its 2026 configuration [U]. It comes with 192 helicopters of four types [U]:
- **72 MH-47G Chinooks**, the long-range heavy assault helicopter [U];
- **72 MH-60M Black Hawks**, of which 16 are fitted as the MH-60M Direct Action Penetrator (DAP) gunship [U];
- **24 MH-6M Little Birds**, the light assault helicopter that carries men on benches outside the fuselage [U];
- **24 AH-6M Little Birds**, the light attack helicopter [U].

That is almost exactly the real regiment's fleet: Wikipedia's count of the 2026 unit is 71 MH-47G, 72 MH-60L/M and 47 AH/MH-6 for a strength of 2,700 [S1]. I have the whole of the Army's special operations aviation, less its Gray Eagle company, in my theater.

The user asks for one provision, with each helicopter given its due as well as the unit [U]. The dossier is therefore a single provision, P020a, and each of its sixteen fields treats the regiment first and then each type in turn under its own heading. I have declared that structure in the manifest. It is a deviation in form only: every type gets the fields any other aircraft in this record has had.

Four readings settle the dossier, and Part 2 will hold to them.
- **Arrival.** The message gives no date, so the regiment arrives on CONFIG's default, 1 January 1964 [U: CONFIG default_arrival]. For its first seven months it works directly for MACV, and its first customer is MACV-SOG, formed on 24 January 1964 [M014]. From 15 August 1964 it comes under MACV-JSOC, the joint headquarters of memorandum 014, which was built for exactly this: "the special operations units the user will assign to it later" [M014]. Delta arrives on 1 September 1964 and finds its aviation already in the country [M014].
- **Borders.** The borders bind as they did in history, because CONFIG holds `laos_ground`, `cambodia_ground` and `north_ground` MODELLED [U: CONFIG]. American teams may not enter Laos on the ground before 18 October 1965, nor Cambodia before September 1967, and then only on SOG's and the ambassador's terms [M014]. No ground raid into the North is authorised; history's one, at Son Tay, is in this record reconnoitred and never flown (F014-15). A helicopter that lands a team commits the team; the helicopter's own flights follow the team's authority. Rescue of downed aircrew is the exception history itself made: Air Force helicopters flew into Laos and the North to recover airmen throughout the war [H], and I read the regiment's rescue flights the same way.
- **Losses.** Rule A2 gives the regiment modern maintenance and its munitions at its bases, limited by realistic production. I read it to replace lost airframes from the real 2026 production and conversion lines, which are slow: about 6–10 airframes a year across the four types [E: the MH-47G Block II line's orders of five or six a year (S3) and the conversion pace of the MH-60M programme (S7)]. Aircrew are replaced from the regiment's own schoolhouse at Fort Campbell [S1]. If the user means losses to be made good at once, or not at all, the later parts should be told.
- **Missions.** The message names none. I assign the regiment to what it exists for: night insertion, extraction, assault and fire support for MACV-JSOC's Delta and Activity elements, for MACV-SOG's reconnaissance teams, and for the combined task force against the infrastructure [M012] [M014] [M017]; with combat search and rescue of downed aircrew as a standing secondary mission. It is not theater lift and it is not an air cavalry brigade. Part 2 will test whether that assignment is the best use of it.

## §1.1 160th Special Operations Aviation Regiment (Airborne), 2026 configuration: 72 MH-47G, 72 MH-60M (16 DAP), 24 MH-6M, 24 AH-6M — P020a

### D1 · Designation, manufacturer, in-service date, quantity, unit organisation

#### The regiment

The unit is the 160th Special Operations Aviation Regiment (Airborne), United States Army, called the Night Stalkers [S1]. It began as Task Force 160, formed inside the 101st Airborne Division in 1980 after the failure at Desert One, and was established on 16 October 1981 as the 160th Aviation Battalion [S1]. It became a group in 1986 and a regiment in May 1990 [S1]. Its first combat was Grenada in 1983 [S1]. In 2026 it serves under the Army Special Operations Aviation Command and works for the Joint Special Operations Command and the Army's special operations forces [S1].

At home the regiment has a headquarters at Fort Campbell, four battalions and a training battalion [S1]:
- **1st Battalion**, Fort Campbell: the MH-6M and AH-6M Little Birds, the MH-60M DAP and MH-60M assault aircraft;
- **2nd Battalion**, Fort Campbell: MH-47G, MH-60M and the MQ-1C company;
- **3rd Battalion**, Hunter Army Airfield, Georgia: MH-60M and MH-47G;
- **4th Battalion**, Joint Base Lewis-McChord, Washington: MH-60M and MH-47G;
- **Special Operations Aviation Training Battalion**, Fort Campbell, which runs Green Platoon and the aircraft qualification courses.

In Vietnam I organise the four battalions around the four corps and the borders, not around their home stations [E: the forward-base pattern of SOG and Delta in M014]:
- **Regimental headquarters, Tan Son Nhut**, beside MACV-JSOC's operations centre from August 1964, with the regiment's intelligence, mission-planning and maintenance-control cells.
- **1st Battalion, Bien Hoa**, for III and IV Corps and Cambodia: 24 MH-6M, 24 AH-6M, 16 DAP and 16 MH-60M assault aircraft, with a forward company at Can Tho from mid-1964 [E: the Delta and Saigon-belt target density of F014-5].
- **2nd Battalion, Nha Trang**, beside SOG's air operations and the Air Commando Wing: 24 MH-47G and 8 MH-60M, the long-range and rescue battalion, with a detachment at Nakhon Phanom once Thai basing is agreed [E: the 17th Air Commando Squadron's move to Ubon in December 1965 in studies/air-war].
- **3rd Battalion, Da Nang**, for I Corps, the DMZ and the Laotian panhandle: 24 MH-47G and 16 MH-60M, launching through Khe Sanh and Phu Bai [E: SOG's northern launch sites in history (S10)].
- **4th Battalion, Pleiku**, for II Corps and the tri-border: 24 MH-47G and 16 MH-60M, launching through Kontum, Dak To and Ban Me Thuot [E: SOG's Kontum and Ban Me Thuot launch sites (S10)].
- **The training battalion stays at Fort Campbell.** It feeds the regiment, and a schoolhouse in a combat zone trains nobody.

Counted by type, that is 72 MH-47G (three battalions of 24), 56 MH-60M assault aircraft (16 + 8 + 16 + 16), 16 DAP, 24 MH-6M and 24 AH-6M: 192 [D].

#### MH-47G Chinook

The Boeing MH-47G is the special operations Chinook, a tandem-rotor heavy helicopter rebuilt from or built new on the CH-47F airframe with refuelling probe, enlarged fuel sponsons, terrain-following radar and the Common Avionics Architecture System cockpit [S2] [S3]. The first new-build MH-47G was delivered in September 2014, and the first Block II, with redesigned fuel tanks, a reinforced fuselage and an upgraded drivetrain, in September 2020 [S3]. The regiment's own requirement is 61; the user gives me 72 [S3] [U]. I take the 2026 fleet as a mix of Block I and Block II aircraft and do not distinguish them below except where the Block II's lift matters [E: the remanufacture contracts of 2023 and 2025 (S3)]. Three battalions hold 24 each, in companies of 8 [E: the regiment's company structure].

#### MH-60M Black Hawk and the Direct Action Penetrator

The Sikorsky MH-60M is the special operations Black Hawk, converted from the regiment's MH-60K and MH-60L with a new-build cabin, improved rotor blades, more powerful engines, a composite tail and a multimode radar; the first two were released to the regiment in early 2011 [S7]. The assault aircraft carries a team inside; the DAP is the same airframe with stub wings and forward-firing guns, rockets and missiles, and can be turned back into a transport "in a couple of hours or less" [S5]. The regiment has flown armed Black Hawks "since at least 1990" [S5]. Of the 72, 16 are DAPs and 56 are assault aircraft [U] [D]. The DAPs are in the 1st Battalion at Bien Hoa, two companies of 8, and fly forward to whatever battalion has a raid that needs them [E: their home-station assignment in S1].

#### MH-6M Little Bird

The MH-6M is the light assault Little Bird: a small single-turbine helicopter, built by MD Helicopters and later Boeing on the Hughes 369 airframe, with fold-down planks on each side on which two or three men sit with their legs outside [S6] [S8]. The family descends from the Hughes OH-6A Cayuse, which first flew on 27 February 1963 and was ordered by the Army in May 1965, 714 at first and then 1,300 [S8]. That matters here: history's OH-6A was in Vietnam as the Army's scout helicopter, and 842 were lost there across the US services [H] (studies/air-war). The MH-6M is that aircraft's grandson with twice its engine. The 24 are a company of the 1st Battalion at Bien Hoa, with a platoon forward at Can Tho [E: the Delta's target density].

#### AH-6M Little Bird

The AH-6M is the attack Little Bird: the same airframe with two miniguns and rocket pods or missiles on short pylons, flown by two pilots, without the benches [S6]. It was the regiment's gun in Panama in 1989 and over the Mogadishu crash site in 1993 [S8]. The 24 are a company of the 1st Battalion at Bien Hoa, flying with the MH-6Ms as a pair or a flight [E: the regiment's pairing of assault and attack Little Birds].

### D2 · Crew and complement; personnel spaces against the ceiling

#### The regiment

The regiment numbers about 2,700 [S1]. That figure includes the Gray Eagle company the user has not sent and the training battalion I leave at Fort Campbell, and excludes the forward-base, liaison and force-protection increments a dispersed regiment needs in a war [E: S1]. I put the force in Vietnam at about 2,700–3,000 people [E: S1's 2,700, less the training battalion and the MQ-1C company, plus forward-base, liaison and security increments]. CONFIG has no troop ceiling, so they come out of no one else's spaces [U: CONFIG troop_ceiling = NONE].

The figure that matters is the aircrew, and the aircrew are not replaceable at the war's speed. I hold about 1.25 crews per aircraft, enough for a night-only war with crew rest [E: the regiment's night-focused cycle]:
- **MH-47G:** about 90 crews of five, about 450 men [D];
- **MH-60M and DAP:** about 90 crews of four, about 360 men [D];
- **Little Birds:** about 60 crews of two, about 120 men [D].

That is about 930 aircrew, of whom about 360–400 are pilots [D]. The rest, about 1,800–2,000, are maintainers, armament and fuel handlers, mission planners, intelligence analysts, signallers, medics and the headquarters [D].

A Night Stalker pilot is a made thing. Enlisted soldiers spend five weeks in Green Platoon before they join a company; officers spend 20–28 weeks before they fly a mission [S1]. A pilot is an experienced Army aviator before he is selected, and becomes a flight lead only after a further one or two years in the regiment [E: published accounts of the regiment's qualification ladder]. A pilot killed in 1966 is replaced by a pilot who will be fully useful in 1968. I count losses against a stock of about 360–400 pilots refilled at perhaps 60–90 a year from Fort Campbell [E: the training battalion's officer throughput against the regiment's ordinary wastage].

#### MH-47G Chinook

The crew is five: two pilots and three crew chiefs who are also the gunners [S2] [S3]. A mission normally flies at least two aircraft, so a two-ship lift into Laos risks ten crewmen [D].

#### MH-60M Black Hawk and the DAP

The assault aircraft's crew is four: two pilots and two crew chiefs who man the door guns [S4]. The DAP flies with the same four; its pilots fire the fixed weapons and the crew chiefs work the doors [E: S4 and S5].

#### MH-6M Little Bird

The crew is two pilots, although one can fly it [S6]. There is no crew chief: the men on the benches are the load.

#### AH-6M Little Bird

The crew is two pilots, one flying and one working the sensor and the weapons [S6] [E: the V2 attack pod's laser designator].

### D3 · Weapons and payload

#### The regiment

The regiment's weapons exist to keep its own aircraft alive at the landing zone and to give the men it carries the first minutes of fire after they land. The guns are 7.62mm and 30mm, the rockets 70mm, the missiles Hellfire, and nothing in the regiment drops a bomb [S2] [S4] [S6]. Every munition named here is a 2026 munition, issued under A2 at realistic production rates; the Hellfire and the laser-guided 70mm rocket are the ones whose rates bind [E: A2 and the Hellfire and APKWS production of the 2020s].

#### MH-47G Chinook

The Chinook carries two M134 7.62mm miniguns forward and two M240D 7.62mm machine guns aft [S2] [S3]. They suppress a landing zone and nothing more. Its payload is its real weapon: a useful load of 11,340 kg [S3]. In this war that means:
- about 30–33 combat-equipped men, or a Delta troop of 20–24 operators with its kit and a medic [E: the CH-47's troop seating and the regiment's assault loads];
- two MH-6M or AH-6M Little Birds inside the cabin, which the regiment moves by Chinook when it must [E: the Little Bird's dimensions (S8) against the Chinook's cabin];
- a forward arming and refuelling point (fuel bladders, a pump and Hellfire and rockets for a flight of gunships), set down in a clearing for a night [E: the regiment's practice];
- a sling load of up to about 10 tonnes, an artillery piece, a vehicle or a damaged helicopter [E: S3's useful load less crew and fuel].

#### MH-60M Black Hawk and the DAP

The assault aircraft carries two door guns, M134 miniguns or M240s [S4] [S5]. It lifts up to nine combat-equipped troops [S4], fast-ropes them onto a roof or into a clearing, and recovers up to eight men at once on SPIES, the rope that lifts a team out of trees on harnesses [S4]. It has a rescue hoist over the right door [S4]. Its external hook takes up to 9,000 lb [S4].

The DAP is the regiment's gunship. It can carry [S4] [S5]:
- two fixed forward-firing M134 7.62mm miniguns [S4];
- up to two M230 30mm chain guns, with 1,100 rounds, firing 625 rounds a minute [S4];
- up to four M261 19-round pods of 70mm rockets, including the laser-guided APKWS II [S4] [S5];
- up to sixteen AGM-114 Hellfire missiles on M299 launchers [S4];
- AIM-92 Stinger for air-to-air defence, which in this war has no target worth the weight [S4].

It cannot carry them all at once. A realistic night load for a raid in the South is the two miniguns, one 30mm gun with about 550 rounds, one 19-round pod with a mix of APKWS and high explosive, and four Hellfires [E: the weight and the stub wings' four stations against the radius in D5]. A Hellfire is for a vehicle, a boat or a bunker's embrasure; the 30mm and the APKWS are for men in the open and in light buildings; the miniguns are for the last hundred metres [E: the weapons' effects].

#### MH-6M Little Bird

The MH-6M is unarmed [S6]. It carries up to six men on its two benches, two or three a side, and sets them down on a rooftop, a road or a paddy dike in seconds [S6] [S8]. Its payload is 684 kg at most, and in the heat of the Delta in the dry season less [S8] [E: hot-day performance]. Its passengers are its weapon.

#### AH-6M Little Bird

The AH-6M carries two M134 miniguns or two GAU-19 .50 calibre guns, two seven-round pods of 70mm rockets, and up to four Hellfires or Stingers [S6] [S8]. The usual night load is two miniguns and two seven-round pods, one of them laser-guided [E: the regiment's practice in S8's Mogadishu and Panama accounts]. It is the most precise gun in the theater at close range: it fires from 300–800 metres at a target the pilot can see on the sensor and through his goggles at the same time [E: the AH-6's engagement ranges in published accounts].

### D4 · Sensors: triple canopy, night, monsoon

#### The regiment

The regiment owns the night and does not own the forest. Its sensors let it fly at a few hundred feet in the dark and in cloud, land at a place it has never seen, and see a man in the open at a range where he cannot see it. They do not let it see under the canopy, and nothing it carries finds an enemy unit. On A6's two halves of the find-and-fix problem, the regiment touches neither directly. It finishes what others find: it puts a team on the target identified by the combined task force or the Activity, or over the column a Gray Eagle is holding, before the target moves [M012] [M017] [M018].

Every pilot flies on night-vision goggles of the ANVIS family, and every aircraft has an infrared sensor turret [E: the regiment's standard fit] [S2] [S6]. In 1964 the enemy has no night-vision device of any kind [H]. That single fact is half of what the regiment brings.

#### MH-47G Chinook

The Chinook carries the AN/APQ-187 Silent Knight multimode radar (earlier the AN/APQ-174B), with terrain-following and terrain-avoidance modes, and the AN/ZSQ-2 electro-optical and infrared turret under its chin [S2] [S4]. The radar lets it fly the Annamite valleys in cloud at night at a few hundred feet, which no helicopter in history's war could do [E: the radar's terrain-following mode against history's visual low-level flying]. The turret sees a man in the open at night at about 3–5 km and a vehicle at about 6–10 km in clear air [E: a current mid-wave infrared turret's detection ranges]. It does not see under triple canopy; it sees the gaps in it, the clearings, the rivers and the Trail where the trees do not meet.

#### MH-60M Black Hawk and the DAP

The MH-60M carries the same AN/APQ-187 and AN/ZSQ-2 [S4] [S5]. The DAP's turret adds a laser designator for its own and others' guided weapons [S5]. The Degraded Visual Environment Pilotage System fuses cameras and lidar with a terrain database to let the pilots land in dust, rain or fog [S5]. Against triple canopy it is no better than the Chinook; against a landing zone in a monsoon squall it is the best-equipped helicopter in the theater.

#### MH-6M Little Bird

The MH-6M carries the AN/ZSQ-3 turret in its V1 assault configuration [S6]. It has no radar. It flies by goggles and the turret, low and close, and is the most weather-limited aircraft in the regiment [E: no radar and a small airframe].

#### AH-6M Little Bird

The AH-6M carries the AN/ZSQ-3 in its V2 attack configuration, with a laser rangefinder and designator [S6]. It sees a man in the open at about 2–4 km at night [E: the smaller turret's detection ranges]. Like the MH-6M it has no radar and no way through cloud.

#### Night, canopy and monsoon, for the whole regiment

- **Night:** the regiment's whole design. On a clear night with some moon it does everything in this dossier; on a moonless night the goggles lose range and the infrared sensors do not, and the regiment flies [E: the goggles' need for ambient light].
- **Triple canopy:** it lands only where the canopy opens. In the Central Highlands' forest and the Laotian panhandle the landing zones are few and the enemy knows them; SOG's teams in history were often met at the clearing [H] (S10). The regiment's answer is the hoist, the fast rope and the SPIES rope, which put men through a gap in the trees and take them out the same way [S4].
- **Monsoon:** the radar gets the Chinooks and Black Hawks to the area through cloud; the infrared turret loses half or more of its range in heavy rain; and landing still needs a gap between cloud and ground [E: infrared attenuation in rain]. The Little Birds do not fly in the crachin or the heavy rains at all. On the coast of I and II Corps from October to January and in the Delta from May to October, I expect the Little Birds to lose about a third of their nights and the Black Hawks and Chinooks about a sixth [E: the seasonal weather of the regions against each type's equipment].

### D5 · Performance

#### The regiment

The regiment's numbers are radius, speed and the hour of the night. From the four bases in D1 its Chinooks and Black Hawks reach every place in the South, the Laotian panhandle, the Cambodian base areas and, with a tanker, Hanoi; its Little Birds reach about 120–180 km [E: the radii below against the bases]. What limits it is not the aircraft. It is the borders, the guns on the Trail, and the darkness, which lasts about 11–13 hours a night in these latitudes [E: the length of night at 10–17° north].

#### MH-47G Chinook

| Figure | Value | Tag |
|---|---|---|
| Engines | Two Honeywell T55-GA-714A, 3,529 kW (about 4,730 shp) each | [S3] [D] |
| Maximum gross weight | 24,494 kg | [S2] [S3] |
| Empty weight | 12,210 kg | [S2] |
| Useful load | 11,340 kg | [S3] |
| Maximum speed | 259–315 km/h (the sources differ) | [S2] [S3] |
| Cruise | about 250–270 km/h | [E: CH-47F cruise] |
| Internal fuel | 7,828 litres | [S3] |
| Mission radius, unrefuelled | 630 km | [S3] |
| Range | 1,382 km | [S2] |
| Air refuelling | Extendable probe, from drogue-equipped tankers | [S2] |
| Rotor diameter | 18.82 m | [S2] |

A radius of 630 km from Da Nang reaches Son Tay, about 630 km away, with nothing to spare; with a tanker it reaches anywhere in the North [S3] [E: the distance by map]. From Nakhon Phanom it reaches every point of the panhandle and back without refuelling [E: the distance by map].

The Chinook has crew armour, crashworthy seats and self-sealing fuel cells [E: the CH-47F and MH-47G's protection], and its tandem rotors give it no tail rotor to lose. It is a large target. At a hover over a clearing it is the biggest thing in the forest.

#### MH-60M Black Hawk and the DAP

| Figure | Value | Tag |
|---|---|---|
| Engines | Two General Electric YT706-GE-700, about 2,000 shp each | [S4] [E: the YT706's published rating] |
| Maximum gross weight | 24,500 lb (11,113 kg) | [S4] [D] |
| External load | 9,000 lb | [S4] |
| Maximum speed | 150 kt and more | [S4] |
| Cruise | 140 kt (about 260 km/h) | [S4] [D] |
| Fuel | Internal tanks plus 185–200 gallon internal auxiliary tanks and two 230 gallon external tanks | [S4] |
| Radius, assault aircraft with internal auxiliary fuel | about 330–370 km | [E: about 560 gallons at about 160–170 gallons an hour with a 30-minute reserve] |
| Radius, DAP with a raid load | about 260–290 km | [E: the weapons' weight against fuel] |
| Air refuelling | Extendable probe | [S4] |

The Black Hawk was designed to survive what killed Hueys: its rotor blades and drive tolerate hits from heavy machine guns, its fuel cells self-seal and its crew sits on armoured, crashworthy seats [E: the UH-60 family's design requirement]. It is still a helicopter at a hover, and in 1993 two were shot down over one afternoon by rocket-propelled grenades [S1].

#### MH-6M Little Bird

| Figure | Value | Tag |
|---|---|---|
| Engine | Rolls-Royce 250-C30R/3M, 650 shp, with FADEC | [S6] |
| Maximum gross weight | 4,700 lb (2,132 kg) | [S6] [D] |
| Cruise | about 90–135 kt (the sources differ by configuration) | [S6] [S8] |
| Maximum speed | about 152 kt | [S8] |
| Range | about 430 km | [S6] [S8] |
| Radius with six men on the benches | about 120–150 km | [E: the range less the hover and reserve] |
| Ceiling | about 18,700 ft | [S8] |
| Rotor diameter | about 8.35 m | [S8] |

#### AH-6M Little Bird

The AH-6M is the same airframe with the same engine, weight and speed [S6]. Its radius with two miniguns and two rocket pods is about 140–180 km, longer than the MH-6M's because it carries no passengers [E: weight]. It can loiter over a target for about 60–90 minutes at a radius of 50 km [E: the range against its fuel at loiter power]. It is fast, small, quick to turn and almost impossible to hear until it is close, and it has no armour worth the name beyond the pilots' seats [E: the airframe].

### D6 · Communications, datalink, and talking to ARVN

#### The regiment

The regiment talks to itself and to American special operations perfectly, and to the Vietnamese hardly at all. Its Chinooks and Black Hawks carry the Common Avionics Architecture System, with HF, UHF and VHF radios, satellite communications, GPS, an inertial and Doppler navigator, an identification transponder and blue-force tracking [S2] [S3]. CONFIG makes the satellites real: GPS and military SATCOM serve every provision built to use them [U: CONFIG space_constellations]. A Chinook over Laos can therefore talk to Tan Son Nhut on a satellite channel, which no aircraft in history's war could do [E: history's relay aircraft against SATCOM].

The datalinks matter more than the voice. The regiment's aircraft receive full-motion video from the Gray Eagles and Reapers of memorandum 018 and from the AC-130J Ghostriders of memorandum 015, so a Black Hawk flight approaching a target sees what an orbit has watched for the last hour [M015] [M018] [E: the 2026 aircraft's video receivers]. The DAP's and AH-6M's laser designators work with the Ghostriders' and A-29Cs' guided weapons [M015] [M019].

Its VHF-FM radios speak plain voice, single channel, to an American adviser's AN/PRC-25 and to the Vietnamese radios the domestic plant builds on that pattern [M008] [E: SINCGARS single-channel compatibility with PRC-25-class sets]. The encryption does not. A Night Stalker crew can hear an ARVN company on its net and talk to it, in English, in clear.

#### Talking to ARVN, type by type

- **MH-47G and MH-60M:** they can work with an ARVN force through an American adviser or a Vietnamese liaison officer aboard, on the plain-voice channel [E: D6 above]. Nobody in the crews speaks Vietnamese, and no crew will be told an ARVN unit's position by an ARVN radio operator it cannot understand.
- **DAP and AH-6M:** fire support for an ARVN unit in contact needs an American or a trained Vietnamese controller on the ground. Without one, they will not fire near friendly troops whose positions they cannot confirm [E: the regiment's rules of fire].
- **MH-6M:** nothing to say to anyone. It carries Americans.

The one Vietnamese unit with a real claim on the regiment is the VNAF's 219th Squadron, the King Bees, whose H-34 pilots flew SOG's teams across the borders in history [S10]. A Vietnamese officer from the 219th in each battalion's operations cell is the only bridge I can build cheaply [E: judgment].

### D7 · Domain conditions

#### The regiment

The regiment needs four things on the ground: a protected flight line, fuel, a launch site near the border, and a dark landing zone at the other end. The first three are mine to provide. The fourth belongs to the enemy.

**Basing.** Helicopters need no runway; they need pads, revetments and a perimeter. Bien Hoa, Da Nang, Nha Trang and Pleiku all have them in 1964 or are given them that year [E: the bases' state in history]. Each was attacked by mortars, rockets or sappers during the war [H], and a revetted helicopter is still a large, soft, valuable target: one 82mm round through a Chinook's rotor head costs an aircraft I cannot replace for months [E: D11]. Each battalion base needs revetments for 30–40 aircraft and a security force, which I take from the base defence of the station it shares [E: D1's allocation].

**Launch sites.** For the borders the regiment launches from history's SOG sites: Khe Sanh and Phu Bai for the panhandle; Kontum and Dak To for the tri-border; Ban Me Thuot and later Quan Loi for Cambodia [S10]. Each needs a fuel point, an ammunition point and a pad for 6–10 aircraft, held by a company of infantry [E: SOG's launch-site practice].

#### Survivability against the specific threats

- **Small arms and 12.7mm over the South.** This is the threat that killed most of history's helicopters, at the landing zone and at a hover [H] (studies/air-war). At night, at speed and low, a DShK gunner who cannot see the aircraft cannot lead it; the regiment's tactic is to give him nothing until the aircraft is landing, and then to give him a gunship [E: the regiment's night tactics]. At the landing zone itself the risk is the same as any helicopter's.
- **The B40 and B41 rocket at the landing zone.** A rocket-propelled grenade fired at a hovering helicopter from 100–200 metres needs no sight but the noise; it brought down two Black Hawks in Mogadishu [S1]. A watched landing zone in the panhandle is a place the regiment will lose aircraft.
- **14.5mm, 37mm and 57mm over the Trail.** Group 559 put 37mm batteries at the open fords from 1966 in this war [M018] (studies/air-war). A helicopter at 200 feet passes under the 37mm's effective arc only if it is not detected first; once it is seen, it is inside the 14.5mm's best range [E: the guns' engagement envelopes]. The regiment does not fly over the Trail's gun belts; it flies around them, by the radar and the intelligence picture, and lands where the guns are not [E: judgment].
- **SA-2 and MiG-21 over the North.** Irrelevant to a helicopter at night in the valleys [E: the systems' envelopes]. The SA-2 cannot engage a helicopter in the valleys, and a MiG-21 under ground control has no look-down radar that finds one [E: the systems' envelopes]. The danger in the North is the 37mm and 57mm gun belt round every town and bridge, the militia's rifles, and the time a helicopter spends on the ground [H] (studies/air-war).
- **The SA-7 from 1972.** The Chinooks and Black Hawks carry the Common Missile Warning System, flares and, on the DAP, the CIRCM laser jammer [S2] [S5]. Against a first-generation infrared missile they are close to immune; the Little Birds, without a missile warner, are not [E: the SA-7's seeker against 2026 countermeasures].

#### Terrain and weather

- **Highlands and panhandle:** the Chinook's power lets it land a full troop at the 1,000–1,500 metres of the plateau's ridgelines in the hot season [E: the T55's power at altitude]. The Little Birds lose about a third of their bench load at those heights in the heat [E: hot-and-high performance].
- **The Delta:** flat, open, wet and full of people. Landing is easy everywhere and secret nowhere; a helicopter is heard in every hamlet within 3–5 km [E: rotor noise at night over open country].
- **The monsoons:** as D4. The Chinooks and Black Hawks fly through cloud to the area and land under it; the Little Birds stay home.

### D8 · Logistics footprint

#### The regiment

The regiment is a fuel problem first. At about 30 flying hours a month per aircraft its consumption is about 1.3–1.4 million US gallons of jet fuel a month, about 4,500–4,700 short tons [E: about 450 gallons an hour for the MH-47G, 160–170 for the MH-60M and 30 for the Little Birds, at 30 hours a month each]. Against the theater's fuel that is small. Against a forward base it is not: the 4th Battalion at Pleiku alone burns about 400,000 gallons, about 1,350 short tons a month, or 45 tons a day, which must come up Route 19 from Qui Nhon through the An Khe pass or by C-130 [D] [E: D1's allocation]. That is a convoy of 8–10 tankers a day on one of the most ambushed roads in the country, or 2–3 C-130 bladder sorties a day [E: a 5,000-gallon tanker and a C-130's bladder load]. The engines burn JP-4, the period's fuel, at some cost in power and range; the 2026 aircraft are cleared for it as an alternate [E: the T55 and T706's fuel specifications].

**Air refuelling** needs a drogue tanker. In 1964 the only candidates are the Marine Corps' KC-130F of VMGR-152 on Okinawa and the Air Force's rescue tankers as they arrive [H] (studies/air-war) [E: the KC-130F's probe-and-drogue pods]. Until a tanker detachment is in Thailand, deep missions rely on fuel caches and forward arming and refuelling points set down by Chinook [E: judgment].

**Spares and maintenance** are given by A2: modern maintenance at the bases. That rule does not give me airframes faster than the real production lines could build them, and I hold about 6–10 replacement airframes a year (see the opening reading) [E: S3 and S7]. Maintenance is about 15–25 man-hours for each flying hour on the Chinook, 10–15 on the Black Hawk and 4–6 on the Little Birds [E: published figures for the CH-47F, UH-60M and MD 500 families]. The salt air at Nha Trang and Da Nang, the laterite dust of the Highlands and the Delta's humidity eat engines, blades and electronics faster than Kentucky does [E: the regiment's experience in other theaters].

**Munitions** are a few tons a month: 7.62mm, 30mm, 70mm rockets and Hellfires, flown in [E: the DAP and AH-6M's expenditure at a raid tempo].

**What the RVNAF cannot supply:** everything except security, labour and fuel delivered to the base. No Vietnamese depot can repair a T55-GA-714A, a CAAS cockpit, a Silent Knight radar or a laser designator, and none will before 1975 [E: the RVN's industry, even under the one-generation leap of memorandum 008].

#### By type

- **MH-47G:** the heaviest user: about 70 percent of the regiment's fuel and about half of its maintenance hours [D] [E: D8 above].
- **MH-60M and DAP:** about a quarter of the fuel; the DAP's guns, rockets and missiles are the regiment's main munitions demand [D].
- **MH-6M and AH-6M:** trivial fuel; the aircraft can be broken down and carried in a C-130 or inside a Chinook to a forward site and flown that night [S6] [E: the regiment's practice].

### D9 · Transferability to ARVN

#### The regiment

The regiment cannot be handed over, and no part of it can be handed over on a timeline that matters. A Night Stalker crew is a professional aviator plus two years of specialised training and experience, flying a 2026 aircraft maintained by a 2026 logistics system [S1] [E: D2]. The VNAF of 1964 has about 13 squadrons and its helicopter force is four squadrons of H-34s by the end of 1965 [H] (studies/air-war). It will become a large helicopter force from 1968 with the UH-1H, and its own crews will fly the CH-47A from 1972 [H] (studies/air-war). That is the ceiling of what it can absorb.

#### By type

- **MH-47G:** not transferable. Its maintenance and its terrain-following, air-refuelled night flying are beyond the VNAF in any phase of this war [E: judgment]. If the VNAF is given Chinooks, it is given history's CH-47As.
- **MH-60M:** not as such. A stripped assault Black Hawk without the radar and the probe could be flown by the 219th Squadron's best crews after about two to three years of training from about 1969, but it could not be maintained after the American contractors leave in 1973, and the record's experience with the gunship wing says what happens next: about half the aircraft flying by 1974 on cannibalised parts (G-20) [E: judgment].
- **DAP:** no. Its value is in its designator, its guided weapons and its crews.
- **MH-6M and AH-6M:** the only candidates. They are simple, their engine is a descendant of the T63 the VNAF would maintain on its OH-6s, and a VNAF special operations flight of 8–12 Little Birds, trained from about 1969, could fly from about 1971 [E: judgment]. Their 2026 sensors and missiles would be removed, and what remained would be a fast light gun helicopter with goggles. I do not recommend it before Part 2 has weighed it.

What happens to the regiment under Vietnamization is that it leaves. I assume it withdraws with the other American special operations forces in 1972–73 [E: the record's withdrawal of the Ghostriders and the U-2S, studies/air-war].

### D10 · Employment envelope

#### The regiment

The regiment performs to specification at night, inside about 300 km of a launch site, against a target someone else has found, with a gunship overhead and the landing zone unwatched [E: D5]. It performs well beyond history's helicopters on dark nights, in cloud to the area, and at ranges SOG could not reach. Its performance collapses in five conditions:
- **A watched landing zone.** If the enemy has put men on the clearing, the regiment's night and speed are spent before the wheels touch [E: S10's history of SOG's insertions].
- **A target that has moved.** The regiment arrives 30–90 minutes after a decision in the South and 2–4 hours after one across the border [E: D5 radii against mission planning]. A cadre who sleeps in a different house each night defeats it as he defeated Delta's raids (F014-7).
- **The monsoon at the landing zone.** As D4.
- **Guns it does not know about.** An unplotted 37mm battery killed a Ghostrider at Ban Laboy in this record [M015] (EVR05-5). A helicopter on the same route is easier to kill.
- **Tempo beyond about 30 hours a month.** The regiment can surge to about 50–60 hours an aircraft for a week or two, but its maintenance and its crews cannot hold that for a season [E: D8 maintenance ratios against crew duty limits].

#### By type

- **MH-47G:** to specification for long-range insertion, extraction and rescue, for moving a raid force of 30, and for setting a fuel point. Collapses where it must hover long over a hostile clearing, and in the narrowest valley landing zones its 18.8 m rotors cannot use [S2] [E: judgment].
- **MH-60M:** to specification for the raid on a house or a camp, the team insertion through a gap, and the hoist and SPIES extraction. Collapses beyond about 350 km without a tanker [E: D5].
- **DAP:** to specification as the escort and the gun over a raid. Collapses over a defended position with 12.7mm and 14.5mm in depth, where it must stand off and its 30mm and rockets lose their precision [E: judgment].
- **MH-6M:** to specification for the raid in a town or a hamlet: a roof, a courtyard, a street, a dike. Collapses beyond 150 km, in weather and at altitude [E: D5].
- **AH-6M:** to specification as the close gun over men in contact, at night, where the pilot can see both sides. Collapses in cloud, over guns heavier than 12.7mm and at long range [E: D5].

### D11 · Failure modes

#### The regiment

The regiment fails the way Mogadishu failed: one aircraft goes down at the target, and every other aircraft and every man on the ground turns to recover its crew [S1]. A downed helicopter is a fight the enemy did not have to choose, at a place he now knows, against men who will not leave. In the South that fight is usually won by the reaction force within hours. In Laos it is a battle against Group 559's security battalions with the rescue forces of the whole theater committed, and in the North it is a lost crew [E: judgment].

**What breaks first** is the aircraft at the landing zone: a rotor strike in a tight clearing, a hard landing in brownout or rain, a rocket from the treeline. Then the crews, through fatigue and losses. Then the forward fuel.

**Partial failure** is the normal state of a night: one aircraft of a flight aborts, a landing zone is hot and the team goes to the alternate, the gunship's sensor fogs, a raid finds the house empty. The regiment is built to absorb partial failure by redundancy: two aircraft where one would do, a spare, an alternate landing zone, a gunship [E: the regiment's practice].

**Total failure** is the loss of a battalion's aircraft on the ground to a sapper or rocket attack on its base. Bien Hoa was hit hard by mortars on 1 November 1964 in history [H]; a regiment on that airfield in that week loses aircraft, not men [E: judgment].

**When the regiment is down,** MACV-JSOC falls back on Delta's own light helicopters for short raids, on history's Army companies for SOG, and on the Air Force for rescue [M014] [S9] [S10].

#### Losses I expect

I expect the regiment to lose about 6–9 percent of its aircraft a year to all causes in 1965–68, about 12–17 a year, half to hostile fire and half to accidents [E: the regiment's own peacetime and wartime accident rates and history's helicopter losses (studies/air-war), adjusted for night flying]. Against the replacement rate of 6–10 a year, that is a regiment shrinking by about 4–9 aircraft a year until the tempo falls [D]. Each loss averages about 2–4 crewmen and often the men aboard [E: crew size and the share of fatal losses].

#### By type

- **MH-47G:** fails at the landing zone, through its size and the time it spends at a hover. A Chinook lost in Laos with a crew of five and a troop aboard is the worst single night the regiment can have [E: judgment].
- **MH-60M:** fails in the same place, less often. Its survivability is the best in the theater.
- **DAP:** fails over defended ground, when it has to stay to protect a team that cannot leave.
- **MH-6M:** fails in accidents more than to fire: wires, trees, rooftops, the night [E: the Little Birds' accident history in S8's Panama account].
- **AH-6M:** fails to fire at close range; it is the aircraft that stays over the crash site.

### D12 · Degradation curve

#### The regiment

The regiment is at its best on its first night and gets better for six months, then slowly worse. In month one it has 2026 crews who have never seen Vietnam: the mission-capable rate is about 80–85 percent and crew proficiency in the terrain is low [E: the regiment's readiness in other first deployments]. By month six the crews know the valleys, the landing zones, the weather and the enemy's habits, and the regiment is at its peak. By month twelve the mission-capable rate has fallen to about 70–75 percent under salt, dust and humidity, and the first losses have begun to cost experience faster than Fort Campbell replaces it [E: judgment].

**What declines first is crew experience.** A regiment that loses 10–20 aircrew a year and replaces them with men fresh from the schoolhouse keeps its strength and loses its flight leads [E: D11 and D2]. **Second, the aircraft count**, at 4–9 a year (D11). **Third, the enemy's ignorance**: by the end of 1965 COSVN and Group 559 will know the sound of the regiment's rotors, the hours it flies and the clearings it likes, and they will have put men at those clearings [E: COSVN's three rules in a season against Delta (F014-20)].

#### By type

- **MH-47G:** mission-capable about 75 percent at month one and 65–70 percent at month twelve; the drivetrain and the engines in the dust decline first [E: CH-47 experience in dusty theaters].
- **MH-60M:** about 80–85 percent and 75 percent; the most robust [E: UH-60 experience].
- **DAP:** as the MH-60M, with the weapons and designator adding a few points of downtime [E: judgment].
- **MH-6M and AH-6M:** about 85 percent and 80 percent, simple and quick to repair [E: MD 500 family experience]. Their crews are their scarce part [E: judgment].

### D13 · Comparative benchmark

#### The regiment

The regiment displaces nothing; it supplements history's special operations aviation, which was a patchwork. SOG's teams flew in history with the VNAF's 219th Squadron's H-34 King Bees, the Air Force's 20th Helicopter Squadron with CH-3s from Nakhon Phanom from 1965 and UH-1F and UH-1P Green Hornets later, Army assault helicopter companies lent from the 1st Aviation Brigade, Marine squadrons in I Corps, and MC-130E Combat Talons at Nha Trang for the North [S9] [S10]. None flew with night-vision goggles, none had a terrain-following radar except the Talons, and none had a sensor that saw a man at night [H]. Most insertions were by day or at last light [E: S9 and S10's accounts].

Against that the regiment's margins are:
- **Night:** from a force that inserted mostly by day to one that works only by night: on a fair estimate it turns most of SOG's insertions from daylight to darkness [E: judgment].
- **Radius:** from about 150–200 km for history's H-34s and Hueys to 330–630 km for the MH-60M and MH-47G, unlimited with a tanker [E: the H-34 and UH-1's radii] [S3].
- **Lift per aircraft:** a Chinook lifts a troop of 30, about four Hueys' worth; a Black Hawk lifts nine where a Huey lifted seven or eight [S3] [S4] [E: the UH-1's load].
- **Weather:** from an aviation that flew under the cloud to one that flies through it [S2].

#### By type

- **MH-47G** against history's CH-47A and the Air Force's CH-3 and HH-53: about three times the CH-47A's useful load in the hot season, about 1.5–2 times the HH-53's radius unrefuelled, and the only one of them that can fly to the target at night in cloud [S3] [E: the CH-47A's hot-day load and the HH-53's radius].
- **MH-60M** against the UH-1H slick and the UH-1F Green Hornet: about 30–40 percent faster, more than twice the radius with auxiliary fuel, and far more survivable [S4] [E: the UH-1H's 110–120 kt cruise and its radius].
- **DAP** against the UH-1C gunship and the AH-1G Cobra: the Cobra was the better gunship history had, with rockets and a 40mm grenade launcher, by day [H]. The DAP is better at night by the whole width of its sensors, carries guided weapons the Cobra never had, and hits a point target at 4–8 km where the Cobra fired unguided rockets at 1–2 km [S5] [E: the Hellfire's and the Cobra's ranges].
- **MH-6M** against history's OH-6A: the same family with about twice the engine power, goggles, a sensor and benches for six [S6] [S8]. Against Delta's own E Squadron, the regiment's MH-6Ms reach two to three times as far [M014] [E: D5].
- **AH-6M** against the OH-6A with its minigun in the hunter-killer team: the OH-6A was a scout that could shoot; the AH-6M is a gunship that can see at night and guide a missile [S6] [H].

### D14 · Negative specification
<!-- card:negative P020a -->
The regiment finds nothing. It flies men to targets that the combined task force, the Activity, SOG, the U-2S, the Global Hawks and the Gray Eagles have found [M012] [M017] [M003] [M018]; it does not locate a main-force unit, a VCI cadre or a truck park on its own, and its sensors do not see under triple canopy. It is not theater lift: 192 helicopters against about 4,000 Army aircraft at the 1969 peak, and almost all its hours are spent at night on special operations, not on the divisions' requests [H] (studies/air-war). It is not an air cavalry force and cannot fight a main-force battalion: a DAP pair and an AH-6M flight are the guns of a raid, not of a battle. It cannot cross a border before the ground forces may: no landing in Laos before 18 October 1965, in Cambodia before September 1967, or in the North on any date, except to rescue downed aircrew as history's Air Force helicopters did [M014] [H]. It cannot fly the Little Birds in the monsoon, beyond about 150 km or at altitude in the heat [E: D5]. It cannot land unheard in the Delta or unseen at a clearing the enemy watches. It cannot talk to the ARVN except in English through an adviser [E: D6]. It cannot replace its losses quickly: about 6–10 airframes a year against an expected 12–17 lost, and pilots who take two years to make [E: D11, D2]. It cannot be handed to the VNAF, except perhaps a flight of stripped Little Birds [E: D9]. And it does not change the borders, the Trail, the main force's choice of battle or Hanoi's decision.
<!-- /card -->

### D15 · What it denies the enemy
<!-- card:denies P020a -->
It denies the enemy the belief that the night and the distance protect him. From 1964 a COSVN courier on a trail in Tay Ninh, a province committee in a hamlet in Dinh Tuong, a Group 559 way-station on Route 92 after October 1965, or a camp holding prisoners can be reached in the dark, at 300 km, by men who see and cannot be seen, within an hour or two of being found [E: D5, D10]. It denies him the clearing at the edge of the base area as a safe place to receive a fleeing American team: the team can be taken out through the trees on a rope in the dark [S4]. It denies him time with a downed American aircrew in Laos and the North, which history's daylight rescue gave him [E: judgment]. It denies him nothing about his main force, his sanctuary in Cambodia, his Trail's capacity or his strategy.
<!-- /card -->

### D16 · Honest verdict
<!-- card:verdict P020a -->
This is the best special operations aviation in the world, given to the theater that most needed it, three years before history's commanders knew what to ask for. Its value is real, specific and large inside its field. Every special operations force this record already holds has been flying on borrowed lift by day: SOG's teams on H-34s and Hueys, Delta on a company of light helicopters, the task force on whatever the corps lent it [M014] [S10]. With the regiment they go at night, at three times the range, through cloud, with a gunship overhead that can see. Delta's raids become raids that arrive before the warning does, and SOG's teams in Laos stop being met at the clearing as often. Downed aircrew in Laos and the North are recovered at night instead of waiting for dawn. I expect the result to be measured in a few hundred more senior cadre taken over the war, a few percent less tonnage arriving from better-placed road-watch teams, and a few hundred American airmen and special operators who come home instead of dying or going to the Hanoi Hilton [E: Part 2 will test these]. That is a good deal for 2,700–3,000 men and about 12–17 aircraft a year [E: D2, D11]. It is not a change in the war's trajectory. The regiment finishes what others find, faster and further than anyone could, and the war's problem was never the finish. It was finding the main force under the trees and the cadre inside the hamlet, and the borders behind both. The Night Stalkers fly to the edge of those problems at night and come back with men who could not otherwise have reached them.

**By type, in one sentence each.** The MH-47G is the regiment's reach: a troop of 30 to anywhere in the South or the panhandle at night through cloud, and the rescue helicopter history never had [S3]. The MH-60M is its workhorse, the best raid and team helicopter in the war [S4]. The DAP is the precise gun over the raid, and the one aircraft in the regiment that Part 2 may find more useful to the war at large than to special operations [S5]. The MH-6M is a scalpel for the Delta's hamlets and the towns, at short range and in clear weather [S6]. The AH-6M is the close gun over men in contact at night, the aircraft that stays over the crash site [S6] [S8].
<!-- /card -->

<!-- card:figures P020a -->
- 160th SOAR (A), 2026 configuration: 72 MH-47G, 72 MH-60M (56 assault, 16 DAP), 24 MH-6M, 24 AH-6M = 192 helicopters; about 2,700–3,000 people in Vietnam, about 930 aircrew of whom 360–400 pilots [U] [S1] [E: D2]
- Arrives 1 January 1964 under MACV, working first for SOG; under MACV-JSOC from 15 August 1964 [U: CONFIG default] [M014]; borders as history: Laos from 18 October 1965, Cambodia from September 1967, the North only for aircrew rescue [M014] [H]
- Bases: HQ Tan Son Nhut; 1st Bn Bien Hoa (Little Birds, DAPs, 16 MH-60M; Can Tho forward); 2nd Bn Nha Trang (24 MH-47G, 8 MH-60M; rescue and long range); 3rd Bn Da Nang (24 MH-47G, 16 MH-60M; Khe Sanh, Phu Bai); 4th Bn Pleiku (24 MH-47G, 16 MH-60M; Kontum, Dak To, Ban Me Thuot) [E: D1]
- MH-47G: crew 5, 11,340 kg useful load, about 30–33 troops, mission radius 630 km unrefuelled, probe for air refuelling, APQ-187 terrain-following radar, ZSQ-2 FLIR, 2 M134 and 2 M240D [S2] [S3] [E: troops]
- MH-60M: crew 4, up to 9 troops, 140 kt cruise, radius about 330–370 km with internal auxiliary fuel, probe, APQ-187 and ZSQ-2, SPIES for 8, hoist [S4] [E: radius]
- DAP: 2 fixed M134, up to 2 M230 30mm (1,100 rounds), up to 4 19-round 70mm pods (APKWS), up to 16 Hellfire, laser designator, DVEPS, CIRCM; typical raid load 2 M134, 1 30mm, 1 rocket pod and 4 Hellfire, radius about 260–290 km [S4] [S5] [E: load and radius]
- MH-6M: crew 2, up to 6 men on benches, 650 shp, 4,700 lb, range 430 km, radius 120–150 km loaded; unarmed; no radar [S6] [S8] [E: radius]
- AH-6M: crew 2; 2 M134 or GAU-19, two 7-round 70mm pods, up to 4 Hellfire; laser designator; radius 140–180 km; no radar [S6] [S8] [E: radius]
- Fuel about 1.3–1.4 million US gallons (4,500–4,700 short tons) a month at 30 hours per aircraft, Pleiku alone about 45 tons a day [E: D8]
- Losses about 12–17 aircraft a year in 1965–68 against 6–10 replaced; pilots take about two years to make [E: D11, D2]
<!-- /card -->
