# Scientific limitations

[Scientific guide](README.md) · [Results](../results/README.md) · [Reproducibility](reproducibility.md)

## What the partitions control

- **Residual similarity.** MMseqs2 clustered full proteins within each class. The coverage rule can miss shared domains and short N-terminal segments. Positive and negative sequences were clustered separately, so cross-class redundancy remains possible. The [saved partitions](../data/README.md) do not guarantee family, organism or evolutionary independence.
- **Selection and labels.** Reviewed proteins with experimental evidence represent a selected population. A negative has no annotated SP under the collection criteria. Incomplete annotations can affect both the class label and the TM flag. One accepted signal end per positive cannot represent every alternative cleavage site.
- **Class and taxonomic imbalance.** Negatives outnumber positives by about eight to one. The two classes also differ in lineage composition. Performance may change at other prevalences or in poorly represented taxa. The [error table](../results/tables/05/6_1_taxonomic_errors.tsv) gives class-specific sample sizes. A blank rate indicates a zero class denominator.

## What the predictors measure

The project evaluates presence of an SP. The maximum-scoring window is not a validated cleavage-site prediction. Fixed windows of 5, 40 and 90 residues and the training-derived composition length (22 in the final model) can miss relevant context or include part of the mature protein. A hydrophobic TM segment can score highly even when no signal is annotated.

The [SVM search](04_svm/README.md) compares only three ranked subset sizes, three values of $C$ and three kernel-width factors. All five canonical outer fits selected the largest candidate. The search did not test arbitrary subsets, a one-standard-error rule or class-weighted alternatives. Impurity-based Random Forest rankings depend on the predictors available and their correlations. They cannot establish that an individual descriptor is necessary for the SVM.

PSWM fitting excludes validation, outer test and benchmark proteins for the corresponding fit. A fitting positive can still contribute its own annotated context to the matrix used for its training score. Training scores are therefore subject to self-inclusion. The shared sequence cache does not contain these supervised scores.

## What the comparisons support

The two methods use the same test partitions with different estimation procedures. Von Heijne fits its CV matrix on three folds and selects a threshold on one. The SVM selects parameters internally and refits on four. Procedure differences include training size and selection criterion. Descriptor comparisons also involve reselection of settings.

The 31-feature benchmark had been inspected when the group chose the 32-feature predictor. The benchmark remained outside model fitting and hyperparameter search, yet it informed the choice between procedures. The [historical comparison](05_benchmarking/README.md) is exploratory. A new external evaluation would be needed to assess that choice independently.

Training subsets overlap across CV rounds. The reported SE is the sample standard deviation of five fold scores divided by $\sqrt{5}$. It describes variation across those folds. No formal significance test was performed. Agreement between CV and benchmark estimates does not rule out overfitting or bias common to the two splits.
