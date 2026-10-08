# ICRA-paper

Python reinforcement learning research repository.

> **Status: repository scaffold.** The paper metadata, research implementation, dependencies, and experimental results have not been added yet. This repository does not currently train or evaluate an RL agent.

## Paper

| Field | Details |
| --- | --- |
| Title | TODO: full paper title |
| Authors | TODO: author list and affiliations |
| Venue / status | TODO: confirm venue, year, and submission or publication status |
| Paper link | TODO: add an author-approved public URL |
| Contact | TODO: maintainer or corresponding author |

## Overview

TODO: describe the research problem, proposed method, and main contributions.
Add an author-provided method figure under `assets/` and link it here.

## Repository layout

| Path | Purpose |
| --- | --- |
| `src/` | Research implementation: agents, environments, models, and utilities |
| `scripts/` | Training, evaluation, and plotting entry points |
| `configs/` | Experiment settings; example files are documentation only |
| `docs/installation.md` | Environment and installation instructions |
| `docs/reproduction.md` | Mapping from paper results to reproducible experiments |
| `docs/maintainer-checklist.md` | Information to collect from the paper authors |
| `assets/` | Small README figures |
| `data/` | Data download and preparation instructions |
| `checkpoints/` | Model download and checkpoint metadata |
| `results/` | Result format and reporting conventions |

Keep an existing working codebase's layout when importing it; adapt this scaffold rather than moving code unnecessarily.

## Installation

Clone the repository:

```bash
git clone https://github.com/ntu-ee-acl-uav/ICRA-paper.git
cd ICRA-paper
```

See [installation instructions](docs/installation.md). Python, simulator, RL framework, and CUDA versions are **not yet confirmed**. `requirements.txt` is a placeholder and does not define a working research environment.

## Training and evaluation

Training and evaluation entry points have not been added. After importing the implementation, document:
- A minimal runnable demo with its expected output.
- The exact training command, config, seeds, and estimated resource cost.
- The checkpoint download instructions and exact evaluation command.
- Any required observation normalization statistics or environment assets.

See [script conventions](scripts/README.md) and [example configuration notes](configs/README.md).

## Reproducing paper results

See the [reproduction guide](docs/reproduction.md). Report results across the actual training seeds used in the paper, and document evaluation seeds, episode counts, metrics, and aggregation rules. Distinguish evaluation of released checkpoints from retraining.

## Data and pretrained models

See [data instructions](data/README.md) and [checkpoint instructions](checkpoints/README.md). Download links are pending; datasets, weights, and generated runs are excluded from Git by default.

## Citation

TODO: add the verified BibTeX entry once the paper metadata and public citation are available.

## License

A license has not been selected. The authors must confirm the license and third-party obligations before release.
