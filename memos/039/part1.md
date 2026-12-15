# Memorandum 039 — Part 1 of 3 · §1 Provision dossier
<!-- audit -->
*Audit — Memo 039, Part 1/3 · v1.0.9 · provisions: 1 (P039a) · dossier fields: 16/16 (floor 16) · tagged figures: 211 · untagged warnings: 0 · sources: 9 · designations: ~46 (floor 20) · variables pushed: 6 · structural deviation: none*

## §1.1 BAE Systems M777A2 155mm/39-calibre lightweight towed howitzer, with the modern 155mm ammunition family less Excalibur — P039a

### D1 · Designation, manufacturer, in-service date, quantity, unit organisation

The gun is the BAE Systems M777A2, the 155mm/39-calibre lightweight towed howitzer that the Marine Corps first fielded with the 3rd Battalion, 11th Marines in May 2005 and the Army fields in its infantry and airborne brigades [S1]. Its structure is titanium and aluminium; it weighs about 4.2 tonnes [S1]. It is the A2 build in its 2026 configuration: the Digital Fire Control System, with an inertial navigation unit backed by GPS, a vehicle motion sensor, a mission computer and displays at the gunner's station and the section chief's, onboard power, and digital and voice radio [S2]. The A2's software block was written to fire the M982 Excalibur; this provision brings no Excalibur, and the software's Excalibur mode will sit unused [U].

It replaces every M114 and M114A1 155mm towed howitzer in the war, one for one, on the dates history put them there [U]. That is a large and scattered inventory, and I give my reading of it plainly because the record does not hold it. The M114A1 was the medium towed howitzer of the US Army, the Marine Corps, the RVNAF and the Korean divisions throughout the war [S3] [S4]. I read the provision's every M114 to mean every one in theater in American, Vietnamese and allied hands, including the Korean divisions' 155mm battalions and any Thai battery that held one [U]. No provided unit of the record carries an M114 (the special operations units of memoranda 014, 017, 020, 024 and 033 have no towed artillery), so the standing rule that provided units keep their own equipment touches nothing here [U].

The quantities are my estimates from battalion organisation, because no source I found gives an exact count by year:

| Force | Organisation | M777A2 on history's dates |
|---|---|---|
| RVNAF | Corps and division 155mm battalions of 18 guns: about four in 1964, one a division by 1969, about 15–17 in 1972–73 as the artillery grew from 29 battalions to 58 [S9] | about 70–90 in 1964; about 170–200 in 1968–69; about 290–330 in 1972–73 [E: battalions × 18, plus guns in district and firebase sections] |
| US Army | Towed 155mm battalions of three six-gun batteries, about five in January 1968 and about nine in July 1969, with 155mm batteries in composite battalions [S4] | about 160–180 at the 1968–69 peak [E: S4's battalion list × 18, plus composite batteries] |
| US Marine Corps | The 155mm battalions and batteries of the 11th and 12th Marines | about 40–50 at the peak [E: two to three battalions' worth] |
| Republic of Korea | The 155mm battalion of the Capital and 9th Divisions | about 36–54 from 1965–66 [E: two to three battalions of 18] |

That is about 440–500 M777A2s in theater at the 1968–69 peak and about 620–700 delivered by 1973 with float and replacement [E: sum of the table plus a 10–15% float]. SIPRI lists 100 M114s for South Vietnam [S3]; I treat that as a delivery record that misses the guns the US Army handed over from its own battalions in 1969–72 under Vietnamization, and I say so rather than adopt it. The real-world United States fleet of M777s is 999 guns [S1], so the number is large but not beyond what the line built.

They arrive on history's dates, beginning with the ARVN's corps battalions on 1 January 1964 (CONFIG `default_arrival`) [U]. Organisation is unchanged: six-gun batteries, three batteries to a battalion, the battalion in general support of a division or a corps, and single sections in the ARVN's district and firebase positions [S4]. The gun is towed, so the M54 5-ton truck and the Marine Corps' tractors that pulled the M114 pull it, a lighter load than they were built for [S1] [E: the M777's 4.2 t against the M54's towed rating of about 6.8 t on road].

The ammunition is the modern 155mm family except Excalibur [U]: the M795 high explosive and its insensitive-munition version, the M549A1 rocket-assisted projectile, the M1128 base-bleed high explosive, the M1156 Precision Guidance Kit fuze, the M864 base-burner and M483A1 dual-purpose improved conventional munitions, the M825A1 smoke, the M485A2 and M1066 illumination, the M692/M731 ADAM and M718A1/M741A1 RAAMS scatterable mines, the M739A1, M762A1, M767A1 and M782 fuzes, and the M231 and M232A1 Modular Artillery Charge System [S5] [S7] [U]. The XM1113, still in qualification for 58-calibre tubes, is not counted as fielded for this gun [E: its programme status in 2026]. Everything is kept supplied from CONUS at a reasonable rate, with production and shipping times (CONFIG `provisions_sustained`) [U]. The RVNAF's guns and rounds after 29 March 1973 are military aid on the year's appropriation, under the same condition [U].

### D2 · Crew and complement; personnel spaces against the ceiling

The normal section is eight men and the minimum firing crew five; in extremity three can fire it [S1]. The M114A1's section was about eleven [E: the 1960s US Army TO&E of a section chief, gunner, assistant gunner and cannoneers, plus the truck driver]. The new gun's section is therefore two or three men smaller, but I do not cut the batteries' strength: the men freed go to the ammunition section, which a 30 km gun keeps busier, and to the fire direction centre, whose work does not shrink because the gun computes for itself [E: the 2026 battery organisation keeps an FDC of about ten].

The increment of spaces is small and technical. Each battalion needs two or three digital fire-control repairers and a share of a field service representative; each corps needs an ammunition team to store and handle MACS charges, which come in rigid combustible cases and are packed differently from the bagged charges they replace, and PGK fuzes, which are electronic and need a dry store. I put this at about 150–250 American spaces across the war, US and advisory together [E: about 2–3 per battalion for 25–30 US and ARVN battalions, plus 40–60 contractor and ammunition specialists]. CONFIG sets no troop ceiling, so the spaces bind only as a training and rotation cost.

### D3 · Weapons and payload

The cannon is the M776, a 39-calibre 155mm tube with a muzzle brake, elevating from 0° to +71.7° [S1]. It fires the whole NATO 155mm family, old and new: the M107 high explosive that the M114 fired is still a legal round for it, and so is the bag-charge propellant of the 1960s, so the ammunition in the depots on 1 January 1964 does not become waste [S1] [S7] [E: the M3A1 and M4A2 bag charges are on the M777's firing tables].

The rounds I expect the batteries to fire most:

| Round | Type | Weight | Fill | Range from this gun | What it is for |
|---|---|---|---|---|---|
| M795 | HE, insensitive-munition version | about 46–47 kg [E: published 103 lb] | about 10.8 kg TNT or IMX-101 [E: published] | 23.5–24 km [S1] [S2] | The workhorse: more fragments and a better shape than the M107 |
| M107 | HE, the 1960s round | about 43 kg [E: 95 lb per round, S4] | Composition B or TNT | about 21 km [S1] | What the depots already hold |
| M549A1 | HE rocket-assisted | 43.6 kg unfuzed [S6] | 6.8 kg TNT [S6] | 30 km [S6] | Counter-battery and deep targets; smaller burst |
| M1128 | HE base-bleed | about 47 kg [E: published] | IMX-101 [E: published data, not in a consulted source] | about 30 km [S1] | Range without the RAP motor's dispersion |
| M864 | DPICM, base-burner | about 47 kg [E: published data, not in a consulted source] | 72 grenades [E: published] | about 28 km [E: published] | Troops in the open, soft vehicles |
| M483A1 | DPICM | about 47 kg [E: published data, not in a consulted source] | 88 M42/M46 grenades [S7] | about 17.5–18 km [E: published data, not in a consulted source] | Area targets inside normal range |
| M825A1 | WP smoke | about 47 kg [E: published data, not in a consulted source] | felt wedges of white phosphorus [E: published data, not in a consulted source] | about 22 km [E: published data, not in a consulted source] | Screens and marking |
| M485A2 · M1066 | Illumination · infrared illumination | about 42–46 kg [E: published data, not in a consulted source] | candle under parachute | about 17.5–18 km [E: published data, not in a consulted source] | The posts' nights; the IR round for night-vision devices |
| M692/M731 · M718A1/M741A1 | ADAM anti-personnel · RAAMS anti-armour scatterable mines | about 46 kg [E: published data, not in a consulted source] | 36 ADAM or 9 RAAMS mines [E: published] | about 17.5 km [E: published data, not in a consulted source] | Closing a route or a ford for hours to days |

The fuzes are the M739A1 point-detonating, the M762A1 and M767A1 electronic time, the M782 multi-option, and the M1156 Precision Guidance Kit [U] [S5]. The PGK screws into the nose of an M795 or an M549A1 in place of the fuze, steers with canards on GPS, and in its 2015 lot test put the median round within 10 metres of the aim point; it is specified to land within 50 metres at any range and will not arm if it predicts a miss of more than 150 metres [S5]. The unguided M549A1 at its full 30 km has a CEP of about 267 metres [S5]. That pair of numbers is the whole meaning of the provision at long range: the RAP reaches, the PGK hits.

The charges are the Modular Artillery Charge System: the M231 for the lower zones and the M232A1 for the upper, rigid combustible modules that the crew counts out rather than cuts from a bag [S7] [U]. The top zone is what reaches 23.5–24 km with the M795 and 30 km with the M549A1 [S1] [S6].

Rates of fire: two to four rounds a minute normally, up to eight a minute for no more than two minutes, and two a minute sustained [S1] [S2]. The M114A1's sustained rate was 40 rounds an hour [S3].

### D4 · Sensors: triple canopy, night, monsoon

The howitzer has no sensor that sees the enemy. Its sensors look at itself. The inertial navigation unit, aided by GPS and a motion sensor, tells the gun where it is and which way its tube points, and the mission computer turns a target's coordinates into a deflection and quadrant within 1 mil [S2]. That means no survey party, no aiming circle, no collimator on wet ground at dusk, and no error in the gun's own position to add to the observer's.

Against triple canopy it is blind, as every gun is. The target comes from an observer, a forward air controller, a radar, a Gray Eagle (P018a) or the LIDAR aircraft of memorandum 036 (P036b) [M018] [M036]. At night the gun's displays are lit and its laying needs no light on the sight. In the monsoon the GPS signal comes through cloud and rain; the PGK steers through cloud to a coordinate, and so a round can hit a ford or a gun pit that no one can see, provided someone has its coordinate [S5] [E: GPS reception is unaffected by rain at the L-band frequencies]. The space constellations exist under CONFIG `space_constellations = "PRESENT"`, and the enemy of 1964–76 has no GPS jammer [U] [E: no jammer of the period works against L-band navigation].

This is a weapon of the half of the find-and-fix problem that concerns the main force, once it has been found. It does nothing to identify the infrastructure in a hamlet (A6).

### D5 · Performance

| Measure | M777A2 | M114A1 (history) |
|---|---|---|
| Weight in action | about 4,200 kg [S1] | about 5,600–5,800 kg [S3] [S4] |
| Maximum range, standard HE | 23.5–24 km (M795) [S1] [S2]; about 21 km with the old M107 [S1] | 14.6 km (M107) [S4] |
| Maximum range, extended | 30 km (M549A1 RAP or M1128 base-bleed) [S1] [S6] | none fielded for it in the war [E: the M549 was a 1970s round for the newer tubes] |
| Rate, sustained | 2 rounds a minute [S2] | 40 rounds an hour [S3] |
| Rate, maximum | 8 rounds a minute for 2 minutes [S1] | about 4 a minute for a short burst [E: published M114A1 data] |
| Emplacement · displacement | 2 min 10 s · 2 min 23 s [S1] | about 5–8 minutes with survey and aiming circle [E: 1960s battery drill; the survey itself took longer] |
| Elevation | 0° to +71.7° [S1] | −2° to +63° [E: published] |
| Section | 8, minimum 5 [S1] | about 11 [E: D2] |

The range is the thing. A battery that reaches 14.6 km covers a circle of about 670 square kilometres [D]. One that reaches 24 km covers about 1,810, and one that reaches 30 km about 2,830 [D]. That is 2.7 times the ground with the standard round and 4.2 times with the rocket-assisted round [D]. The M-46 130mm field gun, the PAVN's long arm, reaches 27.49 km with its standard HE [S8]. History's 155mm battery sat inside that range with nearly 13 km of the M-46's reach to spare [D]; this one reaches about 2.5 km beyond it, with the RAP or the base-bleed round only [D: 30 km against 27.49 km].

The gun has no armour. Its crew works in the open, as the M114's did.

### D6 · Communications, datalink, and talking to ARVN

The gun takes its fire mission in two ways: by digital message to its mission computer, or by voice from the fire direction centre with the data keyed in at the section chief's display [S2]. In 2026 the digital path runs from AFATDS through a radio such as the AN/PRC-117G or SINCGARS; this provision brings the gun's own displays and radio interface, not a battalion's digital fire-control network [U] [E: the provision names the gun and ammunition, not the fires network]. In 1964 the mission therefore arrives by voice on the battery's FM net, as it did for the M114, and the gain is inside the section: no hand computation, no sight picture, no survey.

Talking to the ARVN is no harder than before. A Vietnamese FDC sends a voice mission on its PRC-25 or PRC-77; the Vietnamese section chief keys it in. The gun's display software is in English; I assume a Vietnamese-language load or a translated card is produced for the RVNAF in the first months [E: a localisation task of weeks for a contractor, not a capability limit]. The combined command of memorandum 012 already clears ARVN and US fires through the corps-area fires centres (P012a) [M012]; this gun answers those calls faster and from further away, through the same clearance.

### D7 · Domain conditions

**Ground.** The M777 is lighter than the M114 by about a tonne and a half on the same width of wheel [S1] [S3], so it bogs less on laterite and in the paddy dikes' soft shoulders. Its four spades and its low silhouette need a reasonably level platform; on a cramped hilltop firebase like those of the Que Son and the A Shau's rim, the 10.7-metre length in action is the constraint, not the weight [S1]. In the monsoon the trails sink and the spades need timber under them, as the M114's did [E: field practice].

**Air.** It slings under a CH-47 [S1], and under a CH-53D or E [S2]. That matters in this war more than any other figure in this table after the range. The M114 at 5.6–5.8 tonnes needed a CH-54 Tarhe or a late-model Chinook in good conditions, or had to go in pieces [S3] [S4] [E: the CH-47A's useful hook load in the heat and altitude of the Highlands was about 3.5–4.5 t]. The M777's 4.2 tonnes sits at the edge of the CH-47A's hot-day hook load from 1965, within the CH-47B's from 1967 and the CH-47C's from 1968, and well inside the CH-54A's from 1965 [E: published lift figures for each model, derated for 30–35 °C and 1,000 m]. Before the first Chinooks reach the 1st Cavalry Division in September 1965 [H], nothing in theater lifts it whole, and in 1964 the ARVN's battalions move by road as they did.

**Survivability.** The battery's threat is the PAVN's mortars and recoilless rifles at the wire and its 130mm guns and 122mm rockets from beyond it. The titanium structure is no tougher against fragments than steel; Ukraine's experience is that fragment damage keeps about two guns of six in a battery under repair after heavy shelling [S1].

### D8 · Logistics footprint

The gun burns no fuel of its own beyond its small onboard power unit [S2]. Its footprint is the round. A 155mm round with its charge and fuze weighs about 47–55 kg [S6] [E: projectile plus MACS modules and packing], so a battery firing 300 rounds a day draws about 15–16 tonnes [D]. The longer reach changes what that means: a battery that covers four times the ground answers more calls, and if it fires more, the trucks and Chinooks carry more [E: the gun's demand on LOG.distribution rises with its reach unless the ground it covers lets other batteries go].

The RVNAF cannot supply what is new. The arsenal at Bien Hoa forges 155mm shell bodies on its 105mm and 155mm lines and the Powder and Explosives Works fills them from 1966 (P008a, P023a) [M008] [M023]. Those are M107-pattern bodies, which this gun fires to about 21 km [S1]; but the record has the RVNAF's 155mm rounds bought abroad, not filled at home (EV000-89) [M011], and whether the arsenal's order book turns to 155mm under this provision is a question for Part 2, not a figure I can set here. The arsenal cannot make the M549A1's rocket motor, the M795's IMX fill, the MACS modules, the electronic fuzes or the PGK. Those come from CONUS: a crated round, fuze or charge reaches its battery about 4–8 weeks after the demand, under CONFIG and errata E06 and E07 [U].

Spares are titanium structural parts, hydraulic seals, recoil components, the inertial navigation unit and the displays; only BAE's line and its US suppliers make them, about 70% of the parts US-built [S1]. The tube wears out at about 2,500 full-charge rounds, and Ukraine's crews have changed tubes several times in 6,000 rounds [S1]. A battery firing at the rate of Con Thien in 1967 needs new tubes within months; that demand goes on the CONUS line too.

The PGK is the scarce item. Over 100,000 had been delivered by September 2022, ten years after the first firing [S5]; foreign sales priced them at about $12,700–13,500 each [D: S5, $54 million for 4,002 and $70 million for 5,500]. I put the sustainable supply to this theater at about 1,500–2,500 a month at the 1968 peak, with the US Army's other demands met [E: a 2026 line of about 25,000–35,000 a year, most of it to this war]. Against a theater that fires hundreds of thousands of 155mm rounds a month, that is one round in a hundred or so [E: history's medium-artillery expenditure].

### D9 · Transferability to ARVN

The gun is easier to hand over than the M114 in the section and harder in the workshop. An ARVN section trained on the M114 learns the M777A2's drill in about four to six weeks; the digital fire control removes the hardest skill the old gun needed, the gunner's sight picture and the survey [E: the 2026 US Army new-equipment training of about three to four weeks for a section, longer in translation]. The RVNAF's gunners are already trained to the 2026 standard of memorandum 029, whose branch AIT at the artillery school teaches the US Army's 2026 field artillery curriculum (P029b) [M029]; the 2026 field artillery curriculum is written for this gun and its fire control.

The workshop is the problem. The RVNAF's ordnance companies can replace tyres, seals and spades and change a tube; they cannot repair an inertial navigation unit, a mission computer or a cracked titanium casting [E: the electronics base of memorandum 008 builds radios and batteries, not navigation-grade instruments, P008b]. Those go back to CONUS. After 29 March 1973 the RVNAF's spares and PGK fuzes are bought on the appropriation (CONFIG), and a gun whose fire control has failed falls back to its optical sight and a manual solution, which the A2 keeps as a backup [E: the M777's optical backup fire control].

Transfer follows history's dates: the US Army's towed 155mm battalions handed guns to the ARVN in 1969–72, and those guns are M777A2s [U].

### D10 · Employment envelope

It performs to its specification when the target has a coordinate, the battery has ammunition at the gun, and the GPS is on. With those three it puts a PGK-fuzed round within about 10 metres at 30 km, by day or night, through cloud [S5] [S6].

Its performance falls off in four ways. First, without a target coordinate, it is a 155mm gun that reaches further, no more. Second, at extended range without a PGK the rocket-assisted round scatters, about 267 metres CEP at 30 km [S5], so area fire at full range costs many rounds a target. Third, sustained fire wears it down: the 2,500-round tube life and the two-rounds-a-minute sustained rate set what a battery can do over weeks, not hours [S1] [S2]. Fourth, the ration: after 1973 the gun fires what the appropriation buys, and the longer reach is worth nothing on a day it is not allowed to fire.

The radius from base is the gun's reach: about 24 km for ordinary missions and 30 km for the rounds that cost more [S2] [S6]. Tempo over weeks is set by the tube, the ammunition and the lift.

### D11 · Failure modes

What breaks first is the electronics. When the inertial navigation unit or the display fails, the section lays the gun with its optical backup and an aiming circle, as the M114's crews did, and the gun loses its two-minute emplacement and its own location [E: the A2's degraded mode]. The battery keeps firing; it is slower.

Second, the hydraulics and the recoil system wear under heavy fire. Third, the tube erodes at about 2,500 full-charge rounds [S1]. Fourth, fragments: after a night of shelling about two guns of a six-gun battery need repair, in Ukraine's experience [S1].

A partial failure looks like a battery firing four guns of six, laid by hand. A total failure of the PGK supply looks like the M114 with longer reach. While a gun waits for a part from CONUS, the battery's remaining guns cover its ground, and with a 24 km reach the battery next door often covers it too, which the M114 battalions could not do [D].

### D12 · Degradation curve

At month one the gun is new, the crews fresh from training, the tubes unworn, the spares pack full. At month twelve, at the rate of fire of 1967 or 1968, I expect about 80–88% of guns firing on a given day, against about 85–90% for the M114 [E: a more complex gun with electronics and hydraulics, offset by an easier drill and a lighter structure]. What declines first is the tubes, then the fire-control electronics in the monsoon's humidity, then the titanium structure's welds on the guns moved most by helicopter [E: published data, not in a consulted source]. Crew proficiency does not decline; it rises, because the digital fire control spares the crews the skills that tired men lose.

For the RVNAF after 1973 the curve is set by the appropriation: under the 1974 ration, guns waiting on a fire-control part from CONUS will lay by hand [E: published data, not in a consulted source].

### D13 · Comparative benchmark

The gun it displaces is the M114A1, and the margins are large:

- **Reach:** 23.5–24 km against 14.6 km with the standard round, about 1.6 times; 30 km with RAP or base-bleed, about 2.05 times [S1] [S4] [S6] [D].
- **Ground covered:** about 2.7 times with the standard round, 4.2 times with the extended rounds [D].
- **Against the M-46:** from 13 km outranged to about 2.5 km outranging, with the extended rounds only [S8] [D].
- **Accuracy at long range:** a PGK round's median miss under 10 metres against the unguided M549A1's CEP of 267 metres at 30 km, more than 25 times better [S5] [D]; against the unguided M107 from an M114 at 14 km I estimate a CEP of about 100–150 metres [E: range-probable errors of the period].
- **Speed into action:** about 2 minutes against about 5–8 [S1] [E: published data, not in a consulted source].
- **Weight:** about 4.2 t against 5.6–5.8 t, about three-quarters [S1] [S3] [D].

It does not displace the M101A1 or M102 105mm, which remain the direct-support guns, nor the M107 175mm and M110 8-inch, nor the self-propelled M109 155mm [U]. The 175mm still outreaches it at 32.7 km [M021], but the M107 175mm was famously inaccurate at range [H], and the M777's PGK round at 30 km is more precise than anything the 175mm ever fired.

The studies hold this ground. The air-war study puts the ARVN's minutes from a call to rounds on target 3–11 minutes below history across the war and the RVNAF's own share of its fire support 13–17 points above history at the end of 1974, almost all of it the VNAF's laser bombs and gunships and the arsenal's 105mm rounds (`studies/air-war`) [X-ST04] [X-CP06]. The record's chapters say that in 1974 the PAVN fought where its 130mm, ranging 27 kilometres, outranged the 105mm at 11, and that at Phuoc Long the 130mm guns silenced the province's two 155mm and four 105mm howitzers in the first week (Phase VI) [X-008]. This provision is measured against exactly that sentence.

### D14 · Negative specification
<!-- card:negative P039a -->
The M777A2 does not find anything. It reaches 24–30 km and hits within about 10 metres only when someone gives it a coordinate, and nothing in this provision supplies one: no counter-battery radar, no new observers, no AFATDS [S2] [U]. The PAVN's 130mm guns are outranged only by the M549A1 and M1128 rounds, by about 2.5 km [D], and an unguided RAP round at 30 km scatters with a CEP of about 267 metres [S5]; a counter-battery kill at that range needs a PGK, and the PGK supply is about one round in a hundred [E: D8]. The gun is not faster in sustained fire than its crews can feed it, 2 rounds a minute, has no armour, and wears its tube out in about 2,500 full-charge rounds [S1] [S2]. It does not replace the 105mm, 175mm or 8-inch guns or the self-propelled M109 [U]. Before September 1965 nothing in theater lifts it whole by air. After 29 March 1973 the RVNAF's rounds, PGKs and electronic spares are bought on the appropriation and rationed like everything else; the arsenal can forge an M107-pattern body for it but not a RAP motor, a MACS charge or a fuze. There is no Excalibur, so no 40 km and no precision without the PGK [U] [S1].
<!-- /card -->

### D15 · What it denies the enemy
<!-- card:denies P039a -->
It denies the PAVN's 130mm M-46 the free stand-off it held all war: a gun line between 15 and 27 km from an allied battery could fire without answer [S4] [S8]; from 1964 it can be answered from 30 km, and with a PGK and a coordinate, hit. It denies the enemy the dead ground between history's firebases, which shrinks by about two-thirds as each battery covers 2.7–4.2 times the ground, and it denies the main force some of the minutes in which it broke contact before the guns were laid.
<!-- /card -->

### D16 · Honest verdict
<!-- card:verdict P039a -->
This is a real and substantial improvement in one arm, and I am glad to have it. The M777A2 nearly doubles the reach of the theater's medium artillery, from 14.6 km to 24 and to 30 with the long rounds [S1] [S4] [S6]; it emplaces in two minutes without survey; it slings under a Chinook; and with the PGK it puts a round within 10 metres at any range it can reach. It turns the counter-battery war: at Con Thien, Khe Sanh, Quang Tri and Phuoc Long the 130mm outranged every gun on our side but the inaccurate 175mm, and now it does not [S8] [D]. But it is a gun, and the war's acute problem is finding the enemy, not reaching him. It does nothing for the hamlets after dark, the VCI, the Trail or the sanctuaries, and the PGK is too scarce to make every round precise. Its largest effect is in the set-piece battles of the DMZ in 1967–68 and the conventional fights of 1972 and 1974–76, and after 1973 it is worth exactly the rounds the Congress pays for. I expect it to move capability inside the current rung, not the rung.
<!-- /card -->

<!-- card:figures P039a -->
- Weight about 4.2 t against the M114A1's 5.6–5.8 t; slings under a CH-47 (B or C model reliably, the A at the edge in Highland heat) [S1] [S3] [E: published data, not in a consulted source]
- Range 23.5–24 km (M795), about 21 km (old M107), 30 km (M549A1 RAP or M1128 base-bleed), against the M114A1's 14.6 km and the M-46 130mm's 27.49 km [S1] [S4] [S6] [S8]
- Ground covered per battery about 2.7× the M114's with the standard round and 4.2× with the extended rounds [D]
- M1156 PGK: median miss under 10 m, within 50 m at any range; the unguided M549A1's CEP at 30 km about 267 m [S5]
- Emplacement 2 min 10 s and displacement 2 min 23 s, with GPS/INS self-location and no survey [S1] [S2]
- Rate: 2 rounds a minute sustained, 8 a minute for 2 minutes; tube life about 2,500 full-charge rounds [S1] [S2]
- Inventory: about 70–90 in 1964, about 440–500 in theater at the 1968–69 peak, about 290–330 RVNAF in 1972–73 [E: D1]
- PGK supply about 1,500–2,500 a month at the 1968 peak, about one 155mm round in a hundred; about $12,700–13,500 each [E: D8] [D: S5]
- Spaces about 150–250 US across the war, mostly fire-control maintainers and ammunition specialists [E: D2]
<!-- /card -->
