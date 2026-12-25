# Reach-Tripped Louver Chest Guard That Stands Up Before Every Ride Without Gas or Electronics

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Transportation & Mobility](https://unpatentable.org/innovation/?domain=transportation-mobility)
**Subdomain:** [Human Factors in Transportation](https://unpatentable.org/innovation/?domain=transportation-mobility&subdomain=human-factors-in-transportation)

---

### Why We Invented This Technology
Motorcycle, scooter and motorbike-taxi riders are among the most exposed people on the road: powered two- and three-wheeler users make up roughly 30% of the world's 1.19 million annual road deaths (WHO), or about 350,000 people a year, mostly working-age riders in low- and middle-income countries. A helmet does nothing for the chest, and [Transport for NSW](https://www.transport.nsw.gov.au/system/files/media/documents/2026/crs_motorcycle-rider-airbag-vests.pdf) reports thoracic injuries in about one in four seriously hurt riders; its best airbag vest result cut the modelled risk of a serious chest injury from 85% to 9%, though another comparison fell only from 33% to 27%, and these are lab results, not real-world outcomes. Patents are a documented barrier: Dainese's claims [kept Alpinestars' Tech-Air vests off the German market](https://eprints.soton.ac.uk/442060/1/Sites_of_qualification_JCE_author_accepted_version.pdf), and the firm once counted [26 airbag patents](https://www.motorcycle.com/features/airbag-battle-alpinestars-v-dainese.html). How much of today's price is due to patents rather than certification, low volume or branding is not established, but if nothing changes, the riders at greatest risk will keep riding with unprotected chests.

### The Innovation
## Abstract

Wearable airbags must detect a crash and inflate within a fraction of a second. This design removes that race. A flat chest panel of hinged, crushable plastic louvers springs to full thickness whenever the rider stretches both arms toward the handlebars, then latches there for the whole ride. No crash is sensed. A cable across the shoulder blades sums both arm movements and subtracts a preset slack, a mechanical version of the threshold "brain switch" used in brain-computer interfaces. The upright louvers form an open, ventilated crush zone about 45 mm deep. Crushed tiles are replaced with pieces cut locally from corrugated polypropylene sheet. The estimated retail price is $15–25.

## Background & Prior Work

Tethered and electronic airbag vests offer deep cushioning but need gas, a trigger and re-arming. Static foam or hard-shell protectors (EN 1621-3 class) are cheaper, but trade thickness against comfort and airflow.

Searches found close partial precedents. [US4467475A](https://patents.google.com/patent/US4467475) describes a rider's chest protector whose louvers level with forward lean for airflow. [US6378140B1](https://patents.google.com/patent/US6378140?oq=leatt+helmet) discusses off-road protectors with shoulder caps that follow the arms. [US7040658B2](https://patents.google.com/patent/US7040658) discloses rigid cellular absorbers that deploy, mainly for vehicles. [US7380291](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7380291) covers inflatable garments and discusses speed-based arming.

None of the excerpts reviewed shows a two-arm reach releasing a stored-energy, non-inflatable crush panel that latches upright before riding. That combination is the contribution here.

## Competitive Landscape & Strategic Edge

Airbag suppliers such as Dainese, Alpinestars, In&motion, Helite and Hit-Air compete on trigger quality and inflation speed. Pad makers compete on thinness. Both accept the same premise: protection must be thin until the crash. The blind spot is that thickness is a nuisance mainly off the vehicle, when walking, eating, waiting or storing the garment. While riding, an open 45 mm layer is tolerable and lets air through. Detecting "riding" is far easier than detecting "crashing", because a wrong answer costs only temporary bulk. This permits a slow, spring-driven, low-precision mechanism assembled from sheet plastic, webbing, elastic cord and ratchet buckles, with no cartridge, battery, firmware or subscription.

## Core Concept

**Inversion.** Conventional systems are flat by default and need energy at the moment of impact. Here, *upright is the relaxed state and flat is the armed state*. The rider's hands store the energy when folding the panel. Reaching for the handlebars only releases a small hook. If the hook wears or the cable jams on release, the inspection step is simple: a red strip stays visible until the panel is fully upright. If the hook slips, the panel simply stands up.

**Louver panel.** The panel covers about 208 × 276 mm, with its base starting 50 mm below the sternal notch. It holds 24 tiles in four columns and six rows at 46 mm pitch. Each tile is a shallow channel, 45 mm tall with a 50 mm web and two 8 mm flanges, cut from 3 mm fluted polypropylene sheet (about 500 g/m²). Flutes run along the 45 mm crush direction. The bottom tab slides into a webbing pocket on a perforated 2 mm HDPE base strip and acts as a hinge. The top edge is hinged to a perforated 2 mm HDPE cap strip. Webbing links neighbouring base and cap strips across columns, so the panel follows chest curvature.

**Two opposed groups.** The upper three rows lie flat with tips pointing up; the lower three lie with tips pointing down. Moulded wedges hold every tile at a 10° rest angle, avoiding the dead point at 0°. Cap travel per group is:

x = h·cos 10° = 45 × 0.985 ≈ 44 mm

The two cap assemblies therefore close a central gap of about 89 mm, and all tiles rise together whatever the row count. Panel thickness changes from about 20 mm to 49 mm, excluding 8 mm of ventilated backing studs.

**Drive and lock.** Two elastic cords bridge the gap, pulling about 40 N in total when flat and 15 N when closed, storing roughly 2.4 J. Two ladder-strap ratchets, of the type used on snowboard bindings, click through sleeves as the gap closes and prevent reopening. Butting caps alone would still allow the whole panel to sway. Each column therefore has a diagonal 25 mm webbing check tape per group, anchored 45 mm beyond the hinge line and about 64 mm long, which becomes taut at 90°. The upper tapes stop downward sway, the lower tapes stop upward sway, and the ratchets make both groups act as one. For a 1.0 kN tangential load, four tapes at 45° share about 1.4 kN, or 360 N each.

**Reach switch.** Soft cuffs on the upper arms connect to one sheathed cable crossing the shoulder blades, borrowing the harness principle of body-powered prosthetic arms. The cable moves the release hook by:

y = e_L + e_R − s, with release at y ≥ 10 mm

Here e_L and e_R are left and right arm excursions (estimated 25–50 mm each) and s is adjustable slack. With s = 55 mm, a riding reach of 35 mm per arm gives y = 15 mm and releases the hook; a single-arm reach of 50 mm gives −5 mm and does nothing. Release force is about 8 N. A 0.2 N/mm series spring keeps cable tension near 12 N even after 20 mm of extra reach, limiting shoulder fatigue.

**What the brain-computer interface contributes.** Self-paced interfaces must separate a long idle state from brief intentional control. Four of their design rules are implemented mechanically:

1. *Weighted sum and threshold:* the cable adds two signals and the slack rejects idle movement.
2. *Asymmetric error cost:* if no slack setting meets both conditions, choose the one that releases too easily.
3. *State latching:* one brief signal sets the state, so the rider need not sustain it.
4. *Per-user calibration:* sit on the vehicle, grip both handlebars, shorten the slack until release, then shorten 5 mm more and test each arm alone.

An interlock follows naturally. While both arms reach forward, the cable holds the hook open, so the panel *cannot be latched flat in the riding posture*.

**Crush design.** The target mean crush force is 280 N per tile (about 4.2 N per mm of developed width) over a usable stroke of 29 mm, or 65% of height. This equals 8.1 J per tile. Twelve engaged tiles give about 3.4 kN and 97 J; a 50 J test impact needs at least seven. Notches 3–8 mm deep, staggered between neighbouring tiles, prevent simultaneous buckling and should hold the initial peak below 1.5 times the mean. These are design estimates. Builders tune sheet weight and notch depth by drop test, with proposed acceptance limits of 280 ± 60 N at 23 °C and at least 180 N at 50 °C.

**Daily use and restoration.** To fold, the rider squeezes both ratchet levers and pulls the cap groups apart until the hook catches. After any impact, a rigid 45 mm gauge slot checks each tile's height, analogous to checking electrode contact before a recording session. Any tile that is shortened, whitened or creased is slid out and replaced using a printed cutting template. Damaged tapes, caps or ratchets are replaced as complete parts.

## Physics & Logical Feasibility

Closing work is small. At 10°, a 40 N pull still lifts the caps with about 7 N of outward force (40 × tan 10°), enough to overcome light clothing but not a bag strap across the chest. Closure should take well under a second, and need not be faster because it occurs before travel.

Protection is real but bounded. For an assumed effective chest mass of 20 kg, 97 J fully absorbs an impact of about 3.1 m/s. At 5 m/s (250 J), it removes about 39% of the energy, and the chest or a second structure must manage the rest. Mean force near 3.4 kN is comparable to commonly quoted sternal tolerance of roughly 3.3 kN, so lower-force tiles should be evaluated over the sternum. Polypropylene softens with heat, which makes 50 °C testing essential.

## Implementation Readiness & Key Constraints

A 30-month programme is plausible at an estimated $1.9 million:

- **Months 0–8:** tile compression, drop and hinge tests; about 40 notch and sheet variants.
- **Months 6–14:** full-panel tests, including 30° oblique impacts, handlebar-end impactors, wet and 50 °C conditions.
- **Months 12–20:** reach measurements across body sizes and scooter types; 10,000-cycle release and latch tests.
- **Months 18–30:** instrumented dummy tests, supervised wear trials, certification and workshop training kits.

The main dependencies are consistent local sheet quality and access to an accredited impact laboratory. The hardest engineering task is keeping tiles upright during oblique crushing, when the check tapes lose tension. If the 30° test shows folding before 60% of the intended stroke, tile flanges should be deepened before further field work.

## Utility & Purpose

The guard is intended for people who ride for work and cannot afford an airbag: motorbike-taxi riders, couriers, health workers and commuters. It targets blunt chest and upper-abdominal contact with handlebars, vehicles, poles and the ground. It adds a crush layer where most riders now have only a shirt. Because it stands up automatically as riding begins, protection does not depend on remembering a tether, charging a battery or maintaining a subscription. Because it folds, it remains practical during long waits between passengers. Workshops can restore it on the same day using sheet widely sold for signs and packaging.

## Potential Applications & Impact

The panel can be built into a front-opening mesh vest, a delivery uniform or a reflective taxi bib. The same opposed-louver core could suit horse riding, cycling or work on moving vehicles, with a reach or grip posture selected for each activity. Fleet operators could supply panels with helmets and stock spare tiles.

As an enabling technology, the reach switch may matter more than the panel. It shows how protective equipment can respond to a *hazardous activity state* rather than a hazardous event, exchanging millisecond detection for a simple mechanical decision. That principle could inform human factors research on fail-safe wearables, and give brain-computer interface concepts a low-cost use outside electronics. Published tile templates and test limits would also provide a shared baseline for low-cost protector research.

## Market/Adoption Feasibility (If Applicable)

Estimated material and assembly cost is $6–9: sheet and strips $2, ratchets and hook $2, webbing, elastic and cable $2, vest and labour up to $3. A retail price of $15–25 is comparable to a basic helmet, and a replacement tile set could cost under $2. Most parts can be die-cut or bought from existing suppliers, so early production needs little tooling. Adoption barriers are appearance, bulk, counterfeit quality and doubt about benefits. Taxi platforms, unions, insurers and helmet distributors are suitable first channels. Certification under existing chest-protector standards, where applicable, would avoid requiring a new regulatory category.

## Risk & Counterarguments

A skeptic may ask why the panel should fold at all. If wear trials show riders accept permanent thickness, the simpler fixed version should win. Other risks include tiles folding sideways, handlebar ends loading only one or two tiles, helmet chin-bar contact, poor fit over breasts, and one-handed departures that never trip the switch. The visible red strip and a manual pull tab address the last risk. The guard does not protect the head, neck or spine and must not be marketed as equivalent to an airbag. Liability, inconsistent local repairs and risk compensation need attention. The searches were not a freedom-to-operate opinion.

## Open Questions & Future Research Directions

Key questions are testable. How much do both-arm excursions vary by body size, clothing and scooter geometry? What proportion of real departures release the hook, and how often does everyday lifting do so falsely? Does a graded force map, softer over the sternum and firmer toward the ribs, lower chest deflection? How much crush force remains after a year of sun and sweat? Does the open cavity measurably reduce heat strain at 15–40 km/h, and is it acceptable when stationary? Later versions could examine recycled sheet, sizes shaped for women, a back panel driven by the same cable, and child-passenger compatibility.

## Novelty Threshold Justification

**Medium Novelty.** Louvers, crushable plastic, elastic cords, ratchets and body-powered cables are all known. The closest art is [US4467475A](https://patents.google.com/patent/US4467475) (posture-related ventilation louvers) and [US7040658B2](https://patents.google.com/patent/US7040658) (deployable crush cells). The excerpts reviewed describe neither the garment nor the control logic claimed here. What appears new is the combination of (1) two-arm summed reach with subtractive slack, (2) release of hand-stored energy to raise opposed crush louvers before travel, (3) sway locking through check tapes and ratchets, and (4) an interlock preventing flat latching while reaching. Three searches cannot prove absolute novelty; a full classification search is advised.

## References & Prior Art Checks

**From recall:**
- Mason & Birch (2000), "A brain-controlled switch for asynchronous control applications," *IEEE Transactions on Biomedical Engineering*.
- EN 1621-3 (motorcyclists' chest protectors); EN 1621-4 (tether-activated inflatable protectors).

**Prior art searched:**

1. *Query:* "patent wearable chest protector motorcycle rider mechanically deployable collapsible energy absorbing slats flat to expanded, no airbag, actuated by arm or riding posture"
   *Used:* [US4467475A](https://patents.google.com/patent/US4467475), [US6378140B1](https://patents.google.com/patent/US6378140?oq=leatt+helmet), [US7040658B2](https://patents.google.com/patent/US7040658)
2. *Query:* "patent protective garment pad hinged elements rotate from flat stowed to upright deployed increase thickness impact protection spring cable non-inflatable body armor"
   *Reviewed, passive pads only:* [US9770642B2](https://patents.google.com/patent/US9770642B2/en), [US20170172228A1](https://patents.google.com/patent/US20170172228)
3. *Query:* "wearable impact protector mechanically erected by wearer body movement or posture cable harness shoulder flexion, spring-loaded pop-up standoff ribs, pre-deployed while riding, foldable deployable energy absorber garment patent"
   *Used:* [US7380291](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7380291); *reviewed:* [WO2020167214A1](https://patents.google.com/patent/WO2020167214A1/en)

Results were reviewed as search excerpts, not full claims.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/reach-tripped-louver-chest-guard-that-stands-up-before-every-ride-without-gas-or-electronics)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-reach-tripped-louver-chest-guard-that-stands-up-before-every-ride-without-gas-or-electronics)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-reach-tripped-louver-chest-guard-that-stands-up-before-every-ride-without-gas-or-electronics)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Reach-Tripped-Louver-Chest-Guard-That-Stands-Up-Before-Every-Ride-Without-Gas-or-Electronics.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Reach-Tripped-Louver-Chest-Guard-That-Stands-Up-Before-Every-Ride-With.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Reach-Tripped-Louver-Chest-Guard-That-Stands-Up-Before-Every-Ride-Wi.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/o1Wsag356XXYI9ie1iw_vDzmUhOfXCTcy0LpjZ2IYR4)
- [View Implementation Guide on Arweave](https://arweave.net/O-oH73_sxm72CTdxiVzRm8nv8-zUdJ0vktMA20WqMJU)

**Suggested Citation:**
> Unpatentable.org (2026). *Reach-Tripped Louver Chest Guard That Stands Up Before Every Ride Without Gas or Electronics.* Defensive Publication Series.
> https://unpatentable.org/innovation/reach-tripped-louver-chest-guard-that-stands-up-before-every-ride-without-gas-or-electronics

---

```json
{
  "domain": "Transportation & Mobility",
  "subdomain": "Human Factors in Transportation",
  "published": "2026-12-25",
  "arweave_main_tx": "o1Wsag356XXYI9ie1iw_vDzmUhOfXCTcy0LpjZ2IYR4",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "O-oH73_sxm72CTdxiVzRm8nv8-zUdJ0vktMA20WqMJU",
  "value_unlocked": "$0.1B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
