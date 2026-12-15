# 22 features · Composition and hydropathy baseline

[All experiments](../README.md) · [Notebook](04_svm_22.ipynb) · [Descriptor catalogue](results/tables/6_2_feature_catalog.tsv)

This baseline tests how far composition and hydrophobicity alone can distinguish signal peptides. Twenty fractions describe canonical residues in the first training-derived $n$ positions. The maximum and mean Kyte–Doolittle profile values summarize five-residue windows over the first 40 residues. Neither an alignment score nor the additional regional descriptors enter this model.

The [nested protocol](../../../docs/04_svm/README.md) compares $k$ of 6, 11 and 22 with three values each of $C$ and $\gamma$ (27 candidates, four inner validations, five outer tests). All outer refits kept 22 features. Maximum and mean hydropathy occupied the first two Random Forest ranks.

Mean outer MCC was **0.803 ± 0.014** and F1 **0.824 ± 0.012**. The baseline missed 158 positives. The [23-feature variant](../04_svm_23_pswm/README.md) tests whether adding local cleavage preferences can reduce these errors. The summary measures do not localize a hydrophobic peak, and the ranking cannot establish sufficiency of the two hydropathy features.

[Fold results](results/tables/6_1_cv_per_round.tsv) · [Summary](results/tables/6_1_cv_summary.tsv) · [Inner search](results/tables/6_2_inner_scores.tsv) · [Rankings](results/tables/6_2_selected_features.tsv) · [Predictions](results/tables/6_1_cv_predictions.tsv) · [Confusion matrix](results/figures/6_5_confusion_matrix.pdf)

This directory preserves a training-split evaluation. The [final predictor](../../../docs/05_benchmarking/README.md) uses the expanded set with PSWM.
