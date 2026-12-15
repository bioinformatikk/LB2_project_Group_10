# Historical 31-feature SVM baseline

[All experiments](../README.md) · [04 nested cross-validation](04_svm_31.ipynb) · [05 final training and benchmarking](05_benchmarking_and_analysis_31.ipynb)

These notebooks and results preserve the 31-feature workflow that was canonical until 10 December 2026. The 32-feature SVM + PSWM then became the main predictor.

## What the baseline measures

The [22-feature baseline](../04_svm_22/README.md) includes composition and hydropathy. This procedure adds charge balance, two helix-propensity summaries, two TM-tendency summaries and four regional descriptors. It tests a broader representation without a fitted PSWM score. The fixed cleavage-motif rule uses sequence alone. See the [catalogue](results/tables/6_2_feature_catalog.tsv) and [descriptor rationale](../../../docs/04_feature_candidates.md).

In each of five outer rounds the [inner search](results/tables/6_2_inner_scores.tsv) evaluated 27 combinations on four validation folds. The candidates used $k$ of 8, 16 and 31, $C$ of 1, 4 and 16 and kernel factors of 0.5, 1 and 2 divided by $k$. All five outer refits selected 31 features. The procedure achieved mean MCC **0.858 ± 0.010** and F1 **0.873 ± 0.009**. TM tendency ranked highly, but RF rankings cannot establish that the SVM requires any single descriptor.

[Summary](results/tables/6_1_cv_summary.tsv) · [Folds](results/tables/6_1_cv_per_round.tsv) · [Predictions](results/tables/6_1_cv_predictions.tsv) · [Rankings](results/tables/6_2_selected_features.tsv) · [CV figures](results/figures/)

## Preserved benchmark

Training-only five-fold selection chose $k=31$, $C=4$ and $\gamma=0.5/31$. The full training refit yielded benchmark MCC 0.871 and F1 0.885, with 26 false positives and 25 false negatives. The [32-feature procedure](../04_svm_32_pswm/README.md) was adopted after inspection of this benchmark. The comparison informing that choice is exploratory.

[Settings](results/tables/benchmarking/2_2_svm_settings.tsv) · [Predictor](results/tables/benchmarking/2_3_svm_final.pkl) · [Predictions](results/tables/benchmarking/3_1_benchmark_predictions.tsv) · [Metrics](results/tables/benchmarking/3_2_benchmark_metrics.tsv) · [TM analysis](results/tables/benchmarking/4_1_fp_tm_analysis.tsv) · [Benchmark figures](results/figures/benchmarking/)

Result files retain their original bytes. Notebook paths were adjusted so rerunning an archived workflow writes inside this folder. Printed paths in saved outputs reflect the original execution. Use this directory as the working directory in a separate copy. The current canonical notebooks are [04](../../04_svm_method.ipynb) and [05](../../05_benchmarking_and_analysis.ipynb).
