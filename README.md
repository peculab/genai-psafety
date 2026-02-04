# genai-psafety

Code &amp; analysis pipeline for a mixed-design longitudinal study on GenAI-mediated communication, STAI-6 anxiety, and psychological safety.

This repo contains `analyze_batch1.py`, which scores questionnaire scales, runs longitudinal models, and saves paper-ready outputs to `results/`.

## Install & Activate

Create a virtual environment and install dependencies:

```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
pip install -U pip
pip install -r requirements.txt
```

Optional (export Plotly figures to PNG in addition to HTML):

```bash
pip install -U kaleido
```

## Run

Place your Excel file in the repo root (default: `data_batch1.xlsx`) and run:

```bash
python analyze_batch1.py
```

## What to Present (Outputs in `results/`)

Each run creates a timestamped set of files: `YYYYMMDD_HHMMSS_*`.

### Key CSV files (<= 5)
1. `*_manifest.csv`  
   Run summary: sample sizes by group/time, which model was used (MixedLM or GEE fallback), figure paths, and warnings.

2. `*_reliability_pre.csv`  
   Cronbach’s alpha on PRE for each scale.

3. `*_models.csv`  
   Main longitudinal model results (coefficients, SE, p-values, CI, and fit metadata).

4. `*_hypothesis_results.csv`  
   Hypothesis-oriented tests: mediation (indirect effect + 95% CI) and moderation (key terms).

5. `*_long_df.csv`  
   Clean tidy long-format dataset (for reproducibility / regenerating plots).

### Figures (Plotly)
- `*_fig_psafety_by_group_time.html`
- `*_fig_stai6_by_group_time.html`
- `*_fig_comm_by_group_time.html`

If `kaleido` is installed, matching `.png` files will also be created.
