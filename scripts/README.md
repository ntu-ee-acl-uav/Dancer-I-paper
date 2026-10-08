# Entry points

Add the real training, evaluation, and plotting scripts after importing the implementation.
Each script should expose help, accept explicit configuration and seed inputs, and document
its outputs. Do not present a stub as a working experiment.

Suggested roles (names may change):
- train.py: train one seed and save configuration, logs, and checkpoints.
- evaluate.py: evaluate a checkpoint with the documented episode protocol.
- plot_results.py: aggregate results and regenerate a specified paper figure.
