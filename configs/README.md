# Manuscript parameter records

The JSON files in this directory are **documentation only**. They are not accepted by an implemented training or evaluation loader.

- [train.example.json](train.example.json): known training, network and control settings from Table I and Section IV.
- [eval.example.json](eval.example.json): known held-out evaluation and metric settings from Section V.

Values are transcribed from the supplied draft. Null means unavailable, not a default. No training or evaluation seeds are invented. The records are deliberately incomplete where the draft omits constants, definitions or software versions.

The documented gate interval [0.8, 1.0] limits further learned scale commands; it does not hard-constrain the realized size. The Held interval [0.90, 1.15] is a separate evaluation metric.

Replace these records with the authors' real configuration format when the implementation arrives, preserving the provenance and resolving the checks in [docs/results.md](../docs/results.md).
