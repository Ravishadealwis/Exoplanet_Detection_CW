# Evolution of AI-Based Exoplanet Detection

### CM4604 — Research Trends Coursework

**Project:** Evolution of AI-Based Exoplanet Detection: From Traditional Statistical Methods to Machine Learning and Deep Learning

## Project Overview

This project investigates the evolution of exoplanet detection techniques, focusing on traditional statistical transit detection and modern deep learning approaches.

The practical implementation uses NASA Kepler light-curve data obtained from the Mikulski Archive for Space Telescopes (MAST).

Two approaches are investigated:

1. **Box-fitting Least Squares (BLS):** Detecting periodic transit signals and estimating their characteristics.
2. **Transformer-based Deep Learning:** Classifying exoplanet transit candidates using labelled light-curve data.

The project aims to evaluate the capabilities, limitations and computational requirements of these approaches while examining the technological progression of exoplanet detection.

## Team Responsibilities

| Member | Notebook | Responsibility |
|---|---|---|
| Januki | `01_preprocessing.ipynb` | Data cleaning, preprocessing and normalisation |
| Sasmitha | `02_bls_detection.ipynb` | BLS implementation and transit detection |
| Oshini | `03_transformer.ipynb` | Transformer architecture and training |
| Buddhini | `04_evaluation.ipynb` | Candidate labels, data splitting and model evaluation |
| Ravisha | `05_comparison.ipynb` | Comparative analysis, integration and reproducibility |

Each member is responsible for implementing, testing and documenting their assigned component.

## Dataset

- **Source:** NASA MAST
- **Mission:** Kepler
- **Data:** Stellar light curves
- **Format:** FITS (subject to verification)
- **Status:** Raw data downloaded; preprocessing pending

Raw datasets are stored locally in `data/raw/` and are not committed to GitHub.

## Implementation Workflow

**Step 1 — Preprocessing**

Read the downloaded Kepler light curves, inspect data quality, remove invalid measurements, normalise flux and save cleaned observations.

**Step 2 — BLS Detection**

Apply Box-fitting Least Squares to the processed light curves. Generate periodograms and phase-folded plots, estimate transit characteristics and evaluate orbital-period recovery.

**Step 3 — Transformer Development**

Prepare candidate-level model inputs and implement a Transformer-based classifier using labelled training and validation data.

**Step 4 — Evaluation**

Prepare reliable labels and star-level train/validation/test splits before training. After training, evaluate predictions using classification metrics, including precision, recall and F1-score.

**Step 5 — Comparative Analysis**

Integrate the outputs from BLS and the Transformer. Examine methodological differences, computational requirements, strengths and limitations. Because the methods address different tasks, their performance scores will not be directly compared as equivalent measures.

## Setup Instructions

1. Clone this GitHub repository.
2. Open the project folder in VS Code.
3. Create and activate a Python virtual environment.
4. Install the required libraries using `pip install -r requirements.txt`.
5. Select the virtual environment as the Jupyter kernel.
6. Place the NASA MAST files in `data/raw/`.
7. Run the relevant notebooks once their required inputs are available.

## Collaboration Guidelines

- Each member works on their assigned notebook using a separate Git branch.
- Do not directly modify another member's notebook without coordination.
- Save processed datasets to `data/processed/`.
- Save trained models to `models/`.
- Save figures and evaluation metrics to `results/`.
- Do not commit large datasets, trained model files, passwords or API tokens.
- Use pull requests to review and merge completed work.
- Document assumptions, dependencies and experiment settings.

## Project Status

**Current stage:** Proposal completed; implementation setup in progress.

**Note:** Experimental findings will be reported after implementation and evaluation. No model performance results are claimed at this stage.