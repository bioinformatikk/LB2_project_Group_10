# 02a · Data collection

[Scientific guide](../README.md) · [Collection notebook](../../notebooks/02a_data_collection.ipynb) · [Next · Preparation](../02b_data_preparation/README.md)

The classification target is a cleavable secretory signal peptide (SP) in a eukaryotic protein. Collection combines protein-level evidence with feature-specific or localization evidence. These criteria answer different questions about the existence of the protein and the confidence in its label.

## Retrieval and label definitions

The notebook queries the UniProtKB REST search endpoint `https://rest.uniprot.org/uniprotkb/search` and follows paginated JSON responses in batches of 500. Both queries restrict the search to Swiss-Prot entries using the following expression.

```text
(reviewed:true) AND (fragment:false) AND (taxonomy_id:2759)
AND (existence:1) AND (length:[40 TO *])
```

**Positives.** The query adds `AND (ft_signal_exp:*)`. For each entry, the parser takes the first `Signal` feature that satisfies all of the following conditions.

- Its description does not contain `Not cleaved`.
- Its end has a numeric value of at least 14 and its modifier is not `UNKNOWN`.
- Evidence for that feature includes `ECO:0000269`.

The one-based end becomes `cleavage_pos`. For a value of 22, residues 1–22 form the annotated SP and residue 23 begins the mature sequence. This operational definition retains one qualifying annotation per protein. The exported table does not encode alternative sites or every coordinate qualifier.

**Negatives.** The query excludes `ft_signal:*` and requires at least one experimental subcellular localization term through `cc_scl_term_exp`. The terms are joined by OR.

| Location | UniProt ID | Location | UniProt ID |
|---|---|---|---|
| Cytosol | SL-0091 | Mitochondrion | SL-0173 |
| Nucleus | SL-0191 | Plastid | SL-0209 |
| Peroxisome | SL-0204 | Cell membrane | SL-0039 |

The parser rejects any remaining entry with a `Signal` feature, regardless of evidence. A negative label therefore reflects the available annotations. An unannotated signal cannot be ruled out.

## Why keep membrane proteins?

Both membrane anchors and SPs can contain a hydrophobic N-terminal region. Removing membrane proteins would remove a biologically important source of false positives. For negatives, `has_tm_in_90` records whether any annotated `Transmembrane` feature has a known start at position 90 or earlier. [Stage 05](../05_benchmarking/README.md) uses this flag to stratify errors. The classifiers never receive the flag as a feature.

## Saved collection

| Class | Retrieved | Excluded | Retained | Exports |
|---|---:|---:|---:|---|
| SP | 2,972 | 15 | 2,957 | [FASTA](../../data/collected/positive_dataset.fasta) · [TSV](../../data/collected/positive_dataset.tsv) |
| Negative | 20,974 | 0 | 20,974 | [FASTA](../../data/collected/negative_dataset.fasta) · [TSV](../../data/collected/negative_dataset.tsv) |

Use these files to reproduce the project from the collected snapshot. Running 02a from `notebooks/` queries a live database and rewrites both pairs. Database updates may change membership and annotations. See the [data dictionary](../../data/README.md) and [reproduction guide](../reproducibility.md).

**Source.** The UniProt Consortium (2025). *UniProt: the Universal Protein Knowledgebase.* Nucleic Acids Research 53, D609–D617. The notebook preserves the complete query strings and filtering functions.
