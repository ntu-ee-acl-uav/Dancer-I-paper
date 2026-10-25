# Evaluation and reproduction protocol

**Status:** protocol extracted from the manuscript, not a completed reproduction. Code, checkpoints, scene seeds, the frozen evaluation certificate, and raw logs are missing.

## Simulation setup

| Setting | Manuscript value |
| --- | --- |
| Vehicles | 3 x500 quadrotors, altitude held |
| Stack | Gazebo Sim 8 + PX4 SITL lockstep + ROS 2 + uXRCE-DDS |
| Workspace | 60 × 60 m |
| Policy period / QP rate | 0.25 s / 20 Hz |
| Episode limit | 480 policy steps (120 s) |
| Fixed goal | (23, 0) m |
| Random goals | Range 20–24 m; angle ±60 degrees |
| Obstacle counts | 2, 5, 10, 12 |
| Obstacle radius | 0.3 m |
| Tier spacing floors | S: 6 m; M: 4 m; D: 2 m; XD: 1 m |
| Training budget | 1.5 million environment steps per compared method |
| Training scenes | All tiers; 40% sparse |
| Evaluation | Exploration noise disabled; scene seeds disjoint from training |

The draft states the spacing floors correspond to 3, 2, 1 and 0.5 formation footprints. It separately gives an initial formation radius of 1.85 m. Obtain the exact footprint/spacing definition from the authors before generating substitute scenes.

## Paired evaluation

The paper describes ten held-out cells, with fixed and random goals (RG prefix), pooling to 319 scenes:

| Tier | Scenes reported |
| --- | ---: |
| Sparse (S) | 89 |
| Medium (M) | 66 |
| Dense (D) | 100 |
| Extreme dense (XD) | 64 |

D/XD totals 164. Each held-out scene is evaluated once per method in the same simulator session, with method order rotated across scenes. These scene totals are **not independent training-seed counts**. Training seeds, checkpoint selection and the exact frozen scene list are unavailable.

The supplied older plotting script lists S2, S5, M5, D5, D10, XD10, XD12, RG-S2, RG-M5 and RG-D10. Treat this as a legacy list requiring confirmation against the current five-method evaluation.

## Compared methods

| Method | Definition in the manuscript |
| --- | --- |
| Att-MASAC | Attention-based multi-agent SAC, individual planar velocity commands, neighbor-distance reward; original model-predictive filter replaced by the shared CBF–QP and lidar input replaced by obstacle records |
| TSY-MADDPG | Prior TSY framework with MADDPG actors, centralized critic, bearing control and differentiable CBF–QP; scalar clearance observation and no braking/holding reward |
| DANCER (T) | Scale and learned yaw channels disabled |
| DANCER (T+S) | Learned yaw channel disabled |
| DANCER (T+S+Y) | Full method |

All methods share the simulation stack, training scene distribution, CBF–QP, evaluation protocol and 1.5 million-step budget. Their policy architectures, observations, actions and rewards differ. Analytic heading feedback remains active in both DANCER ablations.

## Metrics

| Metric | Definition |
| --- | --- |
| Certified success | Dwell counter >= 2 with distance <= 0.3 m and centroid speed <= 0.1 m/s at consecutive measurements; bearing error <= 0.25 and no failure at certification |
| Contact goal | Centroid enters the goal disk at any speed |
| Held | Final formation size ratio within [0.90, 1.15], scored separately from success |
| CBF activity | Fraction of steps with a UAV-command correction > 0.1 m/s; verify cross-UAV aggregation and sampling rate |
| Certification time | Time to the first passing certificate; report conditioning and treatment of failures |
| Peak size ratio | Maximum formation size relative to its initial value during an episode |
| Clearance | Minimum physical body-to-obstacle gap including the specified body radius and margin |
| Workspace exit / collision | Failure categories; exact detector and termination precedence still required |

Figure 4 specifies 95% Wilson intervals for proportions. Regenerate those intervals from integer counts, not reconstructed counts from rounded proportions. Publish per-cell denominators and exclusions before claiming fully paired results: Section V-D uses 34 episodes for T and 35 for the other variants in XD12.

## Result-to-artifact mapping

| Paper item | Available evidence | Required to reproduce |
| --- | --- | --- |
| Fig. 1: task and collective motions | Conceptual source figure in assets | No experiment; author illustration |
| Fig. 2: arrival modes | Conceptual source figure in assets | No experiment; explanatory schematic |
| Fig. 3: architecture | Source figure and method summary | Implementation needed to verify runtime behavior |
| Table I: parameters | Documentation records in configs | Full resolved configs and missing constants |
| Table II: comparison | Values transcribed in README and docs/results.md | Five-method checkpoints, frozen scenes, raw episode logs and aggregation code |
| Fig. 4: density comparison | Draft figure explicitly marked "placeholder values" | Verified integer per-tier counts |
| Fig. 5: settling | Draft plot and conflicting labels/caption | Current trace, certificate log and correct method identity |
| Fig. 6: recovery | Draft plot; counts/activity inconsistencies | Matched scene IDs, per-UAV commands, scale/yaw traces and exclusions |
| Fig. 7 / Sec. V-E: hardware | Referenced figure absent from supplied PDF | Confirmed hardware status, real-flight logs and video |

## Release and rerun procedure

Once the missing artifacts arrive:

1. Pin the source revision, full environment and simulator parameters.
2. Load a verified checkpoint together with its observation normalization state.
3. Run the frozen held-out scenes with exploration disabled, preserving pairing and recording exclusions.
4. Save per-episode and per-step logs with units, failure reasons, scene IDs and checkpoint IDs.
5. Compute metrics from raw measurements using the same certificate and aggregation rules.
6. Compare regenerated tables/figures with the manuscript and report discrepancies.
7. Retrain separately with the authors' seeds, selection rule and full reward/optimizer configuration.

No training or evaluation commands are invented here. The supplied plotting script depends on absent private logs and an absent certificate JSON and uses older thresholds; it is not installed as a working reproduction entry point.
