# Historical 31-feature SVM baseline

These notebooks and results preserve the canonical 31-feature workflow before the 32-feature SVM + PSWM promotion on 10 December 2026.

- [04: nested cross-validation](04_svm_31.ipynb): saved execution and outputs under `results/tables/` and `results/figures/`.
- [05: final training and benchmarking](05_benchmarking_and_analysis_31.ipynb): saved execution, predictor and outputs under `results/tables/benchmarking/` and `results/figures/benchmarking/`.

Result files retain their original bytes. Notebook paths were adjusted so rerunning an archived workflow writes inside this folder; printed paths in saved outputs reflect the original execution. The current canonical notebooks are [04](../../04_svm_method.ipynb) and [05](../../05_benchmarking_and_analysis.ipynb). The 32-feature promotion followed benchmark inspection, so the comparison informing this choice remains exploratory.
