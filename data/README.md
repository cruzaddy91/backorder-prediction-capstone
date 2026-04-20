# Data

This directory is intentionally not tracked in git. The pipeline expects raw SAP tables downloaded from the public Kaggle dataset below.

## Source

**[SAP Dataset (BigQuery) by Mustafa Keser](https://www.kaggle.com/datasets/mustafakeser4/sap-dataset-bigquery-dataset)**

License and attribution terms follow the Kaggle dataset's license. No redistribution of the raw dataset occurs in this repository.

## Expected Layout

After download, the directory should look like:

```text
data/
├── raw/
│   └── main/
│       ├── ekbe.csv          (PO history)
│       ├── eket.csv          (PO schedule line)
│       ├── ekko.csv          (PO header)
│       ├── ekpo.csv          (PO item)
│       ├── kna1.csv          (Customer master)
│       ├── konv.csv          (Condition records)
│       ├── lfa1.csv          (Vendor master)
│       ├── likp.csv          (Delivery header)
│       ├── lips.csv          (Delivery item)
│       ├── makt.csv          (Material description)
│       ├── mara.csv          (Material master)
│       ├── mard.csv          (Material stock)
│       ├── vbak.csv          (Sales order header)
│       ├── vbap.csv          (Sales order item)
│       ├── vbep.csv          (Sales order schedule line)
│       ├── vbrk.csv          (Billing header)
│       └── vbrp.csv          (Billing item)
└── raw/
    └── supporting/
        (optional supporting tables, see Kaggle dataset for full list)
```

## Generated Paths

Running the pipeline populates:

- `data/clean/main/` — per-table cleaned CSVs
- `data/clean/supporting/` — per-table cleaned supporting CSVs
- `data/processed/` — the master tables and the official v2 order-time modeling table

None of these generated files are committed to git.

## Reproducibility

Running the pipeline from a fresh checkout produces identical processed tables and model metrics given the same raw input. Seeds are fixed in `src/models/v2_ordertime/`.
