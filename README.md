# Intro to Data Science and Statistics 101
## Application to Germanium Detector Development

> **Ge-STAR REU Seminar Series | June 2026**  
> Audience: Undergraduate REU students (graduate guests welcome)

---

## Overview

This repository contains all materials for the Ge-STAR REU seminar on **Data Science and Statistics**, including a live AI-augmented demo using a sample HPGe/BEGe/PPC detector dataset.

The central message: *data science is disciplined thinking at the intersection of domain expertise, mathematics, and computation — and AI tools like Claude Cowork can dramatically accelerate every step of that workflow, while the scientist remains the expert in the loop.*

---

## Repository Structure

```
.
├── README.md                            ← this file
├── data/
│   └── ge_detector_sample.csv           ← 15 HPGe/BEGe/PPC detector records
├── notebooks/
│   └── ge_detector_demo.ipynb           ← full demo notebook (Steps 1–5 + bonus)
├── slides/
│   └── GeStar_REU_DataScience_Seminar.pptx   ← 29-slide deck
├── outline/
│   └── GeStar_REU_Seminar_Outline.md    ← full presenter outline
└── outputs/                             ← generated figures & report (git-ignored)
```

---

## Demo Notebook — 5 Steps

Each step mirrors a **natural-language prompt** issued to Claude Cowork, with full reproducible Python code:

| Step | Prompt Theme | Concepts Covered |
|------|-------------|-----------------|
| 1 | Load & Describe | Data types, ranges, missing values |
| 2 | EDA & Visualization | Box plots, scatter plots, grouped summaries |
| 3 | Regression | OLS, R², p-value, residual analysis |
| 4 | Anomaly Detection | Within-group z-scores, domain interpretation |
| 5 | Report Generation | Automated narrative synthesis |
| ✦ | Bonus: Correlation Heatmap | Pearson r, multivariate relationships |

---

## Dataset

**File:** `data/ge_detector_sample.csv`  
**Source:** Representative HPGe detector parameters based on published literature.  
See the full **Germanium Detector Database** at [gedb.bicbioeng.org](https://gedb.bicbioeng.org/)

| Column | Description | Unit |
|--------|-------------|------|
| `detector_id` | Unique identifier | — |
| `type` | Geometry: HPGe Coaxial / BEGe / PPC | — |
| `crystal_mass_g` | Germanium crystal mass | g |
| `active_volume_cm3` | Active detection volume | cm³ |
| `energy_resolution_keV` | FWHM at 1332 keV (Co-60) | keV |
| `relative_efficiency_pct` | Efficiency relative to 3×3 NaI | % |
| `operating_voltage_V` | Recommended bias voltage | V |
| `leakage_current_nA` | Measured leakage current | nA |
| `manufacturer` | Detector manufacturer | — |
| `year` | Year of manufacture | — |

---

## Requirements

```
python >= 3.9
pandas
numpy
matplotlib
seaborn
```

No additional packages required — the notebook is written to run with the standard scientific Python stack (scipy-free for broad compatibility).

Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn
```

---

## Running the Notebook

```bash
git clone https://github.com/<your-handle>/Intro-to-Data-Science-and-Statistics-101.git
cd Intro-to-Data-Science-and-Statistics-101
jupyter notebook notebooks/ge_detector_demo.ipynb
```

Or open directly in **VS Code**, **JupyterLab**, or **Google Colab**.

---

## Slide Deck

The PowerPoint deck (`slides/`) covers 29 slides across 9 sections:

1. Opening Hook
2. What Is Data Science, Really?
3. The Statistics Foundation You Cannot Skip
4. Exploratory Data Analysis & Visualization
5. Modeling: Prediction vs. Inference
6. Tools & Pitfalls
7. **How AI Is Changing the Field ★ Live Demo**
8. Research Opportunities & Open Problems
9. Q & A

---

## AI-Augmented Demo (Section 7)

The live demo shows **Claude Cowork** completing the full data science workflow via natural-language prompts — no code written by hand during the presentation. The notebook reproduces every result with full code for post-session study.

Key teaching point: *AI accelerates the mechanics. The scientist provides the domain knowledge and critical judgment.*

---

## License

MIT License — free to use, adapt, and share with attribution.

---

## Citation

If you use this material in teaching or publications, please cite:

```
Ge-STAR REU Seminar Series (2026). Intro to Data Science and Statistics 101:
Application to Germanium Detector Development.
GitHub: https://github.com/<your-handle>/Intro-to-Data-Science-and-Statistics-101
Data source: Germanium Detector Database, https://gedb.bicbioeng.org/
```
