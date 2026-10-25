# Research implementation

The authors' research code has not been supplied. This directory currently contains no runnable controller, agent or environment.

The manuscript describes:

- Shared MATD3 actor with masked obstacle pooling and a separate scale branch.
- Twin centralized critics trained on CBF-filtered actions.
- Analytic bearing and heading regulation.
- Mean aggregation and translation–scale–yaw mapping.
- Per-UAV differentiable CBF–QP.
- ROS 2 integration with PX4 SITL and Gazebo Sim.
- Dwell certification, reward computation, logging and evaluation.

Import the working code with its existing package layout. Use the [method contract](../docs/method.md) and [handoff checklist](../docs/maintainer-checklist.md) to reconcile it with the paper.
