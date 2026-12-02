# Forensic Audio Authentication

Research project exploring **audio spoofing detection** with an audio-processing notebook and a CNN–LSTM modeling notebook.

> **Status:** Research/notebook project. This repository does not currently provide a tested command-line training or inference interface. Do not use its predictions as forensic proof of authenticity.

## Repository contents

| Path | Purpose |
| --- | --- |
| `ASVspoof2019_LA_Processing.ipynb` | Audio dataset exploration and preprocessing |
| `Forensic_CNN_LSTM.ipynb` | CNN–LSTM modeling and evaluation experiments |
| `plots/evaluation_plots.png` | Saved evaluation visualizations |
| `models/best_model.pth` | Saved PyTorch model artifact |

## Getting started

1. Clone the repository and create a Python virtual environment.
2. Open the two notebooks in Jupyter or VS Code, starting with the preprocessing notebook.
3. Install the packages referenced in notebook imports. A verified, pinned environment file is not yet provided.
4. Obtain any necessary audio data from the original, authorized dataset source. Raw recordings are excluded by `.gitignore`.
5. Adjust notebook data paths for your own machine and run the cells in order.

**Reproducibility note:** The saved model weights may require the exact architecture and package versions used during training. They are not a standalone inference API.

## Evaluation and limitations

See the modeling notebook and `plots/evaluation_plots.png` for the available experimental outputs. A consolidated metric table, train/test protocol, dataset license, and fully reproducible training command have **not yet been independently verified**; this README therefore does not claim specific accuracy or error rates.

Audio deepfake detection is sensitive to recording conditions, codec effects, dataset shifts, and unseen spoofing approaches. Results on a benchmark should not be interpreted as general-purpose authentication performance.

## Next steps

- Record dataset provenance, split methodology, class balance, and evaluation metrics (including EER, if computed).
- Pin Python/PyTorch/audio dependencies and random seeds.
- Add a reproducible training/evaluation entrypoint and a small, permission-safe sample.
- Document intended use and out-of-distribution limitations.
