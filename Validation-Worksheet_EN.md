# Validation Worksheet

Copy this page into an issue, lab record, or local file, then fill it from physical measurements. Every field must be factual: blank, estimated, unmeasured, or uncertain is not a pass. **Do not fabricate pass results, torque values, temperatures, times, or dimensions.** This worksheet does not replace professional electrical, structural, thermal, or acoustic assessment.

## Record metadata

| Item | Value |
| --- | --- |
| Date / operator |  |
| Hardware revision and part file |  |
| Printer, nozzle, slicer version/configuration |  |
| Material, colour, batch, drying condition |  |
| Environment / pre-test state |  |
| Location of photos, video, and raw measurements |  |

## T01 / T02 / T03 trials

| Trial | File and sample | First-layer/support observation | Hole/insert size, target and measured depth | Cooled thread / anti-rotation | Fit, service sequence, measurement | Pass / fail / unmeasured | Next action |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T01 | [91/92](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_p04_flat_base_candidate_20261010/trial_only/T01_91_92_joint_trial.3mf) |  |  |  |  |  |  |
| T02-93 | [T02](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/trial_only/T02_entries_and_lids.3mf) / 93 |  |  |  |  |  |  |
| T02-94/95 | same / 94, 95 |  |  | n/a or measured | flush faces, left-first/right-second removal |  |  |
| T03-96 | [T03](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/trial_only/T03_support_interfaces.3mf) / 96 |  |  |  | do not clamp a bare panel |  |  |
| T03-97 | same / 97 |  |  |  | not proof of full-beam load |  |  |
| T03-98 | same / 98 |  |  |  | foot/nut-trap size |  |  |
| T03-99 | same / 99 |  |  |  | angled hole; not proof of full-rail first layer |  |  |

93 lacks the complete clamp stack, so M3×8 may only be shallow-thread checked. 96 must not apply clamping force to a bare panel. 97 cannot establish full-beam load. 99's cropped pose cannot be extrapolated to a full rail.

## Formal part and whole-machine acceptance

| Acceptance item | Sample/revision and conditions | Method and instrument | Raw measurement / unit | Result | Pass / fail / unmeasured | Evidence location |
| --- | --- | --- | --- | --- | --- |
| Formal-part fit and service |  |  |  |  |  |  |
| Insert depth, anti-rotation, thread after repeated service |  |  |  |  |  |  |
| Large front frame, acoustic body, rear-cover print/function surfaces |  |  |  |  |  |  |
| Load, carrying, thermal cycling, fatigue |  |  |  |  |  |  |
| Display/optic restraint, eDP bend, light leakage |  |  |  |  |  |  |
| Seal, acoustic leakage, vibration/rattle, temperature rise |  |  |  |  |  |  |
| Low-voltage supply, fuse, polarity, wire gauge, abnormal shutdown |  |  |  |  |  |  |

## Disposition

| Decision | Record |
| --- | --- |
| Stage permitted to continue |  |
| Stop condition and affected parts |  |
| Location of failed part/slice |  |
| Smallest representative retest plan |  |
| Reviewer / date |  |

See [Manufacturing](https://github.com/aning0922/Transparent-Speaker/wiki/Manufacturing_EN), [Assembly and Validation](https://github.com/aning0922/Transparent-Speaker/wiki/Assembly-and-Validation_EN), and [Wiring and BOM](https://github.com/aning0922/Transparent-Speaker/wiki/Wiring-and-BOM_EN).
