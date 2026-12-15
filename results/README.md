# Results and trained predictors

[Project](../README.md) · [Methods](../docs/README.md) · [Experiments](../notebooks/experiments/README.md) · [Reproduction guide](../docs/reproducibility.md)

The main directories contain the von Heijne reference and **canonical 32-feature SVM + PSWM**. Start with the [benchmark metrics](tables/05/3_2_benchmark_metrics.tsv) and [individual calls](tables/05/3_1_benchmark_predictions.tsv). Tables use tab separators. Figures are PDFs, with inline previews in the [notebooks](../notebooks/README.md).

## Data exploration and cross-validation

| Question | Saved evidence |
|---|---|
| How are lengths, composition and taxa distributed? | [02c figures](figures/02c/) and [figure-by-figure guide](../docs/02c_data_analysis/README.md) |
| What distinguishes the sequence profiles? | [Training statistics](tables/04/feature_exploration/1_7_training_feature_summary.tsv) · [Profiles](figures/04/feature_exploration/2_1_training_scale_profiles.pdf) · [Profile summaries](figures/04/feature_exploration/3_1_training_profile_summaries.pdf) · [Charge and context](figures/04/feature_exploration/3_2_training_charge_and_context.pdf) |
| Which matrices and thresholds underlie the 03 evaluation? | [Round 1 matrix](figures/03/2_3_fold_1_pswm.pdf) · [Validation curves](figures/03/5_9_cv_validation_precision_recall.pdf) · [Round records](tables/03/5_4_cv_per_round.tsv) · [Summary](tables/03/5_5_cv_summary.tsv) |
| What entered each SVM fit? | [Feature catalogue](tables/04/6_2_feature_catalog.tsv) · [Sequence caches](tables/04/feature_cache/) · [Fitting contexts and PSWMs](tables/04/pswm/) |
| Which settings and features were selected? | [Inner scores](tables/04/6_2_inner_scores.tsv) · [Fold 1 search](figures/04/4_3_inner_search_test_fold_1.pdf) · [Outer settings and scores](tables/04/6_1_cv_per_round.tsv) · [RF records](tables/04/6_2_selected_features.tsv) · [Rank plot](figures/04/6_4_feature_ranking.pdf) |
| How did the SVM perform on held-out folds? | [8,146 predictions](tables/04/6_1_cv_predictions.tsv) · [Summary](tables/04/6_1_cv_summary.tsv) · [Metrics](figures/04/6_3_cv_metrics.pdf) · [Confusion matrix](figures/04/6_5_confusion_matrix.pdf) |

In 04, `inner_test_i_validation_j` excludes folds i and j. `outer_test_i` excludes only i. The `demo_validation_5` files belong to a worked example. Fold-level standard errors summarize the five scores. Pooled predictions answer a different question about total errors.

## Final fits and benchmarking

| Record | How to read it |
|---|---|
| [Threshold](tables/05/1_2_von_heijne_threshold.tsv) · [Contexts](tables/05/1_3_von_heijne_contexts.tsv) · [Final matrix](tables/05/1_3_von_heijne_matrix.tsv) | The cutoff comes from fold 5 validation. The final matrix uses all training positives. [Matrix figure](figures/05/1_4_final_pswm.pdf) |
| [Selection scores](tables/05/2_2_svm_search.tsv) · [Chosen settings](tables/05/2_2_svm_settings.tsv) · [PSWMs](tables/05/pswm/) | Five-fold selection within training, followed by an all-training matrix fit. |
| [SVM predictor](tables/05/2_3_svm_final.pkl) · [Feature order](tables/05/2_3_svm_selected_features.tsv) · [Ranking figure](figures/05/2_4_final_feature_ranking.pdf) | The pickle includes transformations and the classifier. The [05 notebook](../notebooks/05_benchmarking_and_analysis.ipynb) defines the sequence extractor. |
| [Benchmark predictions](tables/05/3_1_benchmark_predictions.tsv) · [Metrics](tables/05/3_2_benchmark_metrics.tsv) | One row per accession and model in the predictions file. Only von Heijne has a continuous `score` and one-based `best_start` here. Blank SVM fields are intentional. |
| [Confusion matrices](figures/05/3_2_benchmark_confusion.pdf) · [Metric plot](figures/05/3_2_benchmark_metrics.pdf) · [CV comparison table](tables/05/3_3_cv_benchmark_comparison.tsv) · [Comparison plot](figures/05/3_3_cv_benchmark_comparison.pdf) | Compare benchmark values with their corresponding CV procedures, separately from selection scores. |

## Biological error analysis

- [TM counts and rates](tables/05/4_1_fp_tm_analysis.tsv) and [rate plot](figures/05/4_1_fp_tm_rates.pdf) separate false-positive rates within negative groups from the fraction of all false positives carrying a TM annotation.
- Von Heijne [missed](tables/05/5_1_vh_fn_contexts.tsv) and [detected](tables/05/5_1_vh_tp_contexts.tsv) positives have matching [FN FASTA](tables/05/5_1_vh_fn_contexts.fasta) and [TP FASTA](tables/05/5_1_vh_tp_contexts.fasta) alignments. Compare [FN](figures/05/5_1_vh_fn_cleavage_site_logo.pdf) and [TP](figures/05/5_1_vh_tp_cleavage_site_logo.pdf) logos.
- SVM positive groups have [per-protein fractions](tables/05/5_2_svm_composition_per_protein.tsv), [composition summaries](tables/05/5_2_svm_composition_summary.tsv), [individual feature values](tables/05/5_3_svm_selected_feature_values.tsv) and [group statistics](tables/05/5_3_svm_feature_summary.tsv). Compare [composition](figures/05/5_2_svm_amino_acid_composition.pdf), [SP length](figures/05/5_3_signal_peptide_length_comparison.pdf) and [feature distributions](figures/05/5_3_svm_selected_feature_distributions.pdf).
- [Taxonomic counts](tables/05/6_1_taxonomic_errors.tsv) provide denominators for [kingdom rates](figures/05/6_1_taxonomic_error_rates.pdf) and organism-level [FP](figures/05/6_1_organism_fp_rates.pdf) and [FN](figures/05/6_1_organism_fn_rates.pdf) rates.

## Historical outputs

Each [descriptor experiment](../notebooks/experiments/README.md) has its own output tree. The 32-feature CV exports duplicate the evaluation used in canonical 04. The [31-feature benchmark](../notebooks/experiments/04_svm_31/results/tables/benchmarking/) preserves the earlier predictor and predictions alongside its [figures](../notebooks/experiments/04_svm_31/results/figures/benchmarking/). Its inspection informed the final configuration choice. See [interpretation limits](../docs/limitations.md).
