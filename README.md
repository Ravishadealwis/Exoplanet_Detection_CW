
# Evolution of AI-Based Exoplanet Detection

### CM4604 — Research Trends Coursework

**Project:** Evolution of AI-Based Exoplanet Detection: From Traditional Statistical Methods to Machine Learning and Deep Learning

## 1. Project Overview

This project investigates the technological evolution of exoplanet detection, from traditional statistical methods to machine learning and modern deep learning approaches.

The practical implementation uses NASA Kepler light-curve data obtained from the Mikulski Archive for Space Telescopes (MAST), supported by candidate information from the NASA Exoplanet Archive.

Two approaches are implemented and evaluated:

1. **Box-fitting Least Squares (BLS):** Detecting periodic transit signals and estimating orbital periods, transit depths and durations.
2. **Transformer-based Deep Learning:** Classifying exoplanet transit candidates using labelled light curves and candidate-level parameters.

The project evaluates the capabilities, limitations and computational requirements of these approaches while examining the technological progression of exoplanet detection.

## 2. Project Objectives

- Investigate the evolution of statistical, machine learning and deep learning methods in exoplanet detection.
- Develop a validated and balanced Kepler light-curve dataset.
- Implement a traditional BLS transit detection approach.
- Develop a Transformer-based candidate classification model.
- Evaluate both approaches using appropriate experimental metrics.
- Analyse methodological differences, computational requirements and practical limitations.
- Establish a documented and reproducible experimental workflow.

## 3. Team Responsibilities

| Member | Notebook | Responsibility |
|---|---|---|
| Ravisha De Alwis | `00_dataset_collection.ipynb` | Dataset acquisition, pilot dataset development, FITS file collection and initial data validation |
| Ravisha De Alwis | `01_preprocessing.ipynb` | Full-scale dataset collection, candidate selection, class balancing, preprocessing, normalisation, transit preservation and final dataset certification |
| Sasmitha Sarasi | `02_bls_detection.ipynb` | BLS implementation, transit detection, orbital-period recovery and experimental validation |
| Oshini Geethya | `03_transformer.ipynb` | Transformer architecture, input preparation, model training, validation and testing |
| Buddhini Dhananjana | `04_evaluation.ipynb` | Dataset splitting, host-star leakage prevention, independent BLS and Transformer evaluation |
| Januki Wanniarachchi | `05_comparison.ipynb` | Comparative analysis, experimental integration, validation, visualisation and reproducibility documentation |

Each member contributed to the implementation, testing, evaluation and documentation of their assigned components. Final integration and consistency checks were conducted collaboratively.

## 4. Dataset

### 4.1 Data Sources

- **NASA Exoplanet Archive:** Candidate labels, orbital parameters and transit characteristics.
- **Mikulski Archive for Space Telescopes (MAST):** Kepler photometric light curves.
- **Mission:** Kepler
- **Original format:** FITS
- **Processed format:** CSV
- **Dataset status:** Collection, preprocessing and validation completed.

### 4.2 Pilot Dataset

An initial pilot dataset was developed to investigate data quality, preprocessing configurations and transit preservation before full-scale dataset preparation.

| Attribute | Result |
|---|---:|
| Validated candidates | 17 |
| Confirmed exoplanets | 9 |
| False positives | 8 |
| FITS files | 49 |
| Total observations | 162,638 |
| Dataset validation checks | 8/8 passed |

### 4.3 Final Dataset

The full-scale dataset was developed using balanced candidate selection, orbital-period stratification and host-star uniqueness constraints.

| Attribute | Result |
|---|---:|
| Initial catalogue records | 9,564 |
| Final validated candidates | 1,000 |
| Confirmed exoplanets | 500 |
| False positives | 500 |
| Unique host stars | 1,000 |
| Processed light-curve files | 2,000 |
| Observations per preprocessing version | 9,255,373 |
| Unresolved preprocessing errors | 0 |
| Final dataset validation | 13/13 passed |

Two preprocessing versions were generated:

- **Standard:** Detrended light curves for BLS transit detection.
- **Masked:** Transit-preserving light curves for Transformer-based classification.

### 4.4 Dataset Distribution

| Orbital period | Confirmed planets | False positives | Total |
|---|---:|---:|---:|
| Below 1 day | 20 | 20 | 40 |
| 1–5 days | 120 | 120 | 240 |
| 5–10 days | 120 | 120 | 240 |
| 10–30 days | 150 | 150 | 300 |
| 30–100 days | 70 | 70 | 140 |
| 100–300 days | 20 | 20 | 40 |
| **Total** | **500** | **500** | **1,000** |

### 4.5 Training, Validation and Test Splits

| Dataset | Confirmed planets | False positives | Total |
|---|---:|---:|---:|
| Training | 350 | 350 | 700 |
| Validation | 75 | 75 | 150 |
| Testing | 75 | 75 | 150 |
| **Total** | **500** | **500** | **1,000** |

Host-star overlap between the training, validation and test sets was prevented to minimise data leakage.

### 4.6 Dataset Availability

Large raw and processed light-curve datasets are maintained separately from the GitHub repository due to storage requirements.

- **Shared dataset:** [Insert Google Drive dataset link]
- **NASA Exoplanet Archive:** https://exoplanetarchive.ipac.caltech.edu/
- **MAST:** https://mast.stsci.edu/

## 5. Implementation Workflow

### Step 0 — Dataset Collection

**Contributor:** Ravisha De Alwis

**Notebook:** `src/00_dataset_collection.ipynb`

- Retrieve candidate information from the NASA Exoplanet Archive.
- Collect Kepler FITS light curves through MAST.
- Develop a representative pilot dataset.
- Validate file integrity and observational coverage.
- Verify candidate identities and class labels.
- Prepare the pilot dataset for preprocessing experiments.

**Status:** Completed and validated.

### Step 1 — Data Preprocessing

**Contributor:** Ravisha De Alwis

**Notebook:** `src/01_preprocessing.ipynb`

- Develop and evaluate pilot preprocessing configurations.
- Perform balanced and stratified candidate selection.
- Download and validate full-scale Kepler light curves.
- Apply quality filtering and remove invalid measurements.
- Perform flux normalisation and Savitzky–Golay detrending.
- Remove positive outliers while preserving transit signals.
- Generate standard and transit-masked preprocessing versions.
- Replace candidates that fail validation while maintaining dataset balance.
- Generate candidate manifests and validation records.
- Conduct final dataset integrity and consistency audits.

**Status:** Completed — 1,000 candidates successfully validated, with 13/13 final dataset checks passed.

### Step 2 — BLS Transit Detection

**Contributor:** Sasmitha Sarasi

**Notebook:** `src/02_bls_detection.ipynb`

- Implement the Box-fitting Least Squares algorithm.
- Generate transit periodograms and phase-folded light curves.
- Estimate orbital periods, transit depths and durations.
- Evaluate initial reference candidates.
- Conduct a main experiment using 100 candidates.
- Analyse period recovery, estimation errors and computational runtime.
- Export candidate-level results and experimental summaries.

**Status:** Completed — all 103 experimental executions completed successfully.

### Step 3 — Transformer Development

**Contributor:** Oshini Geethya

**Notebook:** `src/03_transformer.ipynb`

- Prepare local and global light-curve representations.
- Incorporate candidate-level orbital and transit parameters.
- Develop a Transformer-based classification architecture.
- Train the model using labelled Kepler candidates.
- Monitor training and validation performance.
- Apply early-stopping criteria and save the best model.
- Evaluate the model on 150 held-out test candidates.
- Export model predictions, metrics and training history.

**Status:** Completed — model trained and evaluated successfully.

### Step 4 — Independent Evaluation

**Contributor:** Buddhini Dhananjana

**Notebook:** `src/04_evaluation.ipynb`

- Prepare and validate dataset splits.
- Verify class balance and host-star independence.
- Independently evaluate the final BLS results.
- Analyse period recovery, estimation errors and runtime.
- Evaluate Transformer classification performance.
- Generate confusion matrices, ROC curves and precision–recall curves.
- Export independent evaluation metrics and visualisations.
- Verify consistency between experimental results.

**Status:** Completed — final BLS and Transformer evaluation checks passed.

### Step 5 — Comparative Analysis

**Contributor:** Januki Wanniarachchi

**Notebook:** `src/05_comparison.ipynb`

- Validate experimental files and required schemas.
- Verify dataset integrity and class distributions.
- Independently recalculate BLS and Transformer metrics.
- Analyse BLS period recovery and computational runtime.
- Evaluate Transformer classification errors and learning behaviour.
- Compare methodological strengths and limitations.
- Generate comparative research visualisations.
- Document software configurations and reproducibility requirements.
- Perform final integrated experimental validation.

**Status:** Completed — 13/13 final comparison validation checks passed.

## 6. Experimental Results

### 6.1 BLS Transit Detection

Successful period recovery is defined as a relative orbital-period error strictly below 1%.

| Evaluation | Result |
|---|---:|
| Initial validation candidates | 3 |
| Initial period recovery | 100% (3/3) |
| Main evaluation candidates | 100 |
| Successfully recovered periods | 53 |
| Unsuccessful period recoveries | 47 |
| Main period recovery rate | 53.00% |
| Main experiment execution failures | 0 |
| Mean period error | 0.0151% |
| Median period error | 0.0022% |
| Mean depth error | 20.8096% |
| Mean duration error | 23.8437% |
| Mean runtime per candidate | 247.73 seconds |
| Total main experiment runtime | Approximately 6.88 hours |

Period, depth and duration error statistics are calculated for successfully recovered candidates with valid reference measurements.

#### Class-wise Period Recovery

| Candidate class | Total | Recovered | Recovery rate |
|---|---:|---:|---:|
| Confirmed exoplanets | 50 | 25 | 50.00% |
| False positives | 50 | 28 | 56.00% |
| **Total** | **100** | **53** | **53.00%** |

The recovery of periodic signals from false-positive candidates demonstrates that periodic transit detection alone cannot establish planetary authenticity.

### 6.2 Transformer Classification

| Evaluation metric | Result |
|---|---:|
| Test candidates | 150 |
| Correct classifications | 122 |
| Incorrect classifications | 28 |
| Accuracy | 81.33% |
| Precision | 76.40% |
| Recall | 90.67% |
| Specificity | 72.00% |
| F1-score | 82.93% |
| ROC-AUC | 0.8832 |
| PR-AUC | 0.8335 |
| Average precision | 0.8364 |
| Best training epoch | 39 |
| Best validation loss | 0.4428 |
| Training runtime | Approximately 7.56 minutes |

#### Confusion Matrix

| Actual / Predicted | False positive | Exoplanet |
|---|---:|---:|
| False positive | 54 | 21 |
| Exoplanet | 7 | 68 |

The Transformer demonstrated strong sensitivity to confirmed exoplanets, achieving a recall of 90.67%. However, false-positive classifications remain an important limitation.

## 7. Methodological Comparison

| Aspect | BLS | Transformer |
|---|---|---|
| Approach | Traditional statistical method | Deep learning |
| Primary objective | Periodic transit detection | Candidate classification |
| Input | Standard detrended light curves | Local and global light curves with candidate parameters |
| Training requirement | None | Supervised training |
| Feature representation | Statistical transit model | Learned feature representations |
| Output | Period, depth and duration | Candidate class and planet probability |
| Main evaluation size | 100 candidates | 150 candidates |
| Primary experimental result | 53% period recovery | 81.33% classification accuracy |
| Interpretability | Relatively high | More limited |
| Main limitation | Periodic false positives and weak signals | Dependence on labelled data and candidate ephemerides |

BLS and Transformers address different experimental objectives. Their recovery and classification metrics must not be directly compared as equivalent measures of algorithmic performance.

The findings demonstrate complementary capabilities rather than direct algorithmic superiority.

## 8. Repository Structure

```text
Exoplanet_Detection_CW/
│
├── Data/
│   ├── raw/
│   ├── catalogue/
│   └── processed/
│
├── src/
│   ├── 00_dataset_collection.ipynb
│   ├── 01_preprocessing.ipynb
│   ├── 02_bls_detection.ipynb
│   ├── 03_transformer.ipynb
│   ├── 04_evaluation.ipynb
│   └── 05_comparison.ipynb
│
├── models/
│
├── results/
│   ├── figures/
│   ├── metrics/
│   │   └── sarasi_bls/
│   └── transformer/
│
├── docs/
│   └── experiment_configuration.md
│
├── requirements.txt
├── .gitignore
└── README.md
```

Large datasets and model checkpoints may be distributed separately from the repository.

## 9. Tools and Technologies

| Category | Technologies |
|---|---|
| Programming language | Python |
| Development environment | Visual Studio Code, Jupyter Notebook |
| Astronomical data processing | Lightkurve, Astropy, Astroquery |
| Data processing | NumPy, Pandas, SciPy |
| Statistical detection | Astropy BoxLeastSquares |
| Deep learning | PyTorch |
| Model evaluation | Scikit-learn |
| Visualisation | Matplotlib |
| Version control | Git and GitHub |
| Dataset storage | Google Drive |

## 10. Setup Instructions

### 10.1 Clone the Repository

```bash
git clone https://github.com/Ravishadealwis/Exoplanet_Detection_CW.git

cd Exoplanet_Detection_CW
```

### 10.2 Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```bash
.venv\Scripts\activate
```

For macOS or Linux:

```bash
source .venv/bin/activate
```

### 10.3 Install Dependencies

```bash
pip install -r requirements.txt
```

### 10.4 Configure the Dataset

1. Download the shared dataset.
2. Extract the files into the corresponding `Data/` directories.
3. Preserve the original dataset folder structure.
4. Verify that candidate manifests and dataset splits are available.
5. Obtain the saved Transformer checkpoint if model inference is required.

### 10.5 Configure the Jupyter Kernel

1. Open the repository in Visual Studio Code.
2. Open the required notebook.
3. Select the project virtual environment as the Jupyter kernel.
4. Ensure all required input files are available.

## 11. Execution Instructions

### Full Experimental Workflow

The notebooks are organised in the following order:

1. `00_dataset_collection.ipynb`
2. `01_preprocessing.ipynb`
3. Dataset splitting component of `04_evaluation.ipynb`
4. `02_bls_detection.ipynb`
5. `03_transformer.ipynb`
6. Remaining evaluation components of `04_evaluation.ipynb`
7. `05_comparison.ipynb`

Dataset splits must be prepared before Transformer training.

Full execution requires the original datasets, sufficient storage, the required Python libraries and appropriate computational resources.

### Saved-Results Evaluation

To reproduce the evaluation and comparative analysis without repeating model training or BLS transit detection:

1. Obtain the final exported experimental files.
2. Verify that dataset manifests and splits are available.
3. Run `04_evaluation.ipynb`.
4. Run `05_comparison.ipynb`.
5. Review the generated validation reports and figures.

## 12. Generated Outputs

### BLS Results

- `results/metrics/sarasi_bls/bls_103_candidate_handover.csv`
- `results/metrics/sarasi_bls/bls_handover_experiment_summary.csv`

### Transformer Results

- `results/transformer/transformer_test_predictions.csv`
- `results/transformer/transformer_test_metrics.csv`
- `results/transformer/training_history.csv`

### Integrated Evaluation and Comparison

- `results/metrics/comparison_summary.csv`
- `results/metrics/comparison_dataset_distribution.csv`
- `results/metrics/comparison_bls_groups.csv`
- `results/metrics/comparison_bls_class_recovery.csv`
- `results/metrics/comparison_preprocessing.csv`
- `results/metrics/comparison_methodology.csv`
- `results/metrics/comparison_environment.csv`
- `results/metrics/experimental_validation.csv`
- `results/metrics/final_comparison_validation.csv`

### Visualisations

Research figures include:

- Dataset class and orbital-period distributions.
- BLS periodograms and phase-folded transit plots.
- BLS period recovery and estimation error analysis.
- BLS class-wise recovery and runtime analysis.
- Transformer training and validation curves.
- Classification confusion matrices.
- ROC and precision–recall curves.
- Comparative experimental visualisations.

### Documentation

- `docs/experiment_configuration.md`

## 13. Validation and Reproducibility

The project incorporates validation at multiple stages to support experimental reliability.

| Validation stage | Result |
|---|---|
| Pilot dataset validation | 8/8 passed |
| Full-scale dataset certification | 13/13 passed |
| Host-star data leakage checks | Passed |
| BLS experimental execution | 103/103 completed |
| Independent BLS evaluation | Passed |
| Independent Transformer evaluation | Passed |
| Final comparison validation | 13/13 passed |

The final evaluation and comparison notebooks independently recalculate and verify metrics from saved experimental outputs.

Dataset selection and splitting configurations, preprocessing parameters, model architecture and software dependencies are documented to support reproducibility.

Full end-to-end reproduction requires access to the original datasets, model checkpoint and experimental configurations. Independent raw-to-results reproduction has not been performed as part of the comparison notebook.

The original Transformer random seed and directly comparable hardware configurations remain reproducibility limitations.

## 14. Research Limitations

- The balanced dataset may not reflect natural exoplanet candidate distributions.
- BLS is sensitive to weak transit signals, observational noise and periodic false positives.
- Transformer classification depends on labelled training data and candidate-level parameters.
- Catalogue-assisted preprocessing limits the applicability of the Transformer to blind transit discovery.
- BLS recovery and Transformer classification metrics represent different experimental objectives.
- Runtime comparisons are limited by differences in computational workloads and hardware configurations.
- Generalisation to other astronomical missions requires further investigation.

## 15. Future Research Directions

- Integration of statistical transit detection with automated deep learning classification.
- Cross-mission evaluation using TESS observations.
- Explainable AI for candidate classification.
- Self-supervised and transfer learning approaches.
- Evaluation using naturally imbalanced candidate distributions.
- Computationally efficient attention-based architectures.

## 16. Collaboration and Data Management

- Maintain clearly documented notebook responsibilities.
- Use Git and GitHub for version control.
- Coordinate modifications to shared experimental components.
- Store raw and processed datasets in the corresponding `Data/` directories.
- Store trained model checkpoints in `models/` or the shared storage location.
- Store figures and experimental metrics in `results/`.
- Exclude large datasets, sensitive credentials and unnecessary environment files from Git.
- Document experimental assumptions, configurations and dependencies.
- Provide appropriate attribution for datasets, research publications and software.

## 17. Project Status

**Current stage: Implementation, evaluation and comparative analysis completed.**

| Component | Status |
|---|---|
| Literature review | Completed |
| Dataset collection | Completed |
| Pilot dataset development | Completed |
| Full-scale preprocessing | Completed |
| Dataset validation | Completed |
| BLS implementation | Completed |
| Transformer implementation | Completed |
| Independent evaluation | Completed |
| Comparative analysis | Completed |
| Experimental validation | Completed |
| Reproducibility documentation | Completed |

All six implementation notebooks have been developed, and the final saved-results validation checks have passed.

## 18. Acknowledgements

This project was developed as part of the CM4604 Research Trends coursework for the BSc (Hons) Artificial Intelligence and Data Science degree at the Informatics Institute of Technology, affiliated with Robert Gordon University.

The project acknowledges NASA, the NASA Exoplanet Archive, the Mikulski Archive for Space Telescopes and the open-source scientific Python community for providing the datasets and tools supporting this research.

## 19. Data and Software References

- NASA Exoplanet Archive: https://exoplanetarchive.ipac.caltech.edu/
- MAST: https://mast.stsci.edu/
- Lightkurve: https://lightkurve.github.io/lightkurve/
- Astropy: https://www.astropy.org/
- PyTorch: https://pytorch.org/
- Scikit-learn: https://scikit-learn.org/

---

**CM4604 — Research Trends Coursework | 2026/2027**

**Group 02 — Evolution of AI-Based Exoplanet Detection**
