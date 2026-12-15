# Scientific guide

[Project overview](../README.md) · [Data dictionary](../data/README.md) · [Result index](../results/README.md) · [Execution order](../notebooks/README.md)

The project asks whether information about cleavage-site sequence preferences helps distinguish secretory signal peptides from other N-terminal regions. The stages below trace a protein from a reviewed database entry to a held-out classification.

| Question | Where to look |
|---|---|
| What counts as a positive or a negative? | [02a · Evidence and inclusion criteria](02a_data_collection/README.md) |
| What does redundancy reduction guarantee? | [02b · Clustering, sampling and folds](02b_data_preparation/README.md) |
| Which patterns motivate the predictors? | [02c · Lengths, composition, taxonomy and logos](02c_data_analysis/README.md) |
| How does a local sequence match become a binary prediction? | [03 · Matrix estimation and threshold selection](03_von_heijne/README.md) |
| What information can enter each fit? | [04 · Features and nested validation](04_svm/README.md) |
| Which errors persist after final training? | [05 · Benchmark and biological interpretation](05_benchmarking/README.md) |

## Reading the evidence

The tables in the [submitted manuscript (PDF)](../manuscript/LB2_Group10_manuscript.pdf) and [supplementary material (PDF)](../manuscript/LB2_Group10_supplementary.pdf) can be checked against the following records.

| Evidence | Repository source |
|---|---|
| Dataset composition, Table 2 | [Collected and prepared counts](02b_data_preparation/README.md) and [split records](../data/README.md) |
| Cross-validation by method, Tables 3 and S1–S2 | [von Heijne rounds](../results/tables/03/5_4_cv_per_round.tsv) and [SVM outer folds](../results/tables/04/6_1_cv_per_round.tsv) |
| Descriptor sets, Tables 4 and S3 | [Experiment comparison](../notebooks/experiments/README.md) |
| Benchmark, Table 5 | [Metrics](../results/tables/05/3_2_benchmark_metrics.tsv) and [predictions](../results/tables/05/3_1_benchmark_predictions.tsv) |
| Taxonomic errors, Table S4 | [Kingdom and organism counts](../results/tables/05/6_1_taxonomic_errors.tsv) |
| Descriptor definitions, Tables 1 and S5 | [Feature catalogue](../results/tables/04/6_2_feature_catalog.tsv) and [rationale and references](04_feature_candidates.md) |

For a critical reading, start with [limitations](limitations.md). For software, cache behavior and output paths, see [reproducibility](reproducibility.md). The [development notes](notes.txt) preserve an earlier stage of the project, including superseded grids and pending tasks. The canonical results are the 32-feature exports in 04 and 05.
