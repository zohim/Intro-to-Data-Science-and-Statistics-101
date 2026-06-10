# Data Science & Statistics: From Data to Discovery
## Ge-STAR REU Seminar Series | Presenter Outline
**Audience:** Undergraduate REU students (+ some graduate students)
**Duration:** ~75–90 min (including demo)

---

## 1. Opening Hook (5 min)

A compelling real-world example from your own research or a familiar domain (radiation detection,
climate, health) that shows how raw data led to a surprising or impactful insight.

Set the tone: *Data science is not magic — it is disciplined thinking at the intersection of
domain knowledge, mathematics, and computation.*

---

## 2. What Is Data Science, Really? (10 min)

- The Venn diagram: statistics + computer science + domain expertise
- Why "data science" is not just coding and not just math — and why that matters for researchers
- The research data lifecycle:
  **Question → Data collection → Cleaning → EDA → Modeling → Inference → Communication**
- How this workflow maps to your own REU projects

---

## 3. The Statistics Foundation You Cannot Skip (15 min)

- **Probability** as the language of uncertainty
- **Estimation** and confidence intervals — intuition over formulas
- **Hypothesis testing** — and its most common misuses
  - p-hacking, multiple comparisons, HARKing
- A brief, honest discussion of **reproducibility** in science
- *Checkpoint question for the room:* "What does a 95% confidence interval actually mean?"

---

## 4. Exploratory Data Analysis & Visualization (10 min)

- Why you must always look at your data before modeling (Anscombe's Quartet, datasaurus dozen)
- Key plots and what they reveal: histograms, scatter plots, correlation matrices, box plots
- **Live example:** EDA on a small HPGe detector dataset
  - Distribution of energy resolution by detector type
  - Correlation between crystal mass, active volume, and relative efficiency
  - Outlier detection: leakage current anomalies

---

## 5. Modeling: Prediction vs. Inference (15 min)

- The critical distinction: *predicting an outcome* vs. *understanding a relationship*
  — this is often conflated and matters enormously for how you interpret results
- Overview of regression, classification, and clustering (with intuition)
- **Bias-variance tradeoff** as a unifying idea across all models
- When simpler models win — and when they do not
- **Live example (continued):** Linear regression — predicting relative efficiency from crystal mass
  - Interpreting coefficients vs. just reading R²

---

## 6. Modern Data Science Tools & Pitfalls (10 min)

- Python / R ecosystem (brief tour — pandas, scikit-learn, ggplot2, statsmodels)
- **Pitfall spotlight:**
  - Data leakage and train/test splits
  - Overfitting on small datasets (very relevant to detector physics experiments)
  - Confusing correlation with causation
- **Ethics:** bias in data, fairness, and what researchers are responsible for
  - Who collected the data? What is missing?

---

## 7. How AI Is Changing Data Science & Scientific Research *(New Section)* (15 min)

### 7a. The Shift: From Manual Analysis to AI-Augmented Science
- Traditional workflow: researcher writes every line of code, manually interprets every plot
- Emerging workflow: AI as a **collaborative research assistant** — drafts code, explains results,
  flags anomalies, writes report sections
- Not replacing the scientist — amplifying their ability to ask more questions, faster

### 7b. Key AI Capabilities Transforming the Field
| Capability | What It Means for a Researcher |
|---|---|
| Code generation | Go from question to working analysis in minutes |
| Natural-language querying | Ask questions about data without writing SQL/Python |
| Automated EDA | AI surfaces patterns you might have overlooked |
| Anomaly detection | Flags unusual detector behavior automatically |
| Literature synthesis | Summarize 50 papers to identify research gaps |
| Report drafting | Turn analysis outputs into structured written narrative |

### 7c. Live Demo — Cowork AI Agent on the Ge Detector Dataset

**The scenario:** You are handed a CSV of 15 HPGe and BEGe detectors with measured
properties (crystal mass, active volume, energy resolution, relative efficiency, leakage current,
operating voltage, manufacturer, year). Your job: rapid characterization, pattern finding, and a
short summary report — **all via natural-language prompts to Claude Cowork.**

**Demo flow (show each prompt and its output live):**

1. **Load & describe the data**
   > *"Load this germanium detector dataset and give me a summary of each column —
   > data types, ranges, and any missing values."*
   - AI returns: column stats, min/max, nulls, inferred units

2. **Exploratory analysis**
   > *"Create visualizations showing how energy resolution differs across HPGe Coaxial,
   > BEGe, and PPC detector types."*
   - AI returns: grouped box plots, summary table

3. **Correlation & regression**
   > *"Is there a statistically significant relationship between crystal mass and relative
   > efficiency? Run a linear regression and explain the result in plain language."*
   - AI returns: scatter plot, regression line, R², p-value, plain-English interpretation

4. **Anomaly detection**
   > *"Which detectors have unusually high leakage current for their type? Flag them and
   > suggest possible explanations."*
   - AI returns: flagged detectors, context on what high leakage current may indicate

5. **Full report generation**
   > *"Write a one-page summary of the key findings from this dataset, suitable for
   > inclusion in a lab notebook."*
   - AI returns: structured narrative report with embedded statistics

**Key teaching point:** Notice that at every step, the researcher is **guiding** the analysis
with domain knowledge (knowing what leakage current means, knowing why energy resolution
matters). The AI handles the mechanics. The scientist handles the thinking.

### 7d. Limitations & Critical Thinking
- AI can confidently produce wrong answers — always validate outputs
- Hallucinated statistics, misread column names, incorrect p-value interpretations do happen
- The researcher must remain the expert in the loop
- **Rule of thumb:** use AI to accelerate, not to replace, your understanding

---

## 8. Research Opportunities & Open Problems (5 min)

- Where statistics and data science are still genuinely hard:
  - Causal inference (not just correlation)
  - Uncertainty quantification in deep learning models
  - Small-n, high-dimensional data (very common in detector physics!)
  - Explainability and interpretability of complex models
- Connections to your REU projects — where does your data analysis fit this landscape?
- Skills to build this summer: version control (Git), reproducible notebooks, basic probability

---

## 9. Q&A (10 min)

Suggested seed questions if the room is quiet:
- "What is the difference between a p-value and a confidence interval?"
- "When would you choose a simple model over a neural network?"
- "How do you know if your dataset is big enough?"

---

## Appendix: Sample Dataset Description

**File:** `ge_detector_sample.csv`
**Source:** Representative HPGe detector parameters based on published literature
(see: gedb.bicbioeng.org for the full Germanium Detector Database)
**Rows:** 15 detectors | **Columns:** 10

| Column | Description | Unit |
|---|---|---|
| detector_id | Unique identifier | — |
| type | Detector geometry type | HPGe Coaxial / BEGe / PPC |
| crystal_mass_g | Germanium crystal mass | g |
| active_volume_cm3 | Active detection volume | cm³ |
| energy_resolution_keV | FWHM at 1332 keV (Co-60) | keV |
| relative_efficiency_pct | Efficiency relative to 3×3 NaI | % |
| operating_voltage_V | Recommended bias voltage | V |
| leakage_current_nA | Measured leakage current | nA |
| manufacturer | Detector manufacturer | — |
| year | Year of manufacture | — |

---

*Outline prepared for Ge-STAR REU Seminar Series | June 2026*
