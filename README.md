# Does the Text Warn You Before the Numbers Do?

**DS821: News and Market Sentiment Analytics — Exam Project**  
**Author:** Andreas Laurent Henri Gaudin (`angau25@student.sdu.dk`)  
**University of Southern Denmark (SDU)**

## Overview
This repository contains the data collection, XBRL parsing, NLP feature extraction, manual validation, and predictive modeling notebooks for my DS821 exam report. The project tests whether unstructured textual disclosures in Danish statutory annual reports (*årsrapporter*) from 2023 ($t$) improve out-of-sample prediction of 2024 ($t+1$) financial distress beyond 2023 accounting ratios, using a paired panel of 1,430 inline XBRL filings from Virk (`distribution.virk.dk/offentliggoerelser`).

## Project Files & Run Order
All notebooks use relative paths (`data/`). Run them in order:

1. `01_test_sample.ipynb` — Sanity check script to test Virk inline XBRL fetching and parsing on a small sample.
2. `02_build_panel.ipynb` — Collects and links 2023–2024 paired annual reports from Virk, extracts fiscal-year-matched financial tags, and saves `data/panel_2023_2024_clean.csv`.
3. `03_nlp_validation.ipynb` — Engineers financial ratios and distress targets, exports the blind validation sample (`data/validation_sample_to_label.csv`, skipped if it already exists to preserve manual labels), computes Danish risk lexicon rates and clean going-concern flags (`gc_warning_clean`), and runs zero-shot `mDeBERTa-v3` inference.
4. `04_modelling_evaluation.ipynb` — Runs 5-fold stratified cross-validation (Logistic Regression baselines and combined models), paired bootstrap confidence intervals (1,000 resamples), and generates evaluation charts.
5. `05_ablation_check.ipynb` — Runs the non-linear `HistGradientBoostingClassifier` ablation and non-micro firm (`Klasse B` & `C`) robustness checks.

## Setup
Install the required Python packages with:

```bash
pip install -r requirements.txt