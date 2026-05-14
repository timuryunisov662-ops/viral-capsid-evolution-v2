# Thermodynamic Stability Analysis of Viral Capsid Proteins

An integrated bioinformatics pipeline combining SQLite database management,
thermodynamic feature engineering, and statistical regression to investigate
what drives protein stability in viral capsid proteins.

---

## Biological Question

Which structural and physicochemical features best predict the thermodynamic
stability of viral capsid proteins — and do stability patterns follow
evolutionary lineages or emerge independently across viral families?

---

## Dataset

- **22 proteins** across **10 viral families** and **5 genome types**
- Structures from [RCSB PDB](https://www.rcsb.org/) (asymmetric units)
- All data stored in a **SQLite relational database**
- Builds on feature matrix from [Project 2](https://github.com/timuryunisov662-ops/viral-capsid-evolution)

---

## Pipeline

```
Phase 1 — SQLite Database
  ↓  CSV → SQLite (22 proteins, 22 columns)
  ↓  SQL queries: ORDER BY, WHERE, GROUP BY, AVG(), COUNT(DISTINCT)

Phase 2 — Thermodynamic Feature Engineering
  ↓  Aliphatic Index (Ikai 1980) — thermostability at high temperatures
  ↓  Boman Index (Boman 2003) — protein-protein interaction potential
  ↓  ΔG proxy — empirical stability approximation
  ↓  Stability classification (II < 40 = stable)

Phase 3 — Regression Analysis
  ↓  Pearson correlations with p-values
  ↓  Simple linear regression per feature (R², RMSE)
  ↓  Multiple OLS regression (statsmodels)
  ↓  Leave-One-Out cross-validation (Ridge)

Phase 4 — Visualization & Conclusions
  ↓  8-panel master dashboard
  ↓  Family thermodynamic heatmap
  ↓  Stability vs secondary structure plots
  ↓  Structured biological conclusions
```

---

## Thermodynamic Features Computed

| Feature | Formula / Method | Interpretation |
|---|---|---|
| Instability Index | Guruprasad et al. 1990 | < 40 = stable protein |
| Aliphatic Index | Ala + 2.9·Val + 3.9·(Ile+Leu) | Higher = thermostable |
| Boman Index | Mean residue solubility | Positive = interaction prone |
| ΔG proxy | f(GRAVY, Instability Index) | More negative = more stable |
| GRAVY | Kyte-Doolittle scale | Positive = hydrophobic |

---

## Key Results

### 1. Stability Distribution
- **86% of capsid proteins are stable** (Instability Index < 40)
- Most stable family: **Leviviridae** (Bacteriophage MS2)
- Least stable family: **Retroviridae** (HIV-1 capsid domains)

### 2. Thermostability
- Most thermostable protein: **3LJR** — Parvovirus B19 VP2 (Aliphatic Index = 106.0)
- Least thermostable: **6WZO** — SARS-CoV-2 N NTD (Aliphatic Index = 56.1)
- Most thermostable genome type: **dsRNA** viruses

### 3. Regression Analysis
- Best single predictor of stability: **ΔG proxy** (R² = 0.292, p = 0.009)
- Only statistically significant predictor at p < 0.05: `delta_g_proxy`
- Multiple OLS regression confirmed hydrophobicity-stability relationship

### 4. Hydrophobicity
- 7 proteins show positive GRAVY (hydrophobic surface): 2MS2, 1IHM, 1QGT, 2BBV, 1CWP, 3J7L, 1AYO
- No genome type shows consistently positive mean GRAVY — hydrophobicity is protein-specific, not genome-type-specific

### 5. Interaction Potential
- Highest protein-protein interaction potential: **1SVA** (SV40 VP1, Polyomaviridae)
- Consistent with its biological role in pentamer-pentamer contacts during capsid assembly

---

## Repository Structure

```
viral-capsid-evolution-v2/
├── notebooks/
│   ├── 01_sqlite_database.ipynb
│   ├── 02_thermodynamics.ipynb
│   ├── 03_regression.ipynb
│   └── 04_visualization.ipynb
├── data/
│   ├── capsid_proteins.db
│   ├── features_clustered.csv
│   ├── family_averages.csv
│   ├── cluster_stability.csv
│   ├── regression_results.csv
│   └── regression_coefficients.csv
├── figures/
│   ├── final_dashboard.png
│   ├── final_family_thermodynamics.png
│   ├── final_stability_vs_ss.png
│   ├── thermodynamics_overview.png
│   ├── thermodynamics_heatmap.png
│   ├── regression_correlation_matrix.png
│   ├── regression_simple.png
│   ├── regression_multiple.png
│   ├── regression_coefficients.png
│   └── regression_loo_cv.png
├── requirements.txt
└── README.md
```

---

## Installation

```bash
git clone https://github.com/timuryunisov662-ops/viral-capsid-evolution-v2
cd viral-capsid-evolution-v2
pip install -r requirements.txt
```

Copy `features_clustered.csv` from [Project 2](https://github.com/timuryunisov662-ops/viral-capsid-evolution) into `data/` before running notebooks.

---

## Requirements

```
biopython
pandas
numpy
matplotlib
seaborn
scikit-learn
scipy
statsmodels
```

**External tools:** mkdssp, MAFFT (inherited from Project 2)

---

## Relation to Previous Projects

This is **Project 3** in a series:

| Project | Focus | Key methods |
|---|---|---|
| [viral-capsid-analysis](https://github.com/timuryunisov662-ops/viral-capsid-analysis) | Descriptive structural analysis | DSSP, BioPython, matplotlib |
| [viral-capsid-evolution](https://github.com/timuryunisov662-ops/viral-capsid-evolution) | Evolutionary-structural analysis | MAFFT, NJ phylogeny, K-Means |
| **viral-capsid-evolution-v2** | Thermodynamic stability + regression | SQLite, statsmodels, Ridge CV |

---

## Author

**Timur Yunisov**
Biotechnology Engineering student, University "Prof. Dr. Asen Zlatarov", Burgas, Bulgaria
[LinkedIn](https://linkedin.com/in/biotechnology-engineer) · [GitHub](https://github.com/timuryunisov662-ops) · [ORCID](https://orcid.org/0009-0005-6253-8214)
