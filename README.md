# backorder-prediction-capstone

End-to-end ETL and classification pipeline that predicts product backorder risk at order time from a public SAP dataset.

## Overview

This repository is the final state of a senior-level data science capstone. It takes raw SAP order, delivery, inventory, and material tables and produces a reproducible pipeline that trains, evaluates, and compares two classifiers on a realistic, leakage-safe target.

- Task: binary classification of backorder risk at order time
- Models compared: logistic regression (interpretable baseline) and LightGBM (gradient-boosted challenger)
- Evaluation: temporal holdout with PR-AUC, ROC-AUC, F1 at tuned thresholds
- Headline result: ROC-AUC 0.85 on the temporal holdout with a 3.38% positive class rate

## Why This Exists

Backorder risk is a high-value, low-prevalence signal in supply chain data: most orders ship as expected, and the small minority that will not is the part that matters to operations. This project takes a public SAP schema, builds it into a decision-ready feature set, and asks a disciplined question: given what we know at the moment the order is placed, how well can we predict whether it is going to become a backorder?

The project was designed with three constraints:

1. No leakage. Only fields available at order time are used as features.
2. Temporal validation. Older orders train the model; newer orders test it. No random shuffles that pretend the future is known.
3. Transparent comparison. A simple linear baseline gets treated with the same rigor as a boosted model, so the reader can see what the complexity actually buys.

## Tech Stack

- Python 3.12
- pandas, numpy, pyarrow, scipy
- scikit-learn, LightGBM
- joblib, PyYAML
- matplotlib, seaborn
- Jupyter notebooks for EDA and reporting
- Makefile and shell orchestration for reproducibility

## Data

The raw data is the public [SAP Dataset (BigQuery) by Mustafa Keser on Kaggle](https://www.kaggle.com/datasets/mustafakeser4/sap-dataset-bigquery-dataset).

This repository does not ship raw or processed data. The pipeline is designed to regenerate every artifact from the Kaggle source.

See [data/README.md](data/README.md) for the exact list of tables used and how to download them.

## Quick Start

```bash
# Clone
git clone https://github.com/cruzaddy91/backorder-prediction-capstone.git
cd backorder-prediction-capstone

# Create a virtual environment and install the official v2 modeling requirements
python3.12 -m venv .venv-v2
source .venv-v2/bin/activate
pip install -r requirements-v2.txt

# (One-time) download the Kaggle SAP dataset into data/raw/main/ per data/README.md

# Run the full pipeline end-to-end
./scripts/run_v2_full_chain.sh

# Or run steps individually
python run_pipeline.py
python -m src.features.build_targets
python scripts/run_modeling.py
python scripts/generate_model_performance_side_by_side_html.py
```

The full chain is also available via Make:

```bash
make v2-all
```

## Repository Structure

```text
backorder-prediction-capstone/
├── README.md
├── LICENSE
├── Makefile
├── requirements.txt               (full, for exploratory work)
├── requirements-v2.txt            (minimal, for the official v2 pipeline)
├── run_pipeline.py                (step 1 entry point)
├── config/                        (YAML configuration)
├── src/
│   ├── data/                      (raw to clean to processed table builders)
│   ├── features/                  (target and feature construction)
│   ├── models/                    (v2 order-time LR and LightGBM pipelines, shared eval)
│   └── utils/                     (helpers)
├── scripts/                       (orchestration and analysis scripts)
├── notebooks/                     (EDA, modeling walkthrough, conclusions)
├── tests/                         (pytest guards, including no-leakage tests)
└── data/
    └── README.md                  (how to obtain the Kaggle dataset)
```

## Pipeline at a Glance

1. Raw to clean. `src/data/build_master_tables.py` collapses 20+ SAP tables into three master tables: order fulfillment, inventory and material, and purchase.
2. BRD metrics. `src/data/build_brd_metrics.py` computes business-report-defining metrics.
3. Target construction. `src/features/build_targets.py` produces the v2 order-time modeling table, using only features known at order time and explicitly excluding downstream snapshot fields like outstanding quantity and saleable inventory.
4. Modeling. `src/models/v2_ordertime/` contains the shared preprocessing, the logistic regression pipeline, the LightGBM pipeline, and the evaluation module. `classifier_registry.py` wires both.
5. Orchestration. `scripts/run_modeling.py` runs both models and writes metrics JSON and figures to `models/` and `figures/`.
6. Reporting. `scripts/generate_model_performance_side_by_side_html.py` produces a self-contained comparison report.

## Results

- Official modeling table: derived from the Kaggle SAP dataset, filtered to order lines with complete order-time features.
- Class imbalance: approximately 3.38% positive rate (backorders are rare, which is realistic).
- Temporal holdout split: train on earlier orders, test on later orders.
- Headline metric: ROC-AUC 0.85 on the temporal holdout.
- Full metrics are written to `models/classification_metrics_v2_ordertime.json` after running the pipeline.
- A side-by-side HTML comparison is generated at `docs/html/Model-Performance-SideBySide.html`.

## What To Look At

- [src/features/build_targets.py](src/features/build_targets.py): how the order-time target is constructed without leakage.
- [src/models/v2_ordertime/](src/models/v2_ordertime/): shared preprocessing and the two model pipelines, so the comparison is fair.
- [tests/](tests/): leakage guards and invariant checks.
- [notebooks/02_modeling.ipynb](notebooks/02_modeling.ipynb): the modeling walkthrough in narrative form.

## Testing

```bash
pytest -q
```

Tests include leakage guards that assert the feature set does not contain forbidden fields.

## License

See [LICENSE](LICENSE). MIT.

## Author

Addy Cruz. [Portfolio](https://addycportfolio.netlify.app) · [LinkedIn](https://www.linkedin.com/in/cruzadam91)
