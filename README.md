# CapStone

## Capstone project for Imperial College London

# Bayesian Black-Box Optimisation (BBO) Capstone Project

## Non-Technical Summary
This project applies Bayesian optimisation to solve eight complex, unknown decision-making problems where testing options is slow or expensive—mirroring real-world challenges like tuning industrial machinery, formulating pharmaceuticals, or calibrating machine learning models. Rather than relying on costly trial-and-error, our system builds a statistical map of each problem from limited starting examples, estimates both expected performance and uncertainty across unexplored areas, and intelligently selects the highest-potential next test point each week. Across iterative rounds, this approach systematically balances discovering new possibilities with refining known high-performing configurations to achieve maximum results using minimal evaluations.

## Repository Structure
* `CapstoneProjectWeek1.ipynb` — Week 1 baseline Python implementation using Gaussian Process surrogates and Upper Confidence Bound (`UCB`).
* `CapstoneProjectWeek2.ipynb` — Week 2 update adding cumulative `.npy` appending, moderated exploration (`BASE_BETA = 1.50`), and per-function strategy overrides (`ACQ_OVERRIDES`).
* `CapstoneProjectWeek3.ipynb` — Week 3 (Stage 2) implementation incorporating Round 1–2 feedback, diagnostic distance/uncertainty checks, and refined queries across 12–42 observations per function.
* `logs/` — Automatic weekly lab notebooks (`week_1_bo_log.json` through `week_13_bo_log.json`) recording every query, prediction, uncertainty estimate, backup option, and strategy mode before portal feedback is received.
* `plots/` — Convergence curves and 2D surrogate surface visualisations.
* `DATASHEET.md` — Documentation of dataset structure, provenance, and limitations.
* `MODEL_CARD.md` — Documentation of surrogate model assumptions, behaviour, and practical considerations.

## How the Strategy Works (Plain-English Overview)
Instead of relying on black-box trial and error, our weekly Python pipeline uses a few simple, transparent controls:
* **Starting Curiosity Dial (`BASE_BETA`):** Sets how strongly the model favours uncertain, unexplored areas over known good spots. Lowered from `1.96` in Round 1 to `1.50` in Rounds 2–3 to curb corner-chasing on the `0.000000` / `0.999999` boundaries.
* **Auto-Adjusting Curiosity Dial (`adaptive_beta`):** Takes `BASE_BETA` and tweaks it automatically for each function and week—boosting curiosity by 10% for every extra dimension above 2D (because higher-dimensional spaces are emptier) and cooling it down by 4% per week (to a minimum of 60%) so later rounds focus on refining known peaks.
* **Custom Rulebook (`ACQ_OVERRIDES`):** Instead of using the exact same rule for every function, each one gets a custom strategy based on how it actually performed. Functions 2–6 use Expected Improvement (`EI`) to refine strong leads and pull back into the interior, while Functions 1, 7, and 8 keep exploring uncertain ground with moderated `UCB`.
* **10 Extra Fresh Tries (`n_restarts_optimizer=10`):** When fitting the Gaussian Process curve to the data, the script gives the optimiser 10 extra tries from random starting points so it finds the best-fitting shape instead of getting stuck on a poor first guess.
* **Current High Score (`Best Y`):** The single highest output observed so far for each function, serving as the benchmark every new query tries to beat.
* **Weekly Lab Notebook (`week_X_bo_log.json`):** An automatic timestamped audit trail saved to Google Drive (and committed to `logs/`) before portal results arrive, helping reduce hindsight bias and track where assumptions were right or wrong.

## Strategy Evolution & Round 1–3 Highlights
* **Round 1 (Uniform Global Baseline):** Paired an anisotropic Matérn ($\nu=2.5$) + `WhiteKernel` GP (`normalize_y=True`) exclusively with `UCB` (`BASE_BETA = 1.96`, reaching `adaptive_beta = 3.14` in 8D). Produced breakthroughs on **F4** (`-4.0255` → `0.5797`) and **F5** (`1088.90` → `1616.63`), though high `beta` pushed several queries onto outer boundaries.
* **Round 2 (Moderated Exploration & Custom Rules):** Lowered `BASE_BETA` to `1.50` and introduced `ACQ_OVERRIDES` (switching F2–F6 to `EI`). **F5** surged to `8662.41`, **F7** climbed to `1.6238`, **F8** hit `9.7048`, and **F2** recovered to `0.2749`.
* **Round 3 (Model-Guided Refinement & Diagnostic Probes):** With 12–42 observations per function, `EI` tightly refined known basins on **F2**, **F4**, and **F6**, while keeping targeted exploration on flat/high-dimensional spaces (**F1**, **F7**, **F8**) and a diagnostic corner probe on **F5** to test whether `x1` alone drives the surge.

## External Data Source
Per project guidelines, raw NumPy dataset archives (`.npy`) are stored externally rather than committed directly to GitHub. Cumulative input and output arrays are hosted via the Imperial College Executive Education Capstone Project Portal (Modules 12–24).

## Best Observed Results (Updated Through Round 2 / Stage 2)
*(Update this table weekly through Module 24)*
* **Function 1 (2D, $N=12$):** `Best Y = 7.7109e-16`
* **Function 2 (2D, $N=12$):** `Best Y = 0.6112`
* **Function 3 (3D, $N=17$):** *(See `logs/week_3_bo_log.json`)*
* **Function 4 (4D, $N=32$):** `Best Y = 0.5797`
* **Function 5 (4D, $N=22$):** `Best Y = 8662.41`
* **Function 6 (5D, $N=22$):** `Best Y = -0.5734`
* **Function 7 (6D, $N=32$):** `Best Y = 1.6238`
* **Function 8 (8D, $N=42$):** `Best Y = 9.7048`
