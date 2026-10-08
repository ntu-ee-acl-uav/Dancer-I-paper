# Reproducing the paper

## Result-to-experiment mapping

Replace the example row with one row per released paper figure or table.

| Paper result | Entry point / exact command | Config | Training seeds | Checkpoint / data | Expected output |
| --- | --- | --- | --- | --- | --- |
| TODO: figure or table | TODO | TODO | TODO | TODO | TODO |

## Evaluation protocol

Document:
- Environment version, scenario definitions, initial-state distribution, and test split.
- Independent training runs and evaluation seeds; episodes per checkpoint.
- Whether evaluation uses deterministic actions, exploration noise, or stochastic sampling.
- Observation/reward normalization and which statistics are frozen at evaluation.
- Definitions and units of each metric; failure and truncated-episode handling.
- Aggregation across episodes versus independent training seeds.
- Error bars or confidence intervals and how they are computed.
- Checkpoint selection rule and baseline settings.

## Retraining

Record exact commands and complete hyperparameters for each method and baseline,
training budget in environment steps, hardware, elapsed time, and checkpoint frequency.
Explain any nondeterminism that remains even with fixed seeds.

## Run provenance

Save the Git commit, resolved configuration, training and evaluation seeds, package versions,
hardware details, checkpoint identifier, and raw per-episode metrics with each run.
Store generated outputs outside tracked source files.

## Reporting

Keep raw measurements and plotting commands so figures can be regenerated.
State which results are reproduced and any known differences from the paper.
No paper results have been reproduced by this scaffold.
