# 23 features · Adding the PSWM to the baseline

[All experiments](../README.md) · [Notebook](04_svm_23_pswm.ipynb) · [Descriptor catalogue](results/tables/6_2_feature_catalog.tsv)

This exploratory variant adds one continuous score to the [22-feature baseline](../04_svm_22/README.md). The maximum log-odds sum over complete 15-residue windows in the first 90 residues measures compatibility with a cleavage context. The standalone von Heijne cutoff is never applied to this feature.

The [matrix and context exports](results/tables/pswm/) separate three-fold inner fits from four-fold outer refits. The [nested search](results/tables/6_2_inner_scores.tsv) tests $k$ of 6, 12 and 23 with the shared three $C$ values and three kernel factors. Each of five outer rounds selects by mean MCC across four inner validations. All outer refits kept 23 features.

Mean MCC reached **0.850 ± 0.010** and F1 **0.866 ± 0.008**. The 116 missed positives compare with 158 for the baseline. Its MCC was close to the [31-feature result](../04_svm_31/README.md), but numerical proximity alone cannot establish equivalence. Training positives can contribute to their own PSWM scores. For the implications, see [04](../../../docs/04_svm/README.md).

[Fold results](results/tables/6_1_cv_per_round.tsv) · [Summary](results/tables/6_1_cv_summary.tsv) · [Predictions](results/tables/6_1_cv_predictions.tsv) · [Rankings](results/tables/6_2_selected_features.tsv) · [Confusion matrix](results/figures/6_5_confusion_matrix.pdf)

The [canonical procedure](../04_svm_32_pswm/README.md) adds nine further sequence descriptors. This folder contains CV results only.
