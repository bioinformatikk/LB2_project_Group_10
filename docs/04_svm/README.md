# 04 · SVM classification with a training-fitted PSWM

[Previous · von Heijne](../03_von_heijne/README.md) · [Canonical notebook](../../notebooks/04_svm_method.ipynb) · [Next · Final training](../05_benchmarking/README.md)

The SVM combines a local cleavage-context score with sequence properties that distinguish a hydrophobic signal from other N-terminal regions. Stage 04 estimates the performance of the **selection and fitting procedure** on the 8,146 [training proteins](../../data/README.md). Stage 05 chooses the settings for the final exported predictor.

## What the classifier sees

| Family | Columns | Computation and rationale |
|---|---:|---|
| Amino-acid composition | 20 | Fraction of each canonical residue among canonical residues in the first $n$ positions. Captures overall enrichment and depletion. |
| Kyte–Doolittle hydropathy | 2 | Maximum and mean of five-residue window means within residues 1–40. Separates peak strength from average hydrophobicity. |
| N-terminal charge | 1 | K and R count +1, D and E count −1. Divide the sum by the canonical count in the first five positions. This approximates charge near the start of the signal. |
| Chou–Fasman helix propensity | 2 | Mean and maximum of a five-residue profile over positions 1–40. Describes local helical preference. |
| Zhao–London transmembrane tendency | 2 | Mean and maximum over 19-residue windows within positions 1–40. Describes compatibility with a membrane-spanning segment independently of the annotation flag. |
| Regional organization | 4 | Location and extent of hydrophobicity, small residues after the peak and local compatibility with a cleavage motif. |
| PSWM | 1 | Maximum complete 15-residue window score in the first 90 residues. Captures position-specific preferences learned from fitting positives. |

The composition length is $n=\lceil\operatorname{median}(c_i)\rceil$, using only positive cleavage positions from the current fitting subset. Each scored protein uses that same $n$. Profiles use complete windows, keeping unknown positions in place and averaging known values within a window. Missing windows are omitted from profile summaries.

The regional descriptors encode the order of the hydrophobic core and the possible cleavage region.

1. The peak is the one-based center of the first maximum hydropathy window.
2. The longest run of $r$ consecutive windows with positive mean hydropathy spans $r+4$ residues. No such run gives zero.
3. The post-peak fraction counts A, G and S among canonical residues in the next five positions after the peak window, stopping at position 40. An empty region gives zero.
4. Candidate bonds run from the end of the peak window through residue 40, provided a following residue exists. Each canonical pair scores 0.5 for each of −3 and −1 occupied by A, C, G, S or T. Keep the maximum, or zero without a valid pair. This fixed rule requires no annotated site.

See the [feature catalogue](../../results/tables/04/6_2_feature_catalog.tsv), [scientific rationale and sources](../04_feature_candidates.md) and [training-only profile exploration](../../notebooks/04_feature_exploration.ipynb). The propensity scores are sequence summaries, without a structural or topological assignment.

## Fold-specific PSWM estimation and data leakage prevention

The [PSWM construction](../03_von_heijne/README.md) uses both class membership and annotated cleavage locations. Fitting one matrix on all positives before CV would allow held-out annotations to influence the features being evaluated. Instead, `prepare_feature_pair` fits a matrix on the current training positives and applies it to both sides of that split. The SVM receives the continuous maximum score, without the von Heijne decision threshold.

| Fit | Source of positive contexts | Scored outside the fit |
|---|---|---|
| Inner selection in 04 | Three training folds | One inner validation fold |
| Outer refit in 04 | All four non-test folds | One outer test fold |
| Final selection in 05 | Four training folds per validation split | One validation fold |
| Final refit in 05 | All 881 training positives | The 2,038 benchmark proteins |

For feature calculation, a held-out protein supplies only its sequence. Labels are used separately to evaluate predictions, including validation scores for selecting settings. The training positives themselves can contribute to the matrix used to compute their own training features. There is **no individual cross-fitting within the fitting subset**. This distinction matters when comparing training and held-out score distributions.

Inspect the contexts for [test fold 1 with validation fold 2](../../results/tables/04/pswm/inner_test_1_validation_2_training_contexts.tsv), the [outer refit for fold 1](../../results/tables/04/pswm/outer_test_1_training_contexts.tsv) and the [all-training refit](../../results/tables/05/pswm/final_svm_training_contexts.tsv). Excluding held-out folds during estimation addresses leakage within these fits. The [benchmark-informed choice of descriptor set](../limitations.md) is a separate issue.

## Ranking, scaling and the decision function

For each fitting subset, a Random Forest of 500 trees (`random_state=0`) ranks features by impurity reduction. For a node $t$ with Gini impurity $G_t$, child nodes $l,r$ and weighted sample counts $w$, the contribution is proportional to

$$
w_t G_t-w_l G_l-w_r G_r,\qquad G_t=1-\sum_c p_{tc}^2.
$$

Here $p_{tc}$ is the class proportion at the node. Reductions are accumulated by feature and normalized across the forest. The top $k$ features enter a `StandardScaler` fitted to the training rows. The same ordered columns, means and scales transform held-out rows. RF importance describes the ranking model. Correlated predictors can share importance, and a high rank does not establish necessity for the SVM.

For standardized vectors $z_i$ and class signs $y_i\in\{-1,+1\}$, the soft-margin SVM balances the margin against penalized violations using

$$
\min_{w,b,\xi}\ \frac{1}{2}\lVert w\rVert^2+C\sum_i\xi_i
\quad\text{subject to}\quad
y_i\left(w^\top\phi(z_i)+b\right)\geq 1-\xi_i,\quad \xi_i\geq0.
$$

The radial basis function kernel is $K(z,z')=\exp(-\gamma\lVert z-z'\rVert^2)$. Larger $C$ penalizes violations more heavily. Larger $\gamma$ makes similarity decay faster with distance. The notebook uses `SVC` with its class prediction rule and stores labels as 0 and 1.

## Nested cross-validation

```mermaid
flowchart TD
    A["Choose one of five outer test folds"] --> B["Four development folds"]
    A --> T["Reserve outer test fold"]
    B --> C["Rotate four inner splits"]
    C --> D["Fit n, PSWM and RF ranking on three folds"]
    D --> E["Scale and fit each candidate on the same three folds"]
    C --> V["One inner validation fold"]
    E --> F["Evaluate MCC on the validation fold"]
    V --> F
    F --> G["Select the highest mean MCC across four validations"]
    G --> H["Refit n, PSWM, ranking, scaler and SVM on all four folds"]
    B --> H
    H --> I["Predict the outer test fold"]
    T --> I
    I --> J["Save predictions and metrics for this outer round"]
```

With $D$ available columns, the grid uses $k\in\{\lceil D/4\rceil,\lceil D/2\rceil,D\}$, $C\in\{1,4,16\}$ and $\gamma\in\{0.5/k,1/k,2/k\}$. For $D=32$ the candidate sizes are 8, 16 and 32. Each split shares its fitted feature transformation and ranking across 27 candidates. The first maximum in grid order breaks a tie. Five outer rounds give [540 inner evaluations](../../results/tables/04/6_2_inner_scores.tsv). The worked example and single-round illustrations do not add folds to the estimate.

### Outer test results

| Test fold | n | k | C | γ | MCC | F1 |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 22 | 32 | 16 | 0.015625 | 0.860 | 0.875 |
| 2 | 22 | 32 | 1 | 0.03125 | 0.882 | 0.892 |
| 3 | 22 | 32 | 4 | 0.015625 | 0.924 | 0.933 |
| 4 | 22 | 32 | 4 | 0.015625 | 0.857 | 0.872 |
| 5 | 22 | 32 | 4 | 0.03125 | 0.914 | 0.923 |

[Per-fold records](../../results/tables/04/6_1_cv_per_round.tsv) yield **MCC 0.887 ± 0.014** and **F1 0.899 ± 0.012** ([mean ± SE](../../results/tables/04/6_1_cv_summary.tsv)). Each protein has one [outer prediction](../../results/tables/04/6_1_cv_predictions.tsv). All five refits kept the full set. The PSWM score ranked first in each [outer forest](../../results/tables/04/6_2_selected_features.tsv). The grid did not evaluate every possible subset.

## Reproduction and provenance

The canonical notebook and exports reuse the [32-feature experiment](../../notebooks/experiments/04_svm_32_pswm/README.md). Both directories document a single evaluation. Run 04 from `notebooks/` in a separate copy. It reads prepared data directly and writes [tables and fit-specific matrices](../../results/tables/04/) and [figures](../../results/figures/04/). The [cache guide](../reproducibility.md) explains why the PSWM is absent from the shared feature tables.

**Method references.** Breiman (2001), *Random forests*. Cortes and Vapnik (1995), *Support-vector networks*. Pedregosa et al. (2011), *Scikit-learn: Machine Learning in Python*. See also the [four-procedure comparison](../../notebooks/experiments/README.md).
