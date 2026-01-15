# ECG-LVFP-AI
**12-lead ECG-based Prediction of Left Ventricular Filling Pressure (LVFP) Elevation**  
Foundation-model backbone (ECGFounder) + guideline-aligned hybrid loss + workflow evaluation.

---

## TL;DR (Quick Start)

```bash
# 1) create env
conda create -n ecg-lvfp python=3.10 -y
conda activate ecg-lvfp

# 2) install
pip install -r requirements.txt

# 3) train (example: 2016 guideline + hybrid loss)
python train.py --config configs/train_2016_hybrid.yaml

# 4) evaluate (internal + external)
python evaluate.py --config configs/eval_2016.yaml
```

## What this repo does

This repository contains an end-to-end research pipeline to:

* Build an **ECG–Echo–EHR linked dataset** (multi-institution)
* Train an AI model to predict **LVFP elevation** from **12-lead ECG**
* Align training with clinical reasoning by regressing key **echo parameters**
* Validate on **internal** and **external** cohorts
* Compare against HFpEF score systems (ABA, H2FPEF) and **H2FPEF+AI**

---

## Data Pipeline

### Data sources (multi-institution)

* Severance Hospital (2005.12.01 – 2023.12.31, adults ≥19y)
* Gangnam Severance Hospital (2005.12.01 – 2023.12.31, adults ≥19y)

### ECG specification

* **12-lead waveform**
* **10 seconds**
* **500 Hz**

### Matching rule (ECG ↔ Echo)

* Pair ECG within **±14 days** of echocardiography date
* Up to **5 pairs per patient**
* Prefer stress-echo pairs when available

### Build linked dataset

```bash
python tools/build_dataset.py \
  --ecg_dir data/raw/ecg \
  --echo_dir data/raw/echo \
  --ehr_path data/raw/ehr/ehr.csv \
  --match_window_days 14 \
  --max_pairs_per_patient 5 \
  --out_dir data/processed
```

---

## Labeling (Guideline-based)

### 2016 EACVI/ASE Guideline

* Uses multiple echo parameters for LVFP evaluation
* Excludes *indeterminate* cases (consistent with SOTA settings)

```bash
python tools/label.py \
  --guideline 2016 \
  --processed_dir data/processed \
  --out_path data/labels/labels_2016.csv
```

### 2025 ASE Guideline

* No indeterminate category
* All patients assigned a definitive label

```bash
python tools/label.py \
  --guideline 2025 \
  --processed_dir data/processed \
  --out_path data/labels/labels_2025.csv
```

---

## Model

### Backbone

* **ECGFounder** (pretrained on >10M multi-national ECGs)
* Selected to support robust generalization in external validation

### Targets

The model jointly learns:

* **Binary classification**: LVFP elevation (yes/no)
* **Regression**: key echo parameters used in guideline-based decision logic

  * E/e’, E/A ratio, TR velocity, septal e’, LAVi

---

## Loss

### Hybrid Loss (classification + regression)

* BCE for LVFP elevation classification
* Regression loss for key echo parameters

Train with hybrid loss:

```bash
python train.py --config configs/train_2016_hybrid.yaml
```

Baseline (BCE-only) training:

```bash
python train.py --config configs/train_2016_bce.yaml
```

---

## Training

### Internal split

* Train / Val / Test = **6 : 2 : 2**

Example:

```bash
python train.py \
  --config configs/train_2016_hybrid.yaml \
  --split 0.6 0.2 0.2 \
  --seed 42
```

---

## Evaluation

### Metrics

* AUROC (primary)
* AUPRC
* Calibration plot

Run internal validation:

```bash
python evaluate.py --config configs/eval_2016.yaml --mode internal
```

Run external validation:

```bash
python evaluate.py --config configs/eval_2016.yaml --mode external
```

Generate calibration plot:

```bash
python tools/plot_calibration.py \
  --pred_path outputs/preds/preds_2016_external.csv \
  --out_path outputs/figures/calibration_2016_external.png
```

---

## Clinical Workflow Evaluation

### HFpEF-ABA score (screening stage)

* Compares AI vs ABA (Age, BMI, Atrial fibrillation) prior to echocardiography

```bash
python tools/score_eval.py \
  --score aba \
  --labels data/labels/labels_2016.csv \
  --ehr_features data/processed/ehr_features.csv \
  --ai_pred outputs/preds/preds_2016_external.csv \
  --out_dir outputs/workflow/aba
```

### H2FPEF score (exercise-induced LVFP focus)

* Targets patients without resting LVFP elevation, assessing exercise-induced elevation

```bash
python tools/score_eval.py \
  --score h2fpef \
  --labels data/labels/labels_2016.csv \
  --ehr_features data/processed/ehr_features.csv \
  --echo_features data/processed/echo_features.csv \
  --ai_pred outputs/preds/preds_2016_external.csv \
  --out_dir outputs/workflow/h2fpef
```

### Combined score (H2FPEF + AI)

* Weighted sum (example): add AI probability as +1 point, cutoff=0.5

```bash
python tools/score_eval.py \
  --score h2fpef_ai \
  --ai_weight 1.0 \
  --ai_cutoff 0.5 \
  --labels data/labels/labels_2016.csv \
  --ehr_features data/processed/ehr_features.csv \
  --echo_features data/processed/echo_features.csv \
  --ai_pred outputs/preds/preds_2016_external.csv \
  --out_dir outputs/workflow/h2fpef_ai
```

---

## Repository Structure

```
.
├── train.py                      # training entrypoint
├── evaluate.py                   # validation entrypoint (internal/external)
├── tools/
│   ├── build_dataset.py          # ECG-Echo-EHR linking
│   ├── label.py                  # guideline-based labeling (2016/2025)
│   ├── plot_calibration.py       # calibration plotting
│   └── score_eval.py             # ABA/H2FPEF/H2FPEF+AI workflow evaluation
├── model/
│   ├── ecg_founder.py            # ECGFounder backbone loader
│   ├── lvfp_model.py             # LVFP prediction head
│   └── loss.py                   # hybrid loss implementation
├── dataset/
│   ├── ecg_dataset.py            # waveform dataset + dataloader
│   ├── echo_labels.py            # label utilities
│   └── ehr_features.py           # EHR feature engineering
├── configs/
│   ├── train_2016_hybrid.yaml
│   ├── train_2016_bce.yaml
│   └── eval_2016.yaml
└── README.md
```

---

## Notes

* All scripts assume pseudonymized identifiers and IRB-approved processing.
* This repository is intended for **research use only** and is not approved for clinical deployment.