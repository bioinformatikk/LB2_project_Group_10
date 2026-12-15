# 32 features · Source of the canonical evaluation

[All experiments](../README.md) · [Experiment notebook](04_svm_32_pswm.ipynb) · [Canonical 04](../../04_svm_method.ipynb)

This experiment asks whether aligned cleavage preferences add information to the [31 engineered descriptors](../04_svm_31/README.md). It retains the full sequence-based descriptor set and adds the maximum PSWM score. The [catalogue](results/tables/6_2_feature_catalog.tsv) specifies the inputs. The [fit-specific records](results/tables/pswm/) show which positive contexts entered each matrix.

Five outer rounds each evaluated 27 candidates on four inner validation folds. The candidates combine $k$ of 8, 16 and 32 with the shared three $C$ values and three kernel factors. The PSWM is estimated on three fitting folds for inner selection and on four for outer prediction. See the [complete protocol](../../../docs/04_svm/README.md).

All outer refits retained 32 features. Mean MCC was **0.887 ± 0.014** and F1 **0.899 ± 0.012**. The PSWM ranked first in every outer forest. The procedure made 93 FN and 84 FP, compared with 119 and 103 for the historical baseline. The grid cannot determine whether a different subset of intermediate size would perform similarly.

[Fold results](results/tables/6_1_cv_per_round.tsv) · [Summary](results/tables/6_1_cv_summary.tsv) · [Inner search](results/tables/6_2_inner_scores.tsv) · [Rankings](results/tables/6_2_selected_features.tsv) · [Predictions](results/tables/6_1_cv_predictions.tsv) · [Confusion matrix](results/figures/6_5_confusion_matrix.pdf)

The main workflow reuses these CV results. Count them once. [Canonical 05](../../05_benchmarking_and_analysis.ipynb) performs a separate training-only selection and full refit. Benchmark inspection preceded adoption of this configuration, limiting the [interpretation of its advantage](../../../docs/limitations.md).
