# rcc-subtype-benchmark

Code and results for **"A Leakage-Free Benchmark of Renal Cell Carcinoma Subtype Classifiers on TCGA RNA-seq with Pathology-Revised Labels"**
(Adyl Nurmatov, Mekia Shigute Gaso, Ala-Too International University, 2026).

Version 1.2.0 (this version, [doi:10.5281/zenodo.25471295](https://doi.org/10.5281/zenodo.25471295)) accompanies the revised paper. Earlier versions are archived on Zenodo: 1.0.0 [doi:10.5281/zenodo.25446489](https://doi.org/10.5281/zenodo.25446489), 1.1.0 [doi:10.5281/zenodo.25457222](https://doi.org/10.5281/zenodo.25457222); all versions are listed on the same Zenodo record.

## What is here

| Path | Content |
|---|---|
| `rcc_subtype_benchmark.ipynb` | The complete analysis (Google Colab): data download from the NCI GDC, all models, protocols A–F, statistics, error analysis, figures |
| `rcc_external_cptac.ipynb` | Companion notebook: the external check on CPTAC-3 (section 14 of the main notebook) with a download that retries until all 261 files are present; its tables replace `results/external_*.csv` |
| `gdc_manifest.txt` | GDC file manifest of the 1,024 STAR-Counts files (id, filename, md5, size); usable with `gdc-client download -m gdc_manifest.txt` |
| `results/` | All tables produced by the notebook (summary with corrected 95% CIs, per-repeat and per-fold results, statistical tests, per-class recall, predictions, label cleaning, revised-label analysis, error profile, TPM check, external cohort, GDC release info) |

## Data

* Source: NCI Genomic Data Commons, projects TCGA-KIRC, TCGA-KIRP, TCGA-KICH; data type *Gene Expression Quantification*; workflow *STAR – Counts*; values `fpkm_unstranded`, transformed as log2(FPKM+1).
* GDC **Data Release 46.0** (August 10, 2026), queried on 2026-12-19 and again on **2026-12-20** for this version; the re-run reproduced every number (`results/gdc_status.json`).
* Normalisation check: two repetitions of protocol A on log2(TPM+1) (`results/summary_tpm.csv`).
* 1,024 samples × 60,660 genes (the dimensions of UCI data set 892): 893 primary tumours, 129 solid tissue normal, 2 additional new primary tumours (1 KIRC, 1 KIRP); 889 patients, 57 tissue source sites (`results/sample_counts.csv`, `results/metadata.csv`).
* Pathology-revised labels (protocol E): Table S1 of Ricketts et al., *Cell Reports* 23(1):313–326.e5, 2018 (CC BY). The labels used are in `results/revised_labels_used.csv`; descriptive columns used in the error analysis are in `results/ricketts_extra.csv`.
* Tumour purity: ABSOLUTE calls of the TCGA PanCanAtlas (GDC file 4f277128-f793-4354-a13d-30cc7fe9f6b5).
* External cohort (protocol F): all 261 CPTAC-3 primary kidney tumours from the GDC, same STAR pipeline (`results/external_*.csv`, produced by `rcc_external_cptac.ipynb`; the predictions for the 216 tumours of the first run were identical).

## Methods and protocols

Published methods (re-implemented): Wang 2017, Khatibi 2022, Zararsız 2017, Marquardt 2021 (three-class) and Panwoon 2024 (binary ccRCC vs non-ccRCC, protocol C only).
Reference models: **LR-1000** (L2 logistic regression on 1,000 genes selected inside training) and a **balanced ensemble** (LR + RBF-SVM + extremely randomised trees). Training-label cleaning is evaluated only in the ablation.

* **A** – 893 tumours, 5-fold CV grouped by patient, 10 repetitions (95% CIs corrected for overlapping training sets, Nadeau & Bengio 2003)
* **B** – whole hospitals held out (4 folds), 5 different hospital-to-fold assignments
* **C** – the setting of each original study (not leakage-free by design: splits not grouped by patient, as in the originals)
* **D** – ablation
* **E** – pathology-revised labels: three arms on identical folds (train/test on project labels; train on project, test on revised; train/test on revised)
* **F** – external CPTAC-3 kidney tumours

Splits of repetition *r* use seed *r*; all models use seed 0.

Statistics: corrected resampled t-test (Nadeau & Bengio 2003) and exact McNemar test, with Holm adjustment within each family of comparisons (`results/tests.csv`, columns `*_holm`). After adjustment no corrected t-test is significant.

## Main results (protocol A, accuracy, mean [corrected 95% CI])

| Method | Accuracy | Balanced accuracy |
|---|---|---|
| LR-1000 | 95.5 [94.1, 96.9] | 94.4 |
| Balanced ensemble | 95.4 [94.0, 96.8] | 94.4 |
| Zararsız 2017 | 94.5 [93.0, 96.1] | 93.7 |
| Wang 2017 | 94.5 [93.0, 95.9] | 93.5 |
| Khatibi 2022 | 94.3 [92.6, 96.0] | 93.1 |
| Marquardt 2021 | 93.9 [92.1, 95.6] | 92.7 |

On the 833 retained tumours and identical folds, revised labels in training and test raise accuracy by 0.4–1.0 points (95.9–97.1%), not significantly for any single method; changing only the test labels changes it by −0.3 to +0.7 points.

## How to run

Open `rcc_subtype_benchmark.ipynb` in Google Colab → *Runtime → Run all* (about 2 hours on the free CPU). The notebook works in a Google Drive folder (`MyDrive/rcc_benchmark`, set `USE_DRIVE = False` to disable), saves downloads and finished protocols there, and continues where it stopped after a disconnect.
Section 11 asks for Table S1 of Ricketts et al. 2018 (Excel, from https://doi.org/10.1016/j.celrep.2018.03.075, Supplemental Information); cancel the upload to skip it.
Locally: `pip install -r requirements.txt` and run the notebook with Jupyter.

## Citation

See `CITATION.cff`.

## License

MIT (code). TCGA data are subject to the NCI GDC data use policies.
