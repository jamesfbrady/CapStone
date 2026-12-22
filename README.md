# CapStone

## Capstone project for Imperial College London

# Bayesian Black-Box Optimisation (BBO) Capstone Project

## 1. Project Overview & Non-Technical Summary
This project applies Bayesian optimisation to solve eight complex, unknown decision-making problems where testing options is slow or expensive—mirroring real-world challenges like tuning industrial machinery, formulating pharmaceuticals, or calibrating machine learning models. Rather than relying on costly trial-and-error, our system builds a statistical map of each problem from limited starting examples, estimates both expected performance and uncertainty across unexplored areas, and intelligently selects the highest-potential next test point each week. This project directly strengthens my ability to design disciplined, evidence-driven experimentation workflows for real-world decisions under uncertainty.

## 2. Inputs, Outputs & Objectives
* **Inputs:** Eight continuous black-box functions (2D–8D) accepting one query per week in `x1-x2-...-xn` format, clipped to `[0.000000, 0.999999]` at six decimal places (e.g., `0.689100-0.909032` for Function 2).
* **Outputs:** A single scalar score per query returned weekly after portal evaluation.
* **Objectives & Constraints:** Maximise all eight unknown functions with no access to internal equations or gradients, under a strict budget of one evaluation per function per week across 13 rounds (Modules 12–24).

## 3. Repository Structure
* `CapstoneProjectWeek1.ipynb` — Week 1 baseline Python implementation (`GaussianProcessRegressor` + `UCB`).
* `CapstoneProjectWeek2.ipynb` — Week 2 update adding cumulative `.npy` appending, `BASE_BETA = 1.50`, and `ACQ_OVERRIDES`.
* `CapstoneProjectWeek3.ipynb` — Week 3 (Stage 2) implementation with Round 1–2 feedback and distance/uncertainty diagnostics across 12–42 observations per function.
* `logs/` — Automatic weekly JSON lab notebooks (`week_1_bo_log.json` through `week_13_bo_log.json`).
* `plots/` — Convergence curves and 2D surrogate surface visualisations.
* `DATASHEET.md` & `MODEL_CARD.md` — Dataset provenance, surrogate assumptions, and limitations.

## 4. Technical Approach (Plain-English Overview)
Our weekly Python pipeline fits an anisotropic Matérn ($\nu=2.5$) + `WhiteKernel` Gaussian Process (`normalize_y=True`) using these transparent controls:
* **Starting Curiosity Dial (`BASE_BETA`):** Controls how strongly the model favours uncertain, unexplored areas over known good spots. Lowered from `1.96` (Round 1) to `1.50` (Rounds 2–3) to curb corner-chasing on the `0.000000` / `0.999999` boundaries.
* **Auto-Adjusting Curiosity Dial (`adaptive_beta`):** Takes `BASE_BETA` and boosts curiosity by 10% per extra dimension above 2D (for emptier high-D spaces), while cooling it down by 4% per week (minimum 60%) to shift toward refining known peaks.
* **Custom Rulebook (`ACQ_OVERRIDES`):** Tailors each function's strategy based on its actual performance—switching Functions 2–6 to Expected Improvement (`EI`) to refine leads and explore the interior, while keeping Functions 1, 7, and 8 on moderated `UCB`.
* **10 Extra Fresh Tries (`n_restarts_optimizer=10`):** Gives the optimiser 10 extra random starting points when fitting the GP curve so it avoids poor local fits.
* **Current High Score (`Best Y`):** Highest output observed so far per function—the benchmark each new query tries to beat.
* **Weekly Lab Notebook (`week_X_bo_log.json`):** Timestamped audit trail saved before portal results arrive to reduce hindsight bias.
* **Validation Idea (SVM):** A soft-margin RBF SVM could act as a future binary guardrail (top-quartile vs. rest) to sanity-check candidate regions without replacing the GP's continuous predictions.

## Strategy Evolution (Rounds 1–3)
* **Round 1:** Uniform `UCB` baseline (`BASE_BETA = 1.96`, up to `adaptive_beta = 3.14` in 8D). Breakthroughs on **F4** (`-4.0255` → `0.5797`) and **F5** (`1088.90` → `1616.63`), though high `beta` pulled several queries to boundaries.
* **Round 2:** Lowered `BASE_BETA` to `1.50` and added `ACQ_OVERRIDES`. **F5** surged to `8662.41`, **F7** hit `1.6238`, **F8** hit `9.7048`, and **F2** recovered to `0.2749`.
* **Round 3:** `EI` refined known basins on **F2**, **F4**, and **F6**, while keeping targeted exploration on **F1**, **F7**, **F8**, and a diagnostic corner probe on **F5**.

## External Data Source
Raw `.npy` dataset archives are hosted externally via the Imperial College Executive Education Capstone Project Portal (Modules 12–24).

## Best Observed Results (Through Round 2 / Stage 2)
* **F1 (2D, $N=12$):** `7.7109e-16` | **F2 (2D, $N=12$):** `0.6112` | **F3 (3D, $N=17$):** *(See `logs/week_3_bo_log.json`)* | **F4 (4D, $N=32$):** `0.5797`
* **F5 (4D, $N=22$):** `8662.41` | **F6 (5D, $N=22$):** `-0.5734` | **F7 (6D, $N=32$):** `1.6238` | **F8 (8D, $N=42$):** `9.7048`
```[cite: 4]

You can paste this straight into `README.md` on GitHub (`jamesfbrady/capstone`) and commit the changes—it is ~590 words, well within the 700-word limit[cite: 4].
