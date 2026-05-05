# IDS Optimisation — Metaheuristic AI

A cybersecurity-focused Intrusion Detection System (IDS) built in Python, using three metaheuristic optimisation algorithms to tune a Random Forest classifier on real-world network traffic data.

Developed as part of COMP2024: Intelligent Systems at the University of Nottingham Malaysia.

> **Role:** Group Leader & Baseline Engineer (group of 4, 2025)

---

## Overview

The project has two phases:

**Phase 1 — Baseline**
Train a Random Forest classifier on the [CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html) dataset (7 days of real network traffic, ~400k samples after preprocessing). Establishes the performance benchmark.

**Phase 2 — Optimisation**
Apply three independent metaheuristic algorithms to jointly optimise:
- **Feature selection** — which of 78 features to use
- **Hyperparameters** — `n_estimators`, `max_depth`, etc.

Each algorithm is benchmarked against detection accuracy and false positive rate, with convergence logs included for reproducibility.

---

## Algorithms

| Algorithm | Script | Est. Runtime |
|---|---|---|
| Genetic Algorithm (GA) | `ga_optimization.py` | ~53 min |
| Particle Swarm Optimisation (PSO) | `pso_optimization.py` | ~67 min |
| Simulated Annealing (SA) | `sa_optimization.py` | ~276 min |

> Pre-computed result files (`.json` + `.csv`) are included — you don't need to re-run unless you want to verify results.

---

## Tech Stack

**Python 3.8+** · Scikit-learn · NumPy · Pandas · imbalanced-learn (SMOTE)

---

## Results

Pre-computed outputs included:

| File | Contents |
|---|---|
| `ga_best_solution.json` | Best feature set + hyperparams found by GA |
| `pso_best_solution.json` | Best solution found by PSO |
| `sa_best_solution.json` | Best solution found by SA |
| `ga/pso/sa_fitness_log.csv` | Convergence history per algorithm |
| `confusion_matrix.png` | Baseline model confusion matrix |
| `feature_importance.png` | Top features by importance |
| `group_convergence_comparison.png` | All three algorithms compared |
| `metrics_comparison.png` | Accuracy / FPR across approaches |
| `feature_reduction_comparison.png` | Feature count per solution |

---

## Setup & Run Order

```bash
pip install pandas scikit-learn numpy imbalanced-learn matplotlib seaborn
```

| Step | Script | Description |
|---|---|---|
| 1 | `data_prep.py` | Load & clean CICIDS2017 CSVs, apply SMOTE, output train/test CSVs |
| 2 | `baseline_model.py` | Train baseline Random Forest on all 78 features |
| 3 | `ga_optimization.py` | Run Genetic Algorithm optimisation |
| 4 | `pso_optimization.py` | Run Particle Swarm Optimisation |
| 5 | `sa_optimization.py` | Run Simulated Annealing |
| 6 | `visualizations.py` | Generate all comparison charts |

> **Step 1 can be skipped** — preprocessed CSVs (`X_train_final.csv`, `X_test_final.csv`, etc.) are excluded from the repo due to size (~400MB). Run `data_prep.py` with the raw CICIDS2017 CSVs in the same folder to regenerate them.

---

## Dataset

[CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html) — Canadian Institute for Cybersecurity. 7 days of network traffic including benign and multiple attack types (DoS, DDoS, PortScan, Web Attacks, Infiltration). Monday (benign only) excluded.

---

*COMP2024: Intelligent Systems — University of Nottingham Malaysia, 2025*
