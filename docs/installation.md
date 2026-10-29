# Installation and availability

The repository currently contains documentation, figures and demonstration media. It has no training/evaluation entry point, ROS 2 packages, simulator worlds, or model weights. Installing the placeholder requirements file will not produce a runnable DANCER environment.

## Stack stated in the manuscript

| Component | Paper specification | Still needed for a reproducible installation |
| --- | --- | --- |
| Simulator | Gazebo Sim 8 | Patch version, worlds, models and plugins |
| Flight controller | PX4 SITL, lockstep, x500 | PX4 commit, firmware parameters and launch commands |
| Middleware | ROS 2 and uXRCE-DDS | ROS distribution, message definitions and DDS agent/client versions |
| Policy / filter rates | 4 Hz / 20 Hz | Timing and synchronization configuration |
| Learning algorithm | MATD3 with differentiable CBF–QP | Framework, solver and package versions |
| OS / Python / tensor backend | Not specified | Tested versions and installation steps |
| Compute / CUDA | Not specified | Training machine, GPU requirements and CPU support |

## Available now

```bash
git clone https://github.com/ntu-ee-acl-uav/Dancer-I-paper.git
cd Dancer-I-paper
```

Read the [method](method.md), [parameter records](../configs/README.md), and [evaluation protocol](reproduction.md).

## Completing the executable release

Import the authors' working code with its existing layout. Pin the tested environment, document simulator startup and shutdown, then verify a minimal three-UAV scene in a clean environment. Add exact commands for checkpoint evaluation and training only after those commands run successfully.

The hardware section mentions PX4, Raspberry Pi 5 and UWB positioning, but its experiment status conflicts with the abstract. These mentions are not a tested deployment recipe.
