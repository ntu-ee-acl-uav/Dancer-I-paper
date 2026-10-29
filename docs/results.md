# Results and source provenance

## Source snapshot

The documentation was prepared from the supplied anonymous manuscript, titled **DANCER: Dwell-Validated Arrival and Null-Space Collision Avoidance in Dense Environments via Reinforcement Learning for Bearing-Rigid UAV Formations**, and its accompanying figure directory.

- Source filename: RA_L_DenseStaticEnv.pdf
- SHA-256: aedfa113f6518c7ff5a0495ed1c6892a6965b11052a8c99be7fddaa2023866fa
- Documentation extraction date: 2026-10-26
- Public manuscript URL: not supplied
- Researcher identity supplied by the repository owner: Morteza Aliyari, doctoral student at National Taiwan University
- Complete author list, order, affiliations and corresponding-author address: unconfirmed
- Raw logs, model checkpoints and supplement: not supplied

The source PDF is a working draft with colored edits. It is not bundled as a final public paper. The repository was renamed to Dancer-I-paper on 2026-10-29. Its content describes the RA-L manuscript.

## Table II transcription

These are rounded manuscript values, not measurements produced by this repository.

| Method | All: certified | All: contact | All: held | All: CBF | D/XD: certified | D/XD: held |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Att-MASAC | 0.64 | 0.81 | 0.48 | 0.27 | 0.55 | 0.35 |
| TSY-MADDPG | 0.74 | 0.89 | 0.71 | 0.21 | 0.73 | 0.62 |
| T | 0.91 | 0.92 | 0.37 | 0.18 | 0.87 | 0.27 |
| T+S | 0.95 | 0.97 | 0.95 | 0.16 | 0.95 | 0.93 |
| T+S+Y | 0.97 | 0.98 | 0.97 | 0.12 | 0.96 | 0.96 |

Sample sizes stated in Table II: all cells 319; D/XD cells 164. The draft reports no collisions under the shared CBF–QP, but no logs have been supplied to verify that statement.

## Items to reconcile with the authors

| Location | Observed discrepancy or missing evidence | Required resolution |
| --- | --- | --- |
| Abstract vs. V-E and conclusion | Abstract calls real-world experiments planned; V-E reports five successful flights and timing/accuracy values | Confirm which flights are completed and provide evidence before promoting hardware claims |
| Fig. 4 | Figure explicitly says "placeholder values" | Replace with plot generated from frozen per-tier integer counts |
| Fig. 5 caption vs. inset | Caption calls the orbit TSY-MADDPG; inset says "T+S orbit; cf. TSY-MADDPG" | Identify the method and source episode correctly |
| Fig. 6 vs. V-D | Plot labels TSY filter activity 34%; prose says 30% | Recompute from the matched logs with one aggregation rule |
| V-D vs. paired protocol | XD12 outcomes use 26/34 for T, 33/35 for T+S and 34/35 for TSY | Document exclusions and matched-scene denominators |
| Fig. 6 caption | Caption mentions panel (c), but the supplied figure shows (a) and (b) | Supply the missing panel or update the caption |
| V-E | Refers to Fig. 7, absent from supplied manuscript | Supply the hardware figure and underlying recordings |
| Introduction vs. Eqs. (12)–(13) | Prose mentions localization error; the explicit certificate checks distance, centroid speed and bearing error | Confirm whether a localization threshold is intended |
| Table I vs. V-A | Spacing normalization uses an unspecified footprint convention alongside an initial radius of 1.85 m | Define footprint and obstacle-spacing semantics |
| Table I vs. method equations | Reward/normalization/actor-loss constants and offline scale-branch training details are incomplete | Supply resolved configs and supplement |
| Legacy make_figs.py | Uses 0.5 m/s settling threshold, T/T+S comparisons, a missing certificate JSON and local run paths | Obtain the current plotting pipeline; do not apply it to the 0.1 m/s five-method protocol |
| V experiments opening | Claims code/logs/video are available at an anonymized placeholder URL | Replace with the actual release URL once artifacts exist |

The original result figures remain outside the repository's presentation assets. Conceptual manuscript figures 1–3 are retained; the homepage also includes the separately supplied demonstration media. No placeholder values were silently turned into a new result chart.

## Presentation references

The repository structure was informed by [HKU-MARS FAST-LIVO2](https://github.com/hku-mars/FAST-LIVO2) (method illustration, related paper, environment and examples) and [UZH-RPG CL-Buffer](https://github.com/uzh-rpg/cl_initial_buffer) (clear paper identity, scope of released code and usage). The 2026-10-29 media update follows the visual-gallery and numbered-section presentation of [ZJU-FAST-Lab EGO-Planner](https://github.com/ZJU-FAST-Lab/ego-planner). Their implementations and experimental claims were not copied into DANCER.

## Demonstration update — 2026-10-29

Three concept animations, four Gazebo screenshots and a simulator video have since been supplied. See [media provenance](media.md). These qualitative materials do not resolve the raw-log, placeholder-result or hardware-status checks above.
