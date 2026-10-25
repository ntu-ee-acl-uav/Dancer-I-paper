<div align="center">

# DANCER

### Dwell-Validated Arrival and Null-Space Collision Avoidance in Dense Environments via Reinforcement Learning for Bearing-Rigid UAV Formations

**Navigate clutter. Adapt the formation. Settle at the goal.**

[Method](#method) · [Results](#simulation-results) · [Reproduction](docs/reproduction.md) · [Release status](#release-status)

</div>

![Three UAVs in a static obstacle scene, with translation, scaling and yaw motions illustrated alongside the formation.](assets/formation-navigation.jpg)

*Problem illustration from the manuscript (Fig. 1): bearing-rigid formations can translate, change scale, and rotate while retaining their shape.*

DANCER is a reinforcement-learning framework for navigating a **three-UAV bearing-rigid formation through dense static obstacles**. A shared MATD3 policy selects collective translation, scale, and yaw commands. An analytic bearing controller regulates shape, and a distributed control barrier function quadratic program (CBF–QP) filters each vehicle's velocity. Arrival requires the team to remain near the goal at low speed, with bounded bearing error at certification.

**Project researcher:** Morteza Aliyari, doctoral student at National Taiwan University. The complete paper author list and author order await confirmation.

**Manuscript:** in preparation for submission to IEEE Robotics and Automation Letters (RA-L). The supplied manuscript is anonymous; a public paper URL and final citation are not yet available.

> **Release status:** this repository currently provides the method overview, manuscript figures, parameter records, and evaluation documentation. Research code, trained checkpoints, raw experiment logs, and a demonstration video have not been supplied. Training and evaluation are not runnable yet. Numerical results below are transcribed from the draft manuscript, not independently reproduced.

## Highlights

- **Collective motion with analytic shape regulation.** The learned policy acts on translation, uniform scale, and coordinated yaw; the bearing controller maintains formation shape.
- **Learning with the safety filter in the loop.** MATD3 critics use executed, filtered actions, and the actor update differentiates through the team average and QP layer.
- **Dwell-certified arrival.** Goal contact alone does not count as success: the centroid must stay close and slow for consecutive measured steps.
- **Obstacle-set encoding.** A shared encoder and masked mean/max pooling remove record-order dependence from the pooled obstacle representation. The separate scale branch still uses ordered records; the complete actor is not permutation-invariant.

## Method

![DANCER architecture showing shared actors, team averaging, translation-scale-yaw mapping, bearing control, per-UAV CBF-QPs and centralized MATD3 training.](assets/architecture.jpg)

*Execution and training architecture (manuscript Fig. 3). The shared policy runs at 4 Hz and the per-UAV safety filter at 20 Hz; critics and replay are used only during training. The diagram omits the separate scale branch; see the [method details](docs/method.md).*

1. **Observe:** each UAV receives its local formation state, goal information, the two obstacles nearest to the centroid, aggregate clearance, and recent safe-velocity commands.
2. **Propose and aggregate:** copies of the shared actor propose TSY commands; their mean defines the team command.
3. **Regulate and filter:** combine collective motion with bearing regulation, then filter each UAV's velocity through its own CBF–QP.
4. **Certify arrival:** count consecutive near-goal, low-speed measurements and check bearing error and failure status at certification.

The policy receives only two obstacle records, but the safety QPs use **all obstacles in the evaluated scenes**. The workspace boundary is handled by reward and termination, not by the QP. The manuscript's forward-invariance argument assumes zero slack, exact tracking, and continuous-time execution.

See [method details](docs/method.md) for observations, action semantics, safety assumptions, and the arrival test.

### Reaching the goal is not the same as settling

<p align="center">
  <img src="assets/arrival-modes.png" alt="Four arrival modes: overshoot, delayed braking, orbiting or dithering, and dwell-certified arrival." width="760">
</p>

*Conceptual arrival modes from manuscript Fig. 2; this is an explanatory schematic, not a measured trajectory comparison.*

The simulation certificate uses a **0.3 m goal radius**, **0.1 m/s centroid-speed threshold**, and **two consecutive measured steps**, followed by a bearing-error check of **0.25** and a no-failure check. Formation size recovery is evaluated separately using the **Held** metric; it is not part of the dwell certificate.

## Simulation results

**Draft manuscript, Table II.** The paper reports 319 held-out scenes, including 164 dense/extreme-dense scenes, evaluated in PX4 SITL with Gazebo Sim. These rounded proportions are retained as manuscript-reported values. The source draft contains unresolved figure/protocol discrepancies, and raw logs were not supplied; see [result provenance and open checks](docs/results.md) before using these values as validated benchmarks.

| Method | Certified success ↑ | Goal contact ↑ | Formation held ↑ | CBF activity ↓ | D/XD success ↑ | D/XD held ↑ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Att-MASAC (adapted baseline) | 0.64 | 0.81 | 0.48 | 0.27 | 0.55 | 0.35 |
| TSY-MADDPG | 0.74 | 0.89 | 0.71 | 0.21 | 0.73 | 0.62 |
| DANCER (T) | 0.91 | 0.92 | 0.37 | 0.18 | 0.87 | 0.27 |
| DANCER (T+S) | 0.95 | 0.97 | 0.95 | 0.16 | 0.95 | 0.93 |
| DANCER (T+S+Y) | **0.97** | **0.98** | **0.97** | **0.12** | **0.96** | **0.96** |

**T / S / Y:** translation / scale / yaw. **Held:** final size ratio in [0.90, 1.15]. **CBF activity:** fraction of steps with a per-UAV velocity correction greater than 0.1 m/s; the exact cross-UAV aggregation requires confirmation from the implementation. All methods use the same CBF–QP; Att-MASAC is adapted to that filter and to obstacle records.

Hardware results are not promoted here: the abstract describes planned flights, while Section V-E reports completed flights. That status needs to be reconciled by the authors.

## Release status

| Material | Available now |
| --- | --- |
| Method overview and conceptual figures | Yes |
| Manuscript parameter record and evaluation protocol | Yes; documentation only |
| Training, evaluation, ROS 2 nodes and simulator assets | Not yet supplied |
| Trained policies and normalization statistics | Not yet supplied |
| Frozen held-out scenes and per-episode logs | Not yet supplied |
| Demonstration video | Not yet supplied |
| Public manuscript and final citation | Not yet available |
| Software license | Awaiting authors' selection |

### Getting started

Clone the documentation and figures:

```bash
git clone https://github.com/ntu-ee-acl-uav/ICRA-paper.git
cd ICRA-paper
```

The manuscript specifies **Gazebo Sim 8, PX4 SITL in lockstep, ROS 2, and uXRCE-DDS**. Exact software versions and dependencies for a runnable release remain unconfirmed. See [installation status](docs/installation.md); the current `requirements.txt` does not install a research environment.

- [Method and implementation contract](docs/method.md)
- [Experiment parameters](configs/README.md)
- [Evaluation and reproduction protocol](docs/reproduction.md)
- [Result provenance and manuscript discrepancies](docs/results.md)
- [Author handoff checklist](docs/maintainer-checklist.md)

### Repository layout

| Path | Contents |
| --- | --- |
| [assets/](assets/README.md) | Author-supplied conceptual figures and their provenance |
| [configs/](configs/README.md) | Documented training/evaluation settings, not executable configs |
| [docs/](docs/method.md) | Method, installation, evaluation and release documentation |
| [src/](src/README.md) | Reserved for the authors' research implementation |
| [scripts/](scripts/README.md) | Expected experiment entry points; no executable experiments yet |
| [checkpoints/](checkpoints/README.md) | Checkpoint and normalization requirements |
| [data/](data/README.md) | Scene and log requirements |
| [results/](results/README.md) | Reporting and output conventions |

## Citation and contact

A verified BibTeX entry will be added with the complete author list and public manuscript metadata. The anonymous draft is not sufficient to construct a final citation.

For repository questions, [open an issue](https://github.com/ntu-ee-acl-uav/ICRA-paper/issues). A corresponding-author email has not been provided.

## License

No software license has been selected. Author-supplied figures remain subject to their original rights; inclusion here does not assign a new license. Code and third-party notices will be documented with the implementation release.
