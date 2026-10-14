# Manufacturing

![V26 illustrative exploded view](https://raw.githubusercontent.com/aning0922/Transparent-Speaker/v0.1.0-alpha.1/docs/assets/exploded-v26.png)

V26 manufacturing candidate 02 has passed nominal CAD checks, but `physical_trial_passed=false` and `whole_machine_print_released=false`. Use it only for staged validation; it must not be represented as production-ready or whole-machine printable. The status is recorded in [delivery record](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/delivery.json) and [candidate summary](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/candidate_summary.json).

## Process boundary

The recorded formal material is PETG Matte black at 0.2 mm layer height. This is a historical candidate setting, not a universal printer preset. Before every formal print, review first-layer contact, load-bearing faces, hole/insert direction, overhangs, removable support, and marks on functional surfaces in your own slicer. In V26, 38/42 are reverse-face-down; 37/41/46/49 retain orientation with build-plate-only support; other prints use the supplied pose in [candidate outputs](https://github.com/aning0922/Transparent-Speaker/tree/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts). Do not flip parts with posts, angled holes, or bearing faces merely for bed contact.

3MF material/time figures are slicing estimates: T02 is about 4.29 g / 31 min and T03 is about 23.3 g / 2 h 04 min. They change with printer, nozzle, filament condition, slicer, and operator; they are neither quotations nor pass evidence.

## Trial sequence, scope, and stop conditions

| Stage | Download | Samples / purpose | May proceed to | Stop immediately when |
| --- | --- | --- | --- | --- |
| T01 | [91/92 joint trial](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_p04_flat_base_candidate_20261010/trial_only/T01_91_92_joint_trial.3mf) | Base-to-front-wall fit | Corresponding formal interface | Binding, offset hole, crack, forced screw; an unaccepted historical trial cannot be skipped |
| T02 | [entries and lids](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/trial_only/T02_entries_and_lids.3mf) | 93 rear-frame insert entry; 94/95 lid laps | Related lids/rear frame | Cracked/spinning insert, residual hole material, non-flush lid, or invalid left-first/right-second removal |
| T03 | [support interfaces](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/trial_only/T03_support_interfaces.3mf) | 96 display-holder foot; 97 beam; 98 bond-frame foot; 99 angled rail hole | Corresponding holder/rail/frame | Functional-face support damage, failed post/hole, bad thread, or unconfirmed measurement |

Read [trial instructions](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/trial_only/%E8%AF%95%E8%A3%85%E8%AF%B4%E6%98%8E.txt) for item limits and specified inserts. 93 permits only shallow M3×8 thread checking; never tighten it with its incomplete clamp stack. Do not clamp a bare panel with 96. 97 does not qualify full-beam load. The pose of cropped sample 99 does not qualify a full rail's first layer.

## Fillable acceptance record

Create one record per trial; treat uncertainty as failure. Retain it with slice configuration, material batch, and failed specimens in local or issue attachments.

| Date / operator | V26 file and sample | Printer, nozzle, material/drying | First layer / support | Hole or insert: size, depth, cooled thread | Fit / service sequence | Measurements and photo location | Pass/fail and next action |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |

Functional surfaces must be free of tears and uncleared entry residue. Inserts must reach intended depth with no crack, spin, or material distortion and have a smooth cooled thread. 94/95 must be flush and non-binding; screws must enter counterbores/nut traps without interference. Never force a screw to ream a hole. These records do not qualify full-machine strength, heat, fatigue, sealing, acoustics, optics, or wiring.

## Gate to formal parts

Print a corresponding formal part only when its trial passes. Large front frames, acoustic bodies, and rear covers still require representative print checks. Even all T01–T03 passes cannot create a manufacturing release: physical whole-machine assembly, heat-set repeatability, carrying/load, thermal cycling, fatigue, acoustic sealing, light leakage, display/cable strain relief, and complete low-voltage wiring still require acceptance. When one fails, stop that formal part, retain the specimen and slice, record location/conditions, then validate a correction with the smallest representative trial.

Geometry rebuild scripts rewrite candidate files in a working copy. This page neither requires nor recommends running them for manufacturing; use the preserved [CAD and trial files](https://github.com/aning0922/Transparent-Speaker/wiki/Hardware-Overview_EN) and physical records instead.

Before interface trials, calibrate insert fit if needed using the [eight baseline coupons](https://github.com/aning0922/Transparent-Speaker/wiki/Parts-Catalog_EN#baseline-insert-fit-coupons). T1–T8 coupons and T01–T03 interface plates have different purposes.
