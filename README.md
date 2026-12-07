# CapStone
# Capstone project for Imperial College London
# Bayesian Black-Box Optimisation (BBO) Capstone Project

## Non-Technical Summary
This project applies Bayesian optimisation to solve eight complex, unknown decision-making problems where testing options is slow or expensive—mirroring real-world challenges like tuning industrial machinery, formulating pharmaceuticals, or calibrating machine learning models. Rather than relying on costly trial-and-error, my system builds a statistical map of each problem from limited starting examples, estimates both expected performance and uncertainty across unexplored areas, and intelligently selects the highest-potential next test point each week. Across iterative rounds, this approach systematically balances discovering new possibilities with refining known high-performing configurations to achieve maximum results using minimal evaluations.

## Repository Structure
* `CapstoneProjectWeek1.ipynb` — End-to-end Python implementation using Gaussian Process surrogates and adaptive acquisition functions (`UCB`, `EI`, and `PI`).
* `logs/` — Weekly JSON audit trails tracking inputs, outputs, uncertainty estimates, and strategy shifts (`week_1_bo_log.json` through `week_13_bo_log.json`).
* `plots/` — Convergence curves and 2D surrogate surface visualisations.
* `DATASHEET.md` — Documentation of dataset structure, provenance, and limitations.
* `MODEL_CARD.md` — Documentation of surrogate model assumptions, behaviour, and practical considerations.

## External Data Source
Per project guidelines, raw NumPy dataset archives (`.npy`) are stored externally rather than committed directly to GitHub. Cumulative input and output arrays are hosted via the Imperial College Executive Education Capstone Project Portal (Modules 12–24).

## Key Findings & Methodology Summary
* **Why Bayesian Optimisation:** Each objective function behaves as an expensive, derivative-free black box with potential noise and multiple local optima. Gaussian Processes provide closed-form posterior mean and variance estimates from small sample sizes (10–40 points), enabling sample-efficient sequential decisions.
* **Best Observed Results:** *(This table will be updated upon completing Module 24)*
  * Function 1 (2D): `[Best Input]` $\rightarrow$ `[Best Output]`
  * Function 2 (2D): `[Best Input]` $\rightarrow$ `[Best Output]`
  * Function 3 (3D): `[Best Input]` $\rightarrow$ `[Best Output]`
  * Function 4 (4D): `[Best Input]` $\rightarrow$ `[Best Output]`
  * Function 5 (4D): `[Best Input]` $\rightarrow$ `[Best Output]`
  * Function 6 (5D): `[Best Input]` $\rightarrow$ `[Best Output]`
  * Function 7 (6D): `[Best Input]` $\rightarrow$ `[Best Output]`
  * Function 8 (8D): `[Best Input]` $\rightarrow$ `[Best Output]`
