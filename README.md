# DANCER

**Dwell-Validated Arrival and Null-Space Collision Avoidance in Dense Environments via Reinforcement Learning for Bearing-Rigid UAV Formations**

DANCER navigates a **three-UAV bearing-rigid formation through dense static obstacles**. A shared MATD3 policy commands collective translation, scale and yaw; an analytic bearing controller regulates formation shape, and per-UAV CBF–QPs filter velocity commands. The team must reach the goal **and settle**, rather than simply pass through it.

<p align="center">
  <a href="assets/media/gazebo-simulation.mp4?raw=true"><img src="assets/media/gazebo-preview.gif" width="48%" alt="Gazebo simulation preview: three UAVs with colored lidar ray visualizations in a forest scene"></a>
  <a href="assets/media/practical-motivation.mp4?raw=true"><img src="assets/media/practical-motivation.gif" width="48%" alt="Concept animation: reaching a communication hotspot versus braking, settling and holding"></a>
  <br>
  <a href="assets/media/formation-safety.mp4?raw=true"><img src="assets/media/formation-safety.gif" width="48%" alt="Concept animation: local safety corrections can deform a formation; collective adaptation helps recover it"></a>
  <a href="assets/media/settled-arrival.mp4?raw=true"><img src="assets/media/settled-arrival.gif" width="48%" alt="Concept animation: goal contact versus settled arrival"></a>
</p>

*Top left: Gazebo recording. Top right: practical motivation. Bottom left: formation safety. Bottom right: terminal settling. The three diagrams are conceptual animations.*

**Video:** [Download full-length Gazebo simulation (MP4, 69.6 s)](assets/media/gazebo-simulation.mp4?raw=true) · [Media gallery and source details](docs/media.md)  
**Documentation:** [Method](docs/method.md) · [Evaluation](docs/reproduction.md) · [Parameters](configs/README.md)

**Update — 2026-10-29:** added the author's concept animations, Gazebo screenshots and simulation recording.  
**Code release:** research code and trained checkpoints are not available yet. This repository currently provides demonstrations and paper documentation.

## 1. Related Paper

**DANCER: Dwell-Validated Arrival and Null-Space Collision Avoidance in Dense Environments via Reinforcement Learning for Bearing-Rigid UAV Formations**

**Project researcher:** Morteza Aliyari, doctoral student at National Taiwan University.  
**Status:** manuscript in preparation for submission to IEEE Robotics and Automation Letters (RA-L).

The complete author list, public paper link and final citation will be added when confirmed.

## 2. What the Animations Show

- **Practical motivation — arrive ready to serve.** A UAV formation serving a communication hotspot needs to slow down and recover its geometry before service begins. Crossing the target region alone does not establish a stable operating configuration.
- **Formation safety — adapt together.** Individual obstacle-avoidance corrections can stretch or deform the team. Collective scaling and yaw let the formation adjust its footprint, while bearing feedback regulates its shape.
- **Settled arrival — brake and stay.** DANCER checks sustained proximity and low centroid speed, with bounded bearing error at certification. This distinguishes a settled arrival from overshoot or a brief goal crossing.

The simulation certificate uses a **0.3 m goal radius**, a **0.1 m/s centroid-speed threshold**, and **two consecutive measured steps**, with bearing error ≤ **0.25** and no failure at certification. Formation-size recovery is measured separately by **Held**, not included in the dwell counter.

## 3. Gazebo Simulation

The author-provided recording shows three quadrotors in a wooded Gazebo environment with colored lidar-ray overlays. The still images show the scene from different viewpoints and with different sensor visualizations.

<p align="center">
  <img src="assets/media/gazebo-lidar-view.jpg" width="48%" alt="Oblique Gazebo view showing a blue lidar-ray overlay and nearby UAV markers">
  <img src="assets/media/gazebo-three-lidars.jpg" width="48%" alt="Gazebo scene with red, green and blue lidar-ray overlays">
</p>

*Sensor views: an individual ray overlay (left) and the three colored overlays together (right).*

<p align="center">
  <img src="assets/media/gazebo-overhead.jpg" width="48%" alt="Overhead Gazebo view of the UAV team among trees">
  <img src="assets/media/gazebo-formation.jpg" width="300" alt="Three quadrotors visible in the wooded Gazebo scene without ray overlays">
</p>

*Scene views: overhead obstacle context (left) and the three vehicles without the ray overlays (right).*

[**Download the complete simulation recording →**](assets/media/gazebo-simulation.mp4?raw=true)

The looping preview uses seconds **50–60**, at the original playback speed with fewer frames. The full MP4 retains the entire **69.6-second** recording. These are qualitative simulator demonstrations; no experiment IDs or logs were supplied to associate them with the benchmark table. Lidar visualization does not establish that raw scans are policy inputs—the manuscript describes a policy using obstacle records.

## 4. Method Overview

![DANCER execution and training architecture, showing shared actors, team averaging, bearing regulation and per-UAV CBF-QPs.](assets/architecture.jpg)

1. **Observe and encode:** combine formation/goal state, recent safe velocities, and a pooled representation of the two nearest obstacle records.
2. **Coordinate:** average the shared actors' translation–scale–yaw proposals into one team command.
3. **Regulate and filter:** add bearing feedback, then apply a CBF–QP to each UAV's translational command.
4. **Brake and certify:** encourage near-goal braking and certify sustained, low-speed arrival.

The policy runs at **4 Hz**, and the safety filters at **20 Hz**. The QPs use all obstacles in the evaluated scenes. The separate scale branch still reads ordered records, so pooling invariance does not apply to the complete actor. The architecture illustration omits that branch; see the [method details and safety assumptions](docs/method.md).

<details>
<summary><b>Task illustration and arrival modes from the manuscript</b></summary>

![Bearing-rigid formation and its collective translation, scale and yaw motions.](assets/formation-navigation.jpg)

![Conceptual arrival modes: overshoot, delayed braking, orbiting or dithering, and dwell-certified arrival.](assets/arrival-modes.png)

</details>

## 5. Simulation Results

The draft reports **319 held-out scenes**, including **164 dense/extreme-dense scenes**. The values below are transcribed from Table II, not recomputed from the new videos. See [provenance and manuscript checks](docs/results.md) for unresolved draft discrepancies.

| Method | Certified success ↑ | Goal contact ↑ | Formation held ↑ | CBF activity ↓ | D/XD success ↑ | D/XD held ↑ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Att-MASAC (adapted baseline) | 0.64 | 0.81 | 0.48 | 0.27 | 0.55 | 0.35 |
| TSY-MADDPG | 0.74 | 0.89 | 0.71 | 0.21 | 0.73 | 0.62 |
| DANCER (T) | 0.91 | 0.92 | 0.37 | 0.18 | 0.87 | 0.27 |
| DANCER (T+S) | 0.95 | 0.97 | 0.95 | 0.16 | 0.95 | 0.93 |
| DANCER (T+S+Y) | **0.97** | **0.98** | **0.97** | **0.12** | **0.96** | **0.96** |

**T / S / Y:** translation / scale / yaw. **Held:** final size ratio in [0.90, 1.15]. **CBF activity:** proportion of steps with velocity correction > 0.1 m/s; cross-UAV aggregation still needs confirmation. All methods use the same CBF–QP. Att-MASAC is adapted to that safety layer and obstacle-record inputs.

## 6. Getting Started and Code Availability

Clone the demonstrations and documentation:

```bash
git clone https://github.com/ntu-ee-acl-uav/Dancer-I-paper.git
cd Dancer-I-paper
```

The manuscript specifies **Gazebo Sim 8, PX4 SITL in lockstep, ROS 2 and uXRCE-DDS**. Training/evaluation scripts, simulator worlds, dependencies and checkpoints have not been released, so there is no runnable installation command yet.

| Resource | Status |
| --- | --- |
| Concept animations, Gazebo screenshots and video | Available in [assets/media/](assets/media/) |
| Method and experiment documentation | Available in [docs/](docs/method.md) |
| Parameter records | Available in [configs/](configs/README.md); documentation only |
| Research code, simulator worlds and trained models | Pending |
| Frozen evaluation scenes and raw logs | Pending |
| Public paper, final citation and software license | Pending |

For the implementation release, see [installation requirements](docs/installation.md), [reproduction protocol](docs/reproduction.md) and the [author handoff checklist](docs/maintainer-checklist.md).

## 7. Citation and Contact

A verified BibTeX entry will be added with the complete author list and public manuscript metadata.

For repository questions, [open an issue](https://github.com/ntu-ee-acl-uav/Dancer-I-paper/issues). A corresponding-author email has not been provided.

## License

No software license has been selected. Figures and demonstration media retain their original rights; inclusion here does not assign a new license.
