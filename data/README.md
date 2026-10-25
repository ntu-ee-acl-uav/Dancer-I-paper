# Scenes and experiment logs

No external training dataset, frozen scene certificate or raw run logs have been supplied. The paper describes procedurally configured static obstacle scenes.

To reproduce evaluation, release the exact held-out scene IDs and seeds, obstacle centers/radii, initial UAV poses/headings, goals, density labels, method order and exclusion records. Training and evaluation seeds must be disjoint.

Also provide the current per-episode, step and CBF/slack logs needed to reconstruct the reported metrics and plots. The legacy figure script references absent step_log.csv, cbf_shadow_log.csv and v19_table_certificate.json inputs; those older inputs alone would not establish the current five-method results.

The 319-scene and 164 D/XD counts are manuscript claims, not a dataset included here. See [evaluation protocol](../docs/reproduction.md).
