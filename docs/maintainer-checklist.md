# Author handoff checklist

This checklist records what remains after the paper-based documentation update.

## Identity and publication

- [x] Replace the generic project title with the manuscript's DANCER title.
- [x] Record Morteza Aliyari and National Taiwan University from the repository owner.
- [ ] Confirm the complete author list, order, affiliations and contact email.
- [ ] Supply the final/public manuscript URL and verified citation metadata.
- [ ] Update the publication status when submission or acceptance is confirmed.
- [ ] Resolve the [specific draft discrepancies](results.md#items-to-reconcile-with-the-authors).

## Implementation and environment

- [ ] Supply the working training/evaluation repository and exact paper revision.
- [ ] Include ROS 2 nodes, PX4 parameters, Gazebo worlds/models and launch files.
- [ ] Include MATD3, obstacle encoder, separate scale branch, bearing controller and differentiable CBF–QP.
- [ ] Confirm vertical-action handling, observation layout, normalization and reward constants.
- [ ] Supply offline scale-branch training procedure and dependencies.
- [ ] Replace documentation configs with the actual loader format and complete resolved values.
- [ ] Pin tested OS, Python, learning backend, solver, ROS, PX4, Gazebo and DDS versions.
- [ ] Verify installation and a minimal simulation in a clean environment.

## Experiments and artifacts

- [ ] Supply checkpoints, hashes, training seeds and observation normalization state.
- [ ] Supply the frozen evaluation certificate, scene seeds and full obstacle layouts.
- [ ] Supply per-episode logs, step logs, filter/slack logs and current plotting scripts.
- [ ] Confirm 319-scene pairing, per-cell counts and exclusions.
- [ ] Resolve the 0.1 vs. 0.5 m/s legacy settling threshold.
- [ ] Regenerate Tables I–II and Figs. 4–6 from the current protocol.
- [ ] Confirm real-flight status; add Fig. 7, flight logs and video if completed.
- [ ] Document inference timing hardware and measurement protocol.

## Release

- [x] Add source-based method, protocol, figures and availability documentation.
- [ ] Add tested demo, training and evaluation commands.
- [ ] Select the software license and retain required third-party notices.
- [x] Add supplied concept animations, Gazebo screenshots and the full-length simulator video.
- [ ] Confirm final public-manuscript release rights and any external video hosting URL.
- [x] Rename the repository to Dancer-I-paper as requested.
- [ ] Confirm the intended repository visibility before public release.
