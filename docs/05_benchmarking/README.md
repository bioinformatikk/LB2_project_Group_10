# 05 · Final training, benchmarking and error analysis

[Previous · Nested validation](../04_svm/README.md) · [Benchmark notebook](../../notebooks/05_benchmarking_and_analysis.ipynb) · [Scientific guide](../README.md)

Stage 05 fits one predictor per method using the [training partition](../../data/README.md). It then scores the same 221 positive and 1,817 negative benchmark proteins with both predictors. The [03](../../results/tables/03/5_5_cv_summary.tsv) and [04](../../results/tables/04/6_1_cv_summary.tsv) summaries provide comparison values after prediction.

## How the final predictors were fitted

**Von Heijne.** The notebook fits a threshold-selection matrix on the 705 positives in folds 1–4. Fold 5 supplies 1,629 validation proteins, including 176 positives. The first maximum of validation F1 gives a [threshold of 6.494453](../../results/tables/05/1_2_von_heijne_threshold.tsv) (rounded here). The notebook retains the full-precision cutoff and re-estimates the matrix on all 881 training positives. Scores equal to or above the cutoff predict SP.

[Threshold diagnostic](../../results/figures/05/1_2_1_validation_scores_threshold.pdf) · [Final contexts](../../results/tables/05/1_3_von_heijne_contexts.tsv) · [Final matrix](../../results/tables/05/1_3_von_heijne_matrix.tsv) · [Weight heatmap](../../results/figures/05/1_4_final_pswm.pdf)

**SVM + PSWM.** A separate five-fold search on training data evaluates 27 candidates per validation fold. Four folds supply the composition length, positive contexts, feature ranking, scaling and SVM fit. The winning candidate maximizes mean validation MCC, with the first in grid order winning a tie. Its mean MCC of 0.896 is a **selection score**. The performance estimate for this procedure comes from the nested evaluation in 04.

The final refit uses all 8,146 training proteins. The composition length is 22, $k=32$, $C=4$ and $\gamma=0.5/32=0.015625$. The PSWM is fitted again on all training positives. The [SVM matrix](../../results/tables/05/pswm/final_svm_matrix.tsv) and the final von Heijne matrix contain identical weights because they use the same fitting positives and scoring method. The SVM uses the continuous score without applying the von Heijne threshold. Its continuous score ranks first in the final Random Forest (importance 0.214). All features were retained.

[Search records](../../results/tables/05/2_2_svm_search.tsv) · [Settings](../../results/tables/05/2_2_svm_settings.tsv) · [Fitted matrices](../../results/tables/05/pswm/) · [Ranking](../../results/tables/05/2_3_svm_selected_features.tsv) · [SVM bundle](../../results/tables/05/2_3_svm_final.pkl)

The pickle stores the scaler, fitted classifier, ordered feature names, composition length, settings, sequence feature names, PSWM, score name, scan length and training accessions. The sequence feature functions are defined in the notebook. Benchmark features are computed from sequence using these fitted quantities.

## Benchmark results

| Predictor | TP | FN | FP | TN | Precision | Recall | F1 | MCC | Accuracy |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| von Heijne | 156 | 65 | 69 | 1,748 | 0.693 | 0.706 | 0.700 | 0.663 | 0.934 |
| SVM + PSWM | 197 | 24 | 19 | 1,798 | 0.912 | 0.891 | 0.902 | 0.890 | 0.979 |

[Predictions](../../results/tables/05/3_1_benchmark_predictions.tsv) · [Metrics](../../results/tables/05/3_2_benchmark_metrics.tsv) · [Confusion matrices](../../results/figures/05/3_2_benchmark_confusion.pdf) · [CV comparison](../../results/tables/05/3_3_cv_benchmark_comparison.tsv)

True positives (TP) are correctly detected SPs. False negatives (FN) are missed SPs. False positives (FP) are negatives called SP, and true negatives (TN) are correctly rejected negatives. Precision is $TP/(TP+FP)$, recall is $TP/(TP+FN)$ and accuracy is the fraction correctly classified. F1 combines precision and recall. MCC incorporates all four counts, which is useful with the observed class imbalance.

$$
F_1=\frac{2TP}{2TP+FP+FN},\qquad
\mathrm{MCC}=\frac{TP\cdot TN-FP\cdot FN}
{\sqrt{(TP+FP)(TP+FN)(TN+FP)(TN+FN)}}.
$$

### What changed from the historical SVM?

The [31-feature benchmark](../../notebooks/experiments/04_svm_31/results/tables/benchmarking/3_2_benchmark_metrics.tsv) had MCC 0.871, F1 0.885, 26 FP and 25 FN. With the PSWM score, total errors fell from 51 to 43. Matching [historical predictions](../../notebooks/experiments/04_svm_31/results/tables/benchmarking/3_1_benchmark_predictions.tsv) by accession shows that the new procedure corrected 20 previous errors and introduced 12 others. The net reduction comprises seven fewer FP and one fewer FN.

**The group inspected the 31-feature benchmark before adopting the 32-feature configuration.** Benchmark proteins did not enter fitting, threshold selection or hyperparameter optimization. The earlier evaluation nevertheless informed which descriptor set became canonical. The comparison is exploratory. Similar CV and benchmark scores cannot exclude overfitting or shared dataset biases.

## Which proteins were misclassified?

### N-terminal transmembrane segments

The denominator for each false-positive rate is the number of negatives in that annotation group.

| Negative group | von Heijne | SVM + PSWM |
|---|---:|---:|
| TM start within residues 1–90 | 37/203 (18.23%) | 11/203 (5.42%) |
| No recorded TM start in that interval | 32/1,614 (1.98%) | 8/1,614 (0.50%) |

The TM group accounts for 11 of the 19 SVM false positives, despite representing only 203 of 1,817 negatives. The remaining rate difference is consistent with the similarity between a hydrophobic signal core and a membrane-spanning segment. The annotation alone cannot explain any single error. [Counts and denominators](../../results/tables/05/4_1_fp_tm_analysis.tsv) · [Rates by group](../../results/figures/05/4_1_fp_tm_rates.pdf)

### Missed signals

The predictors shared 19 FN. Von Heijne alone missed 46 positives and the SVM alone missed five. In the [von Heijne FN logo](../../results/figures/05/5_1_vh_fn_cleavage_site_logo.pdf), the preference for alanine at −1 remains visible, but upstream leucine is less prominent than in the [TP logo](../../results/figures/05/5_1_vh_tp_cleavage_site_logo.pdf).

For the SVM, mean leucine fraction in the first 22 residues was 0.178 in FN and 0.228 in TP. Median PSWM score was 4.329 in FN and 8.122 in TP. The distributions overlap. Training positives contributed to their own reference matrix, so their scores are fitted reference values. [Composition](../../results/tables/05/5_2_svm_composition_summary.tsv) · [Feature summaries](../../results/tables/05/5_3_svm_feature_summary.tsv) · [Distributions](../../results/figures/05/5_3_svm_selected_feature_distributions.pdf)

### Taxonomy

Among 166 metazoan positives, von Heijne missed 51 and the SVM missed 19. Fungi, Viridiplantae and Other contained only 23, 27 and 5 positives respectively. Even a single error can change rates substantially in these groups. The [taxonomic table](../../results/tables/05/6_1_taxonomic_errors.tsv) gives separate positive and negative denominators at kingdom and organism levels. See the [kingdom comparison](../../results/figures/05/6_1_taxonomic_error_rates.pdf) and [limitations](../limitations.md).

## Reproduction

The saved [tables and predictors](../../results/tables/05/) and [figures](../../results/figures/05/) support inspection without training. Running 05 from `notebooks/` refits models and replaces exports. Use a [separate working copy](../reproducibility.md). The historical 31-feature files are preserved under [experiments](../../notebooks/experiments/04_svm_31/README.md).
