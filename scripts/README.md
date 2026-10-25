# Experiment entry points

No executable experiment entry points have been supplied.

The implementation release needs tested commands for simulator startup, one-scene checkpoint evaluation, the frozen held-out suite, training, and result aggregation/plotting. Each command should accept explicit configuration and checkpoint paths, record seeds and provenance, and explain its outputs.

The supplied legacy make_figs.py is not installed here as a reproduction tool: it depends on missing local run logs and certificate data and uses an older settling threshold. See [the artifact mapping](../docs/reproduction.md#result-to-artifact-mapping).

Do not infer full experiment configurations from the documentation JSON files.
