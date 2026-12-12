# Experiment configuration and reproducibility

## Local comparison environment
- Python: 3.11.18
- OS: Windows-10-10.0.26300-SP0
- Processor: Intel64 Family 6 Model 186 Stepping 2, GenuineIntel

- numpy: 2.4.6
- pandas: 2.3.3
- matplotlib: 3.11.2
- scipy: 1.17.1
- astropy: 7.2.4
- lightkurve: 2.6.0
- scikit-learn: 1.9.1
- astroquery: 0.4.12
- torch: 2.15.0
- ipykernel: 7.4.0

## Original notebook configurations (not rerun)
- Dataset selection and split seed: 42 (01_preprocessing and 04_evaluation).
- BLS additional candidate sampling seed: 42 (02_bls_detection_Sarasi).
- BLS search settings are recorded per candidate in bls_final_integrated_results.csv.
- Transformer: local 32 bins, global 200 bins, two channels (flux and observation mask), three scaled log parameters (period, duration, depth).
- Transformer: d_model=64, 4 attention heads, 2 encoder layers, batch size 32, AdamW, learning rate and weight decay 0.0001, maximum 40 epochs, patience 8.
- Original Transformer random seed, training runtime and comparable original hardware are not established here.

## Findings
- BLS recovered 17/23 periods across the combined descriptive sample. The additional sample is reported separately because the initial three are pilot cases.
- Transformer test accuracy: 0.8133; F1: 0.8293; ROC-AUC: 0.8832.
- Lowest validation loss at epoch 39.
- BLS recovery and Transformer classification measure different objectives; no direct accuracy or speed ranking is justified.
- Balanced test data may not reflect real-world class prevalence.
- Catalogue-assisted Transformer preparation is not blind transit discovery.
- The preprocessing configuration labels Transformer selection provisional; do not claim final development validation from this file alone.

## Reproduction limits
- This notebook validates saved outputs; it does not independently rerun model training or transit detection.
- Full-scale light-curve availability is recorded in experimental_validation.csv. Missing inputs must be obtained from the group shared dataset before rerunning original experiments.
- Original runtime comparisons require matched hardware and clearly defined workloads.

Open `src/05_comparison.ipynb`, select the project kernel and Run All.
