# Screening bridges for below-Good condition — Radia Tahmeem Kabir, CAP 5937 Fall 2026, UCF

CAP 5937 final project. Everything is in `bridge_condition_screening.ipynb` (already run; results are in `outputs/`).

## Problem
Predict whether a bridge is **below Good condition (Fair or Poor)** from its inventory record only — age, work
history, material, structural type, geometry, traffic, what it crosses, location and hazard assessments. No
condition rating, load rating, posting or inspection interval is used as an input. Intended users: state DOT /
county bridge programs prioritising inspections and maintenance, or estimating condition of overdue bridges.

## Data (not an ML dataset)
Raw FHWA National Bridge Inventory releases, downloaded as Excel workbooks from
https://www.fhwa.dot.gov/bridge/nbi/nbi_data.cfm (2025 and 2026 releases; Florida, Georgia, Alabama).
Each workbook holds 10 linked tables in the new SNBI format. The notebook joins the Primary, Span Sets, Features
and Works tables into one row per bridge, harmonises codes that changed between releases, and builds the label
from FHWA's bridge condition class (G / F / P).

## Evaluation
* Test: Florida **2026** bridges in **20 of 67 counties held out entirely** (3,854 bridges).
* Train: Florida **2025** bridges in the other 47 counties (9,200 bridges); hyper-parameters tuned by
  county-grouped 5-fold cross-validation.
* Metrics: ROC-AUC (main), average precision, balanced accuracy, F1, share of Poor bridges flagged;
  paired bootstrap (2,000 resamples) for significance.
* Design experiments: training-data source (FL / GA+AL / both) and feature-group ablation.

## Run it yourself
1. `pip install -r requirements.txt`
2. Put `FL25.xlsx`, `FL26.xlsx`, `GA25.xlsx`, `AL25.xlsx` in a `data/` folder next to the notebook.
3. Run all cells (about 3 minutes on a laptop). Tables and figures are written to `outputs/`.
