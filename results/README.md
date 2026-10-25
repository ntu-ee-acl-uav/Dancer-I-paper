# Experiment outputs

No new experiments have been executed in this repository. The [manuscript comparison table](../docs/results.md) is a transcription, not an output of released code.

When the implementation is supplied, retain at least the following per-episode information:

- Method/variant, source commit, checkpoint hash, training seed, evaluation seed and scene ID.
- Tier, obstacle count, goal, initial state, exclusion reason and valid-pair membership.
- Certified success, contact goal, final size ratio, Held, termination reason and elapsed time.
- Minimum clearance, peak size ratio, maximum bearing error and CBF activity.
- Per-step nominal/safe velocities, scale/yaw commands, slacks and dwell counter for trace reconstruction.

The list is a reporting contract, not a claim that these fields already exist in an author's log schema. Document units, sampling rate, cross-UAV aggregation and handling of failed/excluded runs before computing summaries.

Generated output files are ignored by Git; share immutable logs with checksums through the chosen data/release destination.
