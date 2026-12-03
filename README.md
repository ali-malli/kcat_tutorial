# Machine Learning for Predicting Enzyme Kinetic Parameters from Protein Sequence and Substrate Information

This repository accompanies a computational protocol prepared for the *Methods in Molecular Biology* series. It provides a step-by-step Jupyter notebook for predicting enzyme turnover numbers using machine learning.

## Overview

The tutorial covers:

1. Preparation and cleaning of the CatPred kcat dataset.
2. Protein embedding generation using ESM-2.
3. Molecular representation using MACCS keys and MolT5.
4. Concatenation of the three representations into feature vectors.
5. Sequence clustering with MMseqs2 at 90% sequence identity, followed by approximately 80:10:10 training, validation and test partitioning by cluster.
6. Training and hyperparameter optimization of a multilayer perceptron (MLP) and an Extremely Randomized Trees (ExtraTrees) regressor.
7. Evaluation using RMSE, R², Pearson and Spearman correlations, and parity plots.
8. Model serialization and verification of reloaded predictions.

## Installation

Install Conda or Miniforge, then run the following commands in a terminal:

```bash
git clone https://github.com/ali-malli/kcat_tutorial.git
cd kcat_tutorial
conda env create -f environment.yml
conda activate mimb-kcat
python -m ipykernel install --user --name mimb-kcat --display-name "Python (MiMB kcat)"
jupyter lab
```

Open `Tutorial_v4.ipynb` and select the **Python (MiMB kcat)** kernel. Run the notebook from the repository directory.

The environment is intended for Linux and macOS systems supported by the listed Conda packages. If MMseqs2 is unavailable for your platform, remove it from the environment specification and install it separately following the the official instructions (https://github.com/soedinglab/MMseqs2). 

The clustering cell in the original notebook contains an HPC-specific PATH setting. Adjust that line before running the cell. On NVIDIA GPU systems, install a CUDA-compatible PyTorch build following the official instructions (https://pytorch.org/get-started/locally/) if CUDA is not detected.

### Using precomputed embeddings (without a GPU)

Run the data preparation and target distribution cells first. Replace the three embedding-generation code cells with the following cell, which preserves the sequence-length filter used in the full workflow:

```python
import numpy as np

df = df[df["sequence"].str.len() <= 1022].copy()
protein_embeddings = np.load("esm2_embeddings.npy", allow_pickle=True).item()
maccs_embeddings = np.load("maccs_embeddings.npy", allow_pickle=True).item()
molt5_embeddings = np.load("molt5_embeddings.npy", allow_pickle=True).item()
```

Continue with feature concatenation and the remaining cells. Use the same dataset and row order as the original tutorial. The cached embeddings are dictionaries keyed by protein sequence or reactant SMILES. 

To reuse the supplied cluster assignments, skip only the MMseqs2 subprocess call in the clustering cell, retaining the sequence ID mapping and partitioning code. The cluster assignments depend on the original unique-sequence ordering. Regenerate them if the dataset or filtering changes. The split uses random seed 42. 

## Repository files
Large files, including `X.npy`, `extratrees.pkl` and the four 600 dpi TIFF figures, are distributed through GitHub Release as supplementary material (https://github.com/ali-malli/kcat_tutorial/releases). Place `X.npy` in the repository root and `extratrees.pkl` in `models/` if using the downloaded artifacts. The notebook can also regenerate these files. Model weights and scalers must be used with the original feature order and matching software versions.

## Dataset attribution and citation

The kinetic dataset used in this tutorial originates from CatPred. We acknowledge the original authors as this tutorial uses the published dataset rather than introducing a new kinetic database.

Please cite the original CatPred publication when using the dataset:

> Boorla VS, Maranas CD (2025) CatPred: a comprehensive framework for deep learning in vitro enzyme kinetic parameters. *Nature Communications* 16:2072. https://doi.org/10.1038/s41467-025-57215-9

Original CatPred resources: https://github.com/maranasgroup/CatPred and https://github.com/maranasgroup/CatPred-DB

## Citing this tutorial

If you use this workflow, please cite the accompanying Methods in Molecular Biology chapter once published. Full bibliographic details will be added when available.
