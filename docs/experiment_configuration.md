# Experiment configuration and reproducibility

## Local comparison environment
- Python: 3.10.0
- OS: Windows-10-10.0.19045-SP0
- Processor: Intel64 Family 6 Model 78 Stepping 3, GenuineIntel

- numpy: 2.2.6
- pandas: 2.3.3
- matplotlib: 3.10.9
- scipy: 1.15.3
- astropy: 6.1.7
- lightkurve: 2.6.0
- scikit-learn: 1.7.2
- astroquery: 0.4.11
- torch: 2.14.1
- ipykernel: 7.3.0

## Original notebook configurations (not rerun)
- Dataset selection and split seed: 42 (01_preprocessing and 04_evaluation).
- BLS candidate sampling seed: 42 (02_bls_detection).
- Final BLS candidate-level results are recorded in bls_103_candidate_handover.csv.
- BLS experiment-level results are recorded in bls_handover_experiment_summary.csv.
- BLS successful period recovery requires a relative period error strictly below 1%.
- Transformer: local 32 bins, global 200 bins, two channels (flux and observation mask), three scaled log parameters (period, duration, depth).
- Transformer: d_model=64, 4 attention heads, 2 encoder layers, batch size 32, AdamW, learning rate and weight decay 0.0001, maximum 40 epochs, patience 8.
- Transformer training runtime was approximately 7.56 minutes.
- The original Transformer random seed and comparable hardware are not established here.

## Findings
- BLS initial validation recovered 3/3 periods (100.00%).
- BLS main evaluation recovered 53/100 periods (53.00%).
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

## Execution instructions
Open `src/05_comparison.ipynb`, select the project kernel and Run All.
