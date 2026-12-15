# Experiment configuration and reproducibility

## Local comparison environment
- Python: 3.11.18
- Operating system: Windows-10-10.0.26300-SP0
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

## BLS experiment results
- Initial experiment - 23 candidates: 17/23 periods recovered (73.91%); mean runtime 265.96 seconds per candidate.
- Expanded experiment - 100 candidates: 53/100 periods recovered (53.00%); mean runtime 247.73 seconds per candidate.
- The expanded 100-candidate experiment contains 20 previously evaluated candidates and 80 new candidates.
- The 103-row handover contains the three initial validation candidates plus the 100 expanded-experiment candidates; it is not a separate experiment.
- The two BLS stages overlap and should not be described as independent samples.

## Expanded BLS recovery by candidate class
- CONFIRMED: 25/50 recovered (50.00%).
- FALSE POSITIVE: 28/50 recovered (56.00%).

## Transformer test results
- Test candidates: 150.
- Accuracy: 0.8133.
- Precision: 0.7640.
- Recall: 0.9067.
- F1-score: 0.8293.
- ROC-AUC: 0.8832.
- Lowest validation loss at epoch 39.

## Literature comparison
- The literature comparison covers periodic signal analysis, BLS, TLS, Random Forest candidate vetting, CNN/AstroNet, full-light-curve CNN approaches, ExoMiner candidate validation and Transformer sequence learning.
- Kepler and TESS are observational missions and data sources, not detection algorithms.
- Only BLS and the Transformer classifier are implemented in this coursework; the other approaches are literature comparisons.
- The 2025–2026 works include Salinas et al. (2025), ExoMiner+ (2025), ExoMiner++ 2.0 (2026), ExoNet (2026) and EXOVEIL (2026), as listed in the supplied literature map.
- Preprint status and full bibliographic details must be checked against the final report reference list.

## Important interpretation points
- BLS period recovery and Transformer classification measure different tasks.
- A recovered period for a false-positive candidate does not confirm a planet.
- The Transformer uses catalogue-assisted masking and phase folding; this is not blind transit discovery.
- The balanced Transformer test set may not represent real-world class prevalence.
- BLS results from the two stages overlap because 20 candidates were reused.

## Reproduction limits
- This notebook analyses saved outputs; it does not rerun the original BLS search or Transformer training.
- Full raw-to-results reproduction requires the original light curves and original experiment notebooks.
- The processed standard and masked light-curve files were unavailable locally during this comparison, so full preprocessing and raw-to-results reproduction could not be independently repeated.
- Transformer training runtime and comparable hardware timing were not available in the saved results.
- The environment above describes the computer running this comparison notebook, not necessarily the original model-training computer.

