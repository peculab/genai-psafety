# Results Summary (Batch 1)

This repository contains the **analysis outputs** produced by `analyze_batch1.py` for **Batch 1** of the study on **GenAI‑mediated workplace communication**, **state anxiety**, **psychological safety**, and related constructs.

> **Group coding:** all models use **Group A as the reference** (so “Group B (vs A)” is B − A).  
> **Time coding:** all models use **Pre as the reference** (so “Post (vs Pre)” is Post − Pre).

---

## What to open first

1. **Interactive figures (open in a browser)**
   - `results/20260204_103038_fig_psafety_by_group_time.html`
   - `results/20260204_103038_fig_stai6_by_group_time.html`
   - `results/20260204_103038_fig_comm_by_group_time.html`

2. **One‑page “what happened” tables (CSV)**
   - `results/20260204_103038_models.csv` – repeated‑measures models (Group × Time)
   - `results/20260204_103038_hypothesis_results.csv` – mediation + moderation tests
   - `results/20260204_103038_reliability_pre.csv` – Cronbach’s alpha (PRE)
   - `results/20260204_103038_manifest.csv` – run metadata, file paths, item counts

---

## Quick dataset facts

- **Subjects used in models:** 46  
- **Repeated measures:** pre / post / delay  
- **Scales (PRE reliability):**
  - Communication self‑efficacy (5 items)
  - Psychological safety (7 items)
  - STAI‑6 state anxiety (6 items)
  - Trust in AI (5 items)

(See `results/20260204_103038_reliability_pre.csv` for exact alpha values.)

---

## Research Question 1 (RQ1)
**How does GenAI‑mediated communication influence state anxiety and psychological safety over time (pre/post/delay) across groups?**

### Evidence: Group × Time repeated‑measures models
The main test here is the **interaction terms**:
- **GroupB×Post (interaction)**
- **GroupB×Delay (interaction)**

If these are not significant, it suggests **the change over time does not differ reliably between Group A and Group B** (given the current sample and noise).

#### STAI‑6 (state anxiety)
Model output is in `results/20260204_103038_models.csv` (filter `outcome == stai6`).  
In this run, **neither interaction term is statistically significant**.

#### Psychological safety
Model output is in `results/20260204_103038_models.csv` (filter `outcome == psych_safety`).  
In this run, **neither interaction term is statistically significant**.

### Figures to report in the paper
Use these for the Results section narrative (means over time by group):
- `results/20260204_103038_fig_stai6_by_group_time.html`
- `results/20260204_103038_fig_psafety_by_group_time.html`

---

## Research Question 2 (RQ2)
**Does trust in AI moderate the relationship between AI usage (group) and communication self‑efficacy?**

### Evidence: moderation model (change score at post)
File: `results/20260204_103038_hypothesis_results.csv`  
Model form (as implemented):  
`d_comm_post ~ groupA * trust_ai_pre`

Interpretation:
- `trust_ai_pre` captures whether baseline trust predicts *change* in communication self‑efficacy.
- `groupA:trust_ai_pre` captures whether that relationship differs by group (moderation).

In this run:
- `trust_ai_pre` is **statistically significant** (p < .05)  
- `groupA:trust_ai_pre` is **marginal** (around p ≈ .075) → worth describing as a *trend* rather than a confirmed moderation.

### Figure to include
- `results/20260204_103038_fig_comm_by_group_time.html`

---

## Additional hypothesis test (mechanism)
**Mediation (bootstrap):** `groupA → d_stai_post → d_ps_post`  
File: `results/20260204_103038_hypothesis_results.csv`

Interpretation:
- Look at `indirect_ab` and its **95% bootstrap CI**.
- If the CI crosses 0, the mediation is not supported in this sample.

In this run, the **95% CI crosses 0**, so the indirect effect is **not statistically supported**.

---

## How to cite these outputs in your paper (suggested)
- **Figures:** “Figure X shows mean (±SE) by group and time (pre/post/delay).”
- **Models:** “A repeated‑measures mixed model (Group × Time; random intercept for participant) found …”
- **Moderation/Mediation:** “A change‑score moderation model / bootstrap mediation test found …”

---

## If you re-run the analysis
Each run creates a new `20260204_103038_*.csv/html/png` set under `results/`.  
Use the `*_manifest.csv` file to quickly locate the “main” outputs for that run.
