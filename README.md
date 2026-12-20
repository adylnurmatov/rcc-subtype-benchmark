# rcc-subtype-benchmark

Code and results for **"A Leakage-Free Benchmark of Renal Cell Carcinoma Subtype Classifiers on TCGA RNA-seq with Pathology-Revised Labels"**
(Adyl Nurmatov, Mekia Shigute Gaso, Ala-Too International University, 2026).

Archived release: [doi:10.5281/zenodo.25446489](https://doi.org/10.5281/zenodo.25446489)

## What is here

| Path | Content |
|---|---|
| `rcc_subtype_benchmark.ipynb` | The complete analysis (Google Colab): data download from the NCI GDC, all models, protocols A–E, statistics, figures |
| `gdc_manifest.txt` | GDC file manifest of the 1,024 STAR-Counts files (id, filename, md5, size); usable with `gdc-client download -m gdc_manifest.txt` |
| `results/` | All tables produced by the notebook (summary with 95% CIs, per-repeat and per-fold results, statistical tests, per-class recall, confusion matrices, revised-label analysis, GDC release info) |

## Data

* Source: NCI Genomic Data Commons, projects TCGA-KIRC, TCGA-KIRP, TCGA-KICH; data type *Gene Expression Quantification*; workflow *STAR – Counts*; values `fpkm_unstranded`, transformed as log2(FPKM+1).
* GDC **Data Release 46.0** (August 10, 2026), queried on **2026-12-19** (`results/gdc_status.json`).
* 1,024 samples × 60,660 genes (the dimensions of UCI data set 892): 893 primary tumours, 129 solid tissue normal, 2 additional new primary tumours (1 KIRC, 1 KIRP); 889 patients, 57 tissue source sites (`results/sample_counts.csv`, `results/metadata.csv`).
* Pathology-revised labels (protocol E): Table S1 of Ricketts et al., *Cell Reports* 23(1):313–326.e5, 2018 (CC BY). The labels used are in `results/revised_labels_used.csv`.

## Methods and protocols

Published methods (re-implemented): Wang 2017, Khatibi 2022, Zararsız 2017, Marquardt 2021 (three-class) and Panwoon 2024 (binary ccRCC vs non-ccRCC, protocol C only).
Reference models: **LR-1000** (L2 logistic regression on 1,000 genes selected inside training) and a **balanced ensemble** (LR + RBF-SVM + extremely randomised trees). Training-label cleaning is evaluated only in the ablation.

* **A** – 893 tumours, 5-fold CV grouped by patient, 10 repetitions (95% CIs)
* **B** – whole hospitals held out (4 folds), 5 different hospital-to-fold assignments
* **C** – the setting of each original study
* **D** – ablation
* **E** – pathology-revised labels

Statistics: corrected resampled t-test (Nadeau & Bengio 2003) and exact McNemar test, with Holm adjustment within each family of comparisons (`results/tests.csv`, columns `*_holm`). After adjustment no corrected t-test is significant.

## Main results (protocol A, accuracy, mean [95% CI])

| Method | Accuracy | Balanced accuracy |
|---|---|---|
| LR-1000 | 95.5 [95.2, 95.7] | 94.4 |
| Balanced ensemble | 95.4 [95.1, 95.6] | 94.4 |
| Zararsız 2017 | 94.5 [94.4, 94.7] | 93.7 |
| Wang 2017 | 94.5 [94.3, 94.6] | 93.5 |
| Khatibi 2022 | 94.3 [94.1, 94.6] | 93.1 |
| Marquardt 2021 | 93.9 [93.6, 94.1] | 92.7 |

With pathology-revised labels, accuracy on the 833 retained tumours rises by 0.6–1.2 points for every method (95.9–97.1%).

## How to run

Open `rcc_subtype_benchmark.ipynb` in Google Colab → *Runtime → Run all*. Download ≈ 15–30 min, analysis ≈ 30–50 min on the free CPU.
Section 11 asks for Table S1 of Ricketts et al. 2018 (Excel, from https://doi.org/10.1016/j.celrep.2018.03.075, Supplemental Information); cancel the upload to skip it.
Locally: `pip install -r requirements.txt` and run the notebook with Jupyter.

## Citation

See `CITATION.cff`.

## License

MIT (code). TCGA data are subject to the NCI GDC data use policies.
