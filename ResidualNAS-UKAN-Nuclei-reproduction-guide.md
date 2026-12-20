# ResidualNAS-UKAN-Nuclei reproduction guide

## Setup and dataset access

The analysis archive contains the scripts and coded result extracts used for the manuscript. Extract it and install NumPy, SciPy, and Matplotlib in a Python 3 environment. Obtain images and annotations from the [MoNuSAC2020 provider](https://monusac-2020.grand-challenge.org/Data/) under its access terms.

[U-KAN](https://github.com/CUHK-AIM-Group/U-KAN) was the starting point for the segmentation backbone. [NASLib](https://github.com/automl/NASLib) was an architecture-search reference.

## Training and evaluation

The matched GPU experiment used a patient-level split. The accompanying split summary reports counts per partition from the GPU manifest. The analysis archive documents the architecture, training settings, checkpoints by digest, and reported results. The GPU source snapshot was checked against commit `65d832fb9fdbeec36e807bd1d37cf87e1eb0281c`.

This release reproduces the analyses from result extracts. From the extracted archive, run:

```sh
python3 scripts/check_results.py
```

The public archive omits raw images and masks, original case identifiers, weights, and server-specific training files. Full GPU retraining requires the dataset, preprocessing, and the original training environment.
