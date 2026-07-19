# Dodging Proteus — data and code

Materials for **"Dodging Proteus: Prescribing unexploitable play made language models more exploitable in a closed-loop matching-pennies assay"** (Christopher Flynn Martin).

This repository contains the analysis code and the lightweight trial-level data needed to reproduce the statistics reported in the manuscript. The full raw session corpus and the compiled workbook are archived separately on Zenodo (see **Data availability** below), because they are too large for a code repository.

## What is here

```
task/    experiment harness — runs a model through the matching-pennies task against Proteus
code/    analysis + verification scripts
data/    lightweight trial-level and audit data (sufficient for every headline statistic)
docs/    claim ledger, expected results, calibration spec, comparison rules
```

### task/
- `run_session.py` — runs one 200-trial session for a chosen model and prompt condition (reads the API key from the `OPENROUTER_API_KEY` environment variable; no key is stored in the code).
- `protean_committed.py` — the Proteus adaptive opponent (Algorithm 2 of Lee et al., 2004). Identical to `code/proteus_committed.py`; the two copies differ only in filename.
- `prompts.py` — the two system prompts and the per-trial user message builder.
- `supplemental_conditions.py` — the ablation, temperature, and relabeling control conditions.
- `api_client.py` — thin OpenRouter wrapper with per-call metadata logging.

The full raw session corpus and compiled workbook these produced are archived on OSF (see **Data availability**).

### code/
- `run_verification.py` — one command that recomputes the headline statistics (integrity counts, main frame effect with paired t / exact Wilcoxon / exact sign test / 95% CI / leave-one-out, counterbalanced replication + Holm, human trace-audit precision/recall + bootstrap + kappa, Figure-2 exact binomial, trace category counts) and prints PASS/FAIL against `docs/EXPECTED_RESULTS.json`.
- `verify_trace_pool.py` — conditional trace regression (odds ratios and adjusted probabilities).
- `verify_calibration.py` — Appendix A null calibration of the Proteus opponent (fixed seeds).
- `verify_brown_rosenthal.py` — Brown–Rosenthal per-session sequential-dependence table.
- `verify_glmm.py` — the complementary trial-level mixed model.
- `proteus_committed.py` — the frozen adaptive opponent, identical to the experiment harness.

### data/
- `trials_compact.csv` — one row per trial for the 98 main and 56 counterbalanced sessions (30,800 rows); the fields needed for the frame effect, replication, GLMM, and Brown–Rosenthal. See `DATA_DICTIONARY_trials_compact.md`.
- `sessions.csv`, `counter_sessions.csv` — per-session summaries.
- `trace_pool.csv` — informed-Anthropic responses with text, for the trace analysis.
- `resolved_labels.csv`, `audit150_key_SEALED.csv` — the 150-item human trace audit and the automatic key.

## Reproduce

```bash
pip install -r requirements.txt        # numpy, pandas, scipy, statsmodels
python code/run_verification.py        # prints PASS N / N
python code/verify_trace_pool.py
python code/verify_calibration.py
python code/verify_brown_rosenthal.py
python code/verify_glmm.py
```

Python 3.10+. All results are deterministic (audit bootstrap seed 20260717; calibration seeds pinned in `verify_calibration.py`).

## Data availability

- **Data (raw corpus + `PACA_Dataset.xlsx` + audit package):** OSF project, DOI `[OSF DOI — insert]`.
- **Code (this repository):** https://github.com/[USER]/[REPO] (optionally archived at Zenodo, DOI `[Zenodo code DOI — insert]`).
- **Preprint:** PsyArXiv, DOI `[PsyArXiv DOI — insert]`.

## License

- Code: MIT (see `LICENSE`).
- Data: CC-BY-4.0 (see `LICENSE-data.md`).

## Citation

See `CITATION.cff`. If you use these materials, please cite the manuscript and the archived DOIs.
