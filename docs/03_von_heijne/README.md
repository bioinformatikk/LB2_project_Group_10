# 03 · The von Heijne method

[Previous · Data analysis](../02c_data_analysis/README.md) · [Method notebook](../../notebooks/03_von_heijne_method.ipynb) · [Next · SVM](../04_svm/README.md)

A signal peptide often has a hydrophobic core followed by small residues near the cleavage bond. This classifier learns the residue preferences of aligned positive examples and asks how closely any N-terminal window matches them. The outcome is a protein-level prediction.

## Estimating the matrix

The notebook joins the [prepared FASTA and TSV files](../../data/prepared/) by accession and uses the training partition. Within a fit, only positives supply aligned contexts. For cleavage after one-based residue $c$, the Python slice `sequence[c - 13:c + 2]` takes the last 13 SP residues and the first two mature residues. The labels run from −13 to −1 and then +1, +2. Incomplete contexts are skipped. No training contexts were excluded in the five recorded rounds.

Let $N_{aj}$ count occurrences of canonical amino acid $a$ in column $j$ and let $A$ be the 20-residue alphabet. Each cell begins with a pseudocount of one. The position-specific probability matrix (PSPM) and the position-specific weight matrix (PSWM) are

$$
P_{aj}=\frac{N_{aj}+1}{\sum_{b\in A}(N_{bj}+1)},\qquad
q_a=\frac{f_a}{\sum_{b\in A} f_b},\qquad
W_{aj}=\ln\left(\frac{P_{aj}}{q_a}\right).
$$

The fixed Swiss-Prot percentages $f_a$ are recorded in [02c](../../notebooks/02c_data_analysis.ipynb) and in the matrix builder. A positive weight indicates enrichment relative to that background. The pseudocount keeps log odds finite. An unknown residue adds no observed count to its column and leaves the alignment intact.

[Round 1 matrix](../../results/figures/03/2_3_fold_1_pswm.pdf) shows the 20 × 15 weights estimated from folds 3–5. The [small worked example](../../notebooks/archive/03_von_heijne_example.ipynb) illustrates the calculation with eight positions.

## Scoring and threshold selection

For a sequence $x$, let $L=\min(90,|x|)$. With matrix columns numbered in alignment order, the score is

$$
S(x)=\max_{1\le s\le L-14}\sum_{j=1}^{15} W_{x_{s+j-1},j}.
$$

There are 76 complete windows for a sequence of at least 90 residues. Unknown residues contribute zero at their original positions. The scan records the first maximizing start, using one-based coordinates. A high score is evidence for an SP-like context. The best start is not an experimentally determined cleavage site.

The classifier calls a protein positive when $S(x)\geq\theta$. On the validation fold, the notebook evaluates precision and recall at the observed score thresholds and selects the first maximum of $F_1=2PR/(P+R)$, with zero used when the denominator vanishes. It omits the terminal precision–recall point without a threshold. The test fold has no role in this choice.

[Validation scores](../../results/figures/03/3_2_fold_1_validation_scores.pdf) show overlap between the classes. The [round 1 precision–recall curve](../../results/figures/03/4_4_fold_1_precision_recall.pdf) and [curves across rounds](../../results/figures/03/5_9_cv_validation_precision_recall.pdf) show the operating-point trade-off.

## Rotating 3/1/1 validation

Each row uses three folds to estimate a new matrix, the next fold after the test fold (wrapping at five) to select the F1 threshold, and the test fold for evaluation. The matrix remains fixed between validation and testing within a round.

| Test | Fit folds | Validation | Contexts | Threshold | Test MCC | Test F1 |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 3, 4, 5 | 2 | 528 | 5.834 | 0.637 | 0.677 |
| 2 | 1, 4, 5 | 3 | 529 | 6.249 | 0.655 | 0.693 |
| 3 | 1, 2, 5 | 4 | 529 | 6.519 | 0.732 | 0.761 |
| 4 | 1, 2, 3 | 5 | 529 | 6.350 | 0.635 | 0.675 |
| 5 | 2, 3, 4 | 1 | 528 | 5.556 | 0.677 | 0.709 |

The [round records](../../results/tables/03/5_4_cv_per_round.tsv) and [summary](../../results/tables/03/5_5_cv_summary.tsv) give **MCC 0.667 ± 0.018** and **F1 0.703 ± 0.016** (mean ± SE). The [metric plot](../../results/figures/03/5_6_cv_metrics.pdf) summarizes fold variation. The [pooled confusion matrix](../../results/figures/03/5_7_cv_confusion_matrix.pdf) counts each training protein once. Strong hydrophobic matches in negatives limit specificity.

## Relationship to later stages

[04](../04_svm/README.md) uses the continuous scoring rule and estimates its own matrices. [05](../05_benchmarking/README.md) selects a new threshold and refits the [final matrix](../../results/tables/05/1_3_von_heijne_matrix.tsv) for benchmarking. No single CV round supplies the final predictor.

For reproduction, run 03 from `notebooks/` with the saved prepared files. It writes [two tables](../../results/tables/03/) and [six figures](../../results/figures/03/). The 02c alignment files are unnecessary. See [reproducibility](../reproducibility.md).

**Reference.** von Heijne (1986). *A new method for predicting signal sequence cleavage sites.* Nucleic Acids Research 14, 4683–4690. The notebook specifies the project’s window, smoothing and validation choices.
