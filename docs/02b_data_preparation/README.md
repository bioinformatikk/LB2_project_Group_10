# 02b · Redundancy reduction and partitions

[Previous · Collection](../02a_data_collection/README.md) · [Preparation notebook](../../notebooks/02b_data_preparation.ipynb) · [Next · Data analysis](../02c_data_analysis/README.md)

Closely related proteins can make held-out prediction easier. Before assigning splits, the notebook clusters the positive and negative [collected FASTA files](../../data/collected/) in separate MMseqs2 runs. The resulting dataset is **redundancy-reduced**.

## From clusters to representatives

Both runs use MMseqs2 18.8cc5c and the same options.

| Operation | Setting | Interpretation |
|---|---|---|
| Cluster sequences | `easy-cluster` | Run on full proteins within one class |
| Minimum identity | `--min-seq-id 0.3` | 30% sequence identity threshold |
| Coverage | `-c 0.4 --cov-mode 0` | Require alignment coverage of at least 40% of both sequences |
| Cluster assignment | `--cluster-mode 1` | Connected components, including transitive links |

The notebook reads one MMseqs2 representative per cluster from `positive_rep_seq.fasta` and `negative_rep_seq.fasta` in the local `data/mmseqs2/` working directory. It joins those accessions to the collected metadata. It does not choose representatives using cleavage positions or TM status.

## Partitioning

A single Python `random.Random(13)` generator shuffles representative accession lists, first positives and then negatives. For each class the first 80% rounded down go to training. The remainder form the benchmark. Each shuffled training list is distributed round-robin across folds 1–5. The same seed alone cannot recover the partition if the input order or representatives change.

| Population | SP | Negative | Total |
|---|---:|---:|---:|
| Collected | 2,957 | 20,974 | 23,931 |
| Representatives | 1,102 | 9,082 | 10,184 |
| Training | 881 | 7,265 | 8,146 |
| Benchmarking | 221 | 1,817 | 2,038 |
| Training fold 1 | 177 | 1,453 | 1,630 |
| Each of training folds 2–5 | 176 | 1,453 | 1,629 |

Only about 11% of training proteins are positive. Reporting errors by class and using MCC for SVM selection help interpret performance under this imbalance. The five folds are shared by both methods, which assign them different roles.

## Reuse and scope

The [positive](../../data/prepared/positive_dataset.tsv) and [negative](../../data/prepared/negative_dataset.tsv) tables are the authoritative split records. Their matching [positive](../../data/prepared/positive_dataset.fasta) and [negative](../../data/prepared/negative_dataset.fasta) FASTA files contain both splits. Benchmark rows have no fold.

Clustering within each class leaves cross-class similarity uncontrolled. Whole-protein coverage rules can also miss local N-terminal matches. A connected component may contain members related through intermediates. These partitions do not guarantee separation by family or species. See [limitations](../limitations.md).

To reconstruct the preparation, run 02b from `notebooks/` with the collected snapshot and MMseqs2 on the kernel path in a [separate copy](../reproducibility.md). For downstream evaluation, use the saved partitions directly.

**Reference.** Steinegger and Söding (2017). *MMseqs2 enables sensitive protein sequence searching for the analysis of massive data sets.* Nature Biotechnology 35, 1026–1028.
