# Assembly and Validation

V25 is the public baseline and V26 is a physically unverified manufacturing candidate. Each stage below gives input, action, check, and stop condition. If a stop condition occurs, do not compensate by increasing torque, enlarging holes, or continuing to power the device. No physically verified torque value is published, so none should be inferred here.

## Assembly stage cards

| Stage | Inputs | Action | Record | Stop condition |
| --- | --- | --- | --- | --- |
| 0. Freeze version | [V25 manifest](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/models/v25_recessed/manifest.json), [V26 manifest](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/candidate_changed_manifest.json), accepted T01–T03 records | Confirm number, handedness, version, and print pose; V26 replaces only the 19 candidate prints | Number, filename, material batch, trial record | No physical T01/T02/T03 pass; uncertain handedness/number; warp, crack, or support residue |
| 1. Inserts and small hardware | Parts with their corresponding accepted trial; [fastener table](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/hardware/fasteners-v26.csv) | Heat-set using the trial-proven size, depth, and sequence; check threads after cooling | Insert size/depth, crack/spin, thread state | Crack, spin, distortion, rough thread, or forced screw |
| 2. Bays and front wall | Passed T01; 31/32/33 and hardware | Assemble base/front-wall, then fit lids in left-first/right-second service order | Flush interfaces, concentric holes, lid removal path | Binding, offset hole, or lids cannot follow service order |
| 3. Frame and rear service parts | Relevant T03 results; 37/39/41/43/44/45/47/48 | Install rails, crossrails, and rear frames; check access and functional faces | Beam holes/counterbores, rear-frame inserts, service space | Treating 97/99 crops as full-rail proof; forced tool/screw access |
| 4. Display/optics | 52/53, clamps, full eDP harness and panel documentation | Support panel with holders/clamps; retain natural cable bend and strain relief | Clean optical face, unloaded COF/eDP, no sharp cable contact | Clamping a bare panel, pinched/bent cable, or using candidate clearance as glass certification |
| 5. Acoustics and rear covers | Drivers, sealing material, 56/57/60/61 | Fit enclosures/covers and inspect seal continuity/service order | Seal path, initial buzz/rattle check, cover flatness | Seal break, cover interference, or declaring success without acoustic-leak test |
| 6. Low-voltage wiring/power | Explicit interfaces in [Wiring and BOM](https://github.com/aning0922/Transparent-Speaker/wiki/Wiring-and-BOM_EN); suitable insulation, fuse, strain relief | While unpowered, verify endpoints, polarity, continuity, and no short; then power by the low-voltage path | Polarity/current, fuse, wire gauge, connector rating, abnormal shutdown | Unknown endpoint/rating/insulation/return; odor, abnormal temperature, or current |

## Completed CAD checks and gaps

V26 nominal evidence records 124 entry/pilot clearances, 8,133 discrete rigid service positions, 30 STL checks, and 20 diagnostic slices; see [final checks](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/final_checks.json). It covers recorded geometry only, not continuous motion, tool force, flexible wiring, shrinkage, heat-set cracking, load, sealing, acoustics, temperature, or light leakage.

## Whole-machine acceptance worksheet

Before any “verified” claim, record version/sample, conditions, method, measurement, result, date, and operator. Empty or uncertain rows cannot pass.

| Item | Sample/version and conditions | Method/measurement | Result | Pass? | Date/operator |
| --- | --- | --- | --- | --- | --- |
| T01, T02, T03 and corresponding formal-part fit |  |  |  |  |  |
| Insert depth, anti-rotation, thread after service |  |  |  |  |  |
| Large front frame, acoustic body, rear-cover print/function surfaces |  |  |  |  |  |
| Load, carrying, thermal cycling, fatigue |  |  |  |  |  |
| Display/optic restraint, eDP bend, light leakage |  |  |  |  |  |
| Seal, acoustic leakage, noise, temperature rise |  |  |  |  |  |
| Low-voltage power, fuse, polarity, wire gauge, abnormal shutdown |  |  |  |  |  |

On any failure, stop the affected stage, retain failed specimens and slice/test conditions, record the location/version, then validate the correction on the smallest representative trial. Until all physical records pass, this remains a candidate, not a manufacturing release.

The [Validation Worksheet](https://github.com/aning0922/Transparent-Speaker/wiki/Validation-Worksheet_EN) is ready to copy. Return to [Hardware Overview](https://github.com/aning0922/Transparent-Speaker/wiki/Hardware-Overview_EN) · [Manufacturing](https://github.com/aning0922/Transparent-Speaker/wiki/Manufacturing_EN) · [Wiring and BOM](https://github.com/aning0922/Transparent-Speaker/wiki/Wiring-and-BOM_EN)
