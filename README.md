# Group 7 — Beyond Raw Denial Rates (2024 HMDA)

**Big Data Analysis · Deliverable 3: Code and Reproducibility**
**Group:** Hoang Thi Mai Anh (11230731), Nguyen Linh Anh (11230732), Do Thi Khanh Ly (11230761).
**Institution:** National Economics University, Hanoi, Viet Nam.
**Reporting year:** 2024.

This repository is a **submission snapshot**: the stage notebooks, the saved results of the notebook runs and the
figures used in the report. The model outputs have **not** been recomputed while packaging. `report.pdf` is the
final 10-page report supplied by the authors.

## 1. Directory structure

```text
.
├── README.md
├── requirements.txt          # Python package versions used in the recorded runs
├── report.pdf                # final report (ACM format)
├── src/                      # nine stage notebooks (eight stages)
│   ├── 00_ingest_csv_to_parquet.ipynb
│   ├── 01_clean_pandas.ipynb
│   ├── 01_clean_pyspark.ipynb
│   ├── 02_rq1_pandas.ipynb
│   ├── 03_benchmark.ipynb
│   ├── 04_rq2_pandas.ipynb
│   ├── 05_rq2_pyspark_check.ipynb
│   ├── 06_rq3_diagnostic.ipynb
│   └── 07_rq4_predictive.ipynb
├── results/                  # saved CSV/JSON outputs of the notebooks
│   ├── cleaning/             # dataset facts and the Pandas and Spark cleaning logs
│   ├── rq1/                  # RQ1 tables (state, region, metro, loan type, MSA, funnel)
│   ├── rq1_rq2_pandas/       # RQ1/RQ2 analysis tables, data-quality tables, Pandas-vs-Spark correctness
│   ├── rq2_spark/            # Spark check of the RQ2 tables
│   ├── rq3/                  # direct standardization, bootstrap, CLTV/LEI sensitivity, correctness checks
│   ├── rq4/                  # model metrics, bootstrap, split summary, run manifest
│   └── benchmark/            # per-run timings, summary, correctness, environment
└── figures/
    ├── benchmark/            # benchmark.png (all five configurations, report Figure F1)
    └── report_panels/        # figures used in the report (Figures 1-6, B1-B4, C1-C2)
```

## 2. Data source and acquisition

The data source is the **2024 public Loan/Application Register (LAR)** published by the Federal Financial
Institutions Examination Council (FFIEC) and the Consumer Financial Protection Bureau (CFPB).

- Publication page: https://ffiec.cfpb.gov/data-publication/2024
- Field definitions: https://ffiec.cfpb.gov/documentation/publications/loan-level-datasets/lar-data-fields
- Instructor-provided ZIP: `2024_public_lar_one_year_csv.zip` (uncompressed CSV: 12,259,199 rows, 99 variables,
  4,636,628,799 bytes; recorded in `results/cleaning/dataset_facts.json`).
- Group Drive folder (code and validated results): https://drive.google.com/drive/folders/1QDXyTwVEcm7cmRQtz1hA_CqHDm9oKqFn

The raw CSV, the converted Parquet files, the cleaned Parquet file and the individual-level RQ4 split and
prediction files are **not** in this repository because of their size. Download the raw ZIP from the course
resource or the official page and put it in the Drive workspace as the first notebook asks. To run only the analysis
stages (02-07), the cleaned file `hmda_clean_v1/hmda_clean_v1.parquet` is produced by `01_clean_pandas.ipynb`
(about 47 MB). The saved outputs in `results/` and `figures/` can be inspected without the raw data.

## 3. Environment

**Recorded runtime:** Google Colab, Python 3.13.18, 2 CPUs, about 13.6 GB RAM; Pandas 2.2.3, PySpark 4.0.5,
PyArrow 23.0.1, scikit-learn 1.6.1 (see `requirements.txt`). Spark needs Java 17. The notebooks are written for
Colab: they mount Google Drive and use the data path `/content/drive/MyDrive/hmda`. They do not run unchanged
on a machine without the `google.colab` module and these paths.

For an equivalent Python environment:

```bash
python -m venv .venv
# activate the virtual environment for your operating system
python -m pip install -r requirements.txt
```

## 4. Running the notebooks on Colab

1. Put the shared folder at `/content/drive/MyDrive/hmda` (or add a shortcut with this name).
2. Open a notebook and use **Runtime → Restart session and run all**. Follow the setup cells of each notebook.
3. Do not install another PySpark version in the same runtime (the notebooks pin PySpark 4.0.5).

### Reproduction order

| Stage | Notebook | Purpose | Main results |
|---|---|---|---|
| 00 | `00_ingest_csv_to_parquet.ipynb` | Raw CSV to Parquet | `dataset_facts.json` |
| 01a | `01_clean_pandas.ipynb` | Cleaning rules R1-R12 in Pandas | `hmda_clean_v1.parquet`, `cleaning_log.json` |
| 01b | `01_clean_pyspark.ipynb` | Independent cleaning in Spark | `cleaning_log_spark.json` |
| 02 | `02_rq1_pandas.ipynb` | State, region, metro, loan type, MSA, funnel | `results/rq1/` |
| 03 | `03_benchmark.ipynb` | Seven aggregations at 25/50/100%, five runs per configuration | `results/benchmark/` |
| 04 | `04_rq2_pandas.ipynb` | Regional financial profiles, DTI, product mix | `results/rq1_rq2_pandas/` |
| 05 | `05_rq2_pyspark_check.ipynb` | Spark check of the RQ2 tables (run after 04) | `results/rq2_spark/` |
| 06 | `06_rq3_diagnostic.ipynb` | Shared-support direct standardization, bootstrap, CLTV/LEI sensitivity | `results/rq3/` |
| 07 | `07_rq4_predictive.ipynb` | Model A/B/C, same split, scikit-learn and Spark ML | `results/rq4/` |

## 5. Key facts (see the report for details)

- The analytical cohort has **3,140,857** decisions, including **276,604** denials (8.81%). The 50 states plus
  D.C. have 3,119,941 decisions and 268,873 denials (8.62%).
- RQ3 uses a separate reference (4.9917%) on shared strata. Do not subtract unadjusted state rates from the
  shared-support adjusted estimates.
- Pandas and PySpark agree on the checked outputs: 24/24 cleaning checks, 37/37 RQ1/RQ2 tables,
  7/7 RQ3 checks and the seven benchmark aggregations. Files: `results/rq1_rq2_pandas/pandas_spark_correctness.csv`,
  `results/rq2_spark/`, `results/rq3/rq3_pandas_spark_*.csv`, `results/benchmark/benchmark_correctness.csv`.
- **Benchmark:** the main comparison is Pandas versus Spark with the default 200 shuffle partitions, with and
  without cache (45 timed runs). Spark with 8 shuffle partitions is a robustness check (30 further runs, report
  Appendix F). The grid has 75 timed runs in total (`results/benchmark/benchmark_runs.csv`). 8 partitions was
  chosen for a 2-core machine and was not tuned.
- The RQ4 scikit-learn random forest test ROC-AUC is 0.7872 (Model A) and 0.7914 (Model B).

## 6. Privacy and limits

- No personal credentials or tokens are stored here. The notebooks open the standard Google Drive authorization
  prompt at run time.
- Demographic attributes are not used as model predictors. The analysis is descriptive, diagnostic and
  predictive; it does not establish causal effects or discrimination.
- Individual-level RQ4 predictions and splits from earlier runs are not included, to avoid mixing result versions.
  Re-create them with notebook 07 if needed.
