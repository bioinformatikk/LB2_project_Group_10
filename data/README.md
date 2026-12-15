# Protein datasets

[Project](../README.md) · [Collection criteria](../docs/02a_data_collection/README.md) · [Preparation](../docs/02b_data_preparation/README.md) · [Reproducibility](../docs/reproducibility.md)

The saved UniProtKB/Swiss-Prot snapshot contains reviewed, non-fragment eukaryotic proteins with protein-level evidence. A positive has a qualifying experimentally supported signal peptide (SP). A negative has experimental localization evidence in one of six selected compartments and no annotated signal peptide. The class comes from the source file. Modelling notebooks assign **1 to SP and 0 to negative**.

## Sequence and metadata pairs

| Stage | Class | Records | Sequence | Metadata |
|---|---|---:|---|---|
| Collected | Positive | 2,957 | [FASTA](collected/positive_dataset.fasta) | [TSV](collected/positive_dataset.tsv) |
| Collected | Negative | 20,974 | [FASTA](collected/negative_dataset.fasta) | [TSV](collected/negative_dataset.tsv) |
| Prepared | Positive | 1,102 | [FASTA](prepared/positive_dataset.fasta) | [TSV](prepared/positive_dataset.tsv) |
| Prepared | Negative | 9,082 | [FASTA](prepared/negative_dataset.fasta) | [TSV](prepared/negative_dataset.tsv) |

FASTA headers contain the accession after `>`. The paired tab-separated table has a header and one row per protein. Use `accession` as the join key. Both collected and prepared FASTAs contain full protein sequences, including any non-canonical residues. The prepared files contain both splits.

| Column | Where present | Meaning |
|---|---|---|
| `accession` | All | Primary UniProtKB accession |
| `organism` | All | Scientific organism name in the source entry |
| `kingdom` | All | Lineage group assigned as Metazoa, Fungi, Viridiplantae or Other |
| `length` | All | Full sequence length in residues |
| `cleavage_pos` | Positives | One-based last SP residue. Cleavage follows this position. |
| `has_tm_in_90` | Negatives | `True` if an annotated transmembrane feature starts at or before position 90, otherwise `False`. Used for error analysis. |
| `split` | Prepared | `training` or `benchmarking` |
| `cv_fold` | Prepared | Integer 1–5 for training, empty for benchmarking |

## Which files to use

[Preparation](../notebooks/02b_data_preparation.ipynb) clusters classes separately. Its temporary `mmseqs2/` directory is excluded from Git. The prepared tables preserve the exact membership of 8,146 training proteins (881 SP) and 2,038 benchmark proteins (221 SP). A blank fold is intentional. Do not assign benchmark proteins to training folds.

[Training](analysis/training_cleavage_sites.fasta) and [benchmark](analysis/benchmarking_cleavage_sites.fasta) alignments in `analysis/` are positive-only windows for the 02c logos. For an SP ending at $c$, the window spans residues $c-12$ through $c+2$ inclusive, labelled −13 through −1 and +1 through +2 relative to cleavage. Each model fit reconstructs its own training contexts from the prepared files.

A new API query can return different records. The saved files are the reference for the [reported results](../results/README.md).
