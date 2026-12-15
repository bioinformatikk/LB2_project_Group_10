# Four SVM descriptor sets

[Scientific guide](../../docs/README.md) · [Canonical evaluation](../04_svm_method.ipynb) · [Final benchmark](../05_benchmarking_and_analysis.ipynb)

These experiments ask two questions. Does a supervised cleavage-context score help when the other descriptors are fixed? How much does expanding the sequence descriptors change performance at each level of PSWM use?

| Guide | Notebook | Sequence descriptors | PSWM | Candidate k | MCC | F1 | Evidence |
|---|---|---|:---:|---|---:|---:|---|
| [22](04_svm_22/README.md) | [Baseline](04_svm_22/04_svm_22.ipynb) | Composition and hydropathy | No | 6, 11, 22 | 0.803 ± 0.014 | 0.824 ± 0.012 | [Summary](04_svm_22/results/tables/6_1_cv_summary.tsv) · [Folds](04_svm_22/results/tables/6_1_cv_per_round.tsv) |
| [23](04_svm_23_pswm/README.md) | [Exploratory](04_svm_23_pswm/04_svm_23_pswm.ipynb) | Baseline | Yes | 6, 12, 23 | 0.850 ± 0.010 | 0.866 ± 0.008 | [Summary](04_svm_23_pswm/results/tables/6_1_cv_summary.tsv) · [Folds](04_svm_23_pswm/results/tables/6_1_cv_per_round.tsv) |
| [31](04_svm_31/README.md) | [Historical](04_svm_31/04_svm_31.ipynb) | Expanded | No | 8, 16, 31 | 0.858 ± 0.010 | 0.873 ± 0.009 | [Summary](04_svm_31/results/tables/6_1_cv_summary.tsv) · [Folds](04_svm_31/results/tables/6_1_cv_per_round.tsv) |
| [32](04_svm_32_pswm/README.md) | [Canonical procedure](04_svm_32_pswm/04_svm_32_pswm.ipynb) | Expanded | Yes | 8, 16, 32 | 0.887 ± 0.014 | 0.899 ± 0.012 | [Summary](04_svm_32_pswm/results/tables/6_1_cv_summary.tsv) · [Folds](04_svm_32_pswm/results/tables/6_1_cv_per_round.tsv) |

## What stayed constant?

All procedures used the same 8,146 training proteins and five outer folds. Each inner search evaluated 27 combinations of the three subset sizes, $C$ in 1, 4, 16 and $\gamma$ in 0.5/k, 1/k, 2/k. The mean MCC across four inner validations selected a combination for refitting on four folds. [Stage 04](../../docs/04_svm/README.md) explains the training-dependent composition window, Random Forest ranking, standardization and subset-specific PSWM. The [feature notes](../../docs/04_feature_candidates.md) describe the nine descriptors added to the baseline.

Values above are means ± SE across outer test folds. Every outer refit retained all available columns and used $n=22$. Each accession contributed one held-out prediction per procedure.

## Paired comparisons

| Change | Δ MCC | Δ F1 | Interpretation |
|---|---:|---:|---|
| 22 → 23 | +0.047 | +0.042 | Add PSWM to composition and hydropathy |
| 31 → 32 | +0.029 | +0.026 | Add PSWM to expanded descriptors |
| 22 → 31 | +0.055 | +0.049 | Expand sequence descriptors without PSWM |
| 23 → 32 | +0.037 | +0.033 | Expand sequence descriptors with PSWM |

Differences use unrounded fold means. Each comparison favored the larger set for both measures in all five folds. Settings were reselected for every procedure and training subsets overlap. These comparisons describe observed changes without formal significance testing or causal attribution.

### Pooled outer predictions

| Features | TP | FN | FP | TN | Evidence |
|---:|---:|---:|---:|---:|---|
| 22 | 723 | 158 | 152 | 7,113 | [Predictions](04_svm_22/results/tables/6_1_cv_predictions.tsv) · [Ranking](04_svm_22/results/tables/6_2_selected_features.tsv) |
| 23 | 765 | 116 | 122 | 7,143 | [Predictions](04_svm_23_pswm/results/tables/6_1_cv_predictions.tsv) · [Ranking](04_svm_23_pswm/results/tables/6_2_selected_features.tsv) |
| 31 | 762 | 119 | 103 | 7,162 | [Predictions](04_svm_31/results/tables/6_1_cv_predictions.tsv) · [Ranking](04_svm_31/results/tables/6_2_selected_features.tsv) |
| 32 | 788 | 93 | 84 | 7,181 | [Predictions](04_svm_32_pswm/results/tables/6_1_cv_predictions.tsv) · [Ranking](04_svm_32_pswm/results/tables/6_2_selected_features.tsv) |

The two PSWM procedures missed 42 and 26 fewer positives than their respective baselines. Their false positives fell by 30 and 19. Metrics from these pooled counts may differ from averages of fold metrics. The PSWM ranked first in each outer Random Forest that included it. Ranking does not measure a feature’s individual contribution to the SVM.

## Which files belong to the final analysis?

The [historical benchmark](04_svm_31/05_benchmarking_and_analysis_31.ipynb) preserves the previous 31-feature evaluation. The [canonical 04](../04_svm_method.ipynb) reuses the 32-feature CV evaluation. The [canonical 05](../05_benchmarking_and_analysis.ipynb) contains the final refit and benchmark. Inspection of the earlier benchmark informed adoption of the 32-feature set, so that comparison remains exploratory.

To inspect any variant, open its saved notebook and local results. For a separate reproduction, use the variant directory as the kernel working directory. See [paths and overwrite risks](../../docs/reproducibility.md).
