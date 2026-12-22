# CapStone

## Capstone project for Imperial College London

# Bayesian Black-Box Optimisation (BBO) Capstone Project

## Non-Technical Summary
This project applies Bayesian optimisation to solve eight complex, unknown decision-making problems where testing options is slow or expensive—mirroring real-world challenges like tuning industrial machinery, formulating pharmaceuticals, or calibrating machine learning models. Rather than relying on costly trial-and-error, my system builds a statistical map of each problem from limited starting examples, estimates both expected performance and uncertainty across unexplored areas, and intelligently selects the highest-potential next test point each week. Across iterative rounds, this approach systematically balances discovering new possibilities with refining known high-performing configurations to achieve maximum results using minimal evaluations.

## Inputs and Outputs
* **Inputs (`X`):** Continuous vectors strictly bounded within $[0.000000, 0.999999]^d$, formatted as hyphenated six-decimal strings with no spaces for portal submission (e.g., `0.408929-0.412155-0.349637-0.430896` for a 4D query). Dataset sizes scale with dimensionality:
  * **Functions 1–2 (2D):** 10 initial points $\rightarrow$ 12 by Round 3
  * **Function 3 (3D):** 15 initial points $\rightarrow$ 17 by Round 3
  * **Function 4 (4D):** 30 initial points $\rightarrow$ 32 by Round 3
  * **Function 5 (4D):** 20 initial points $\rightarrow$ 22 by Round 3
  * **Function 6 (5D):** 20 initial points $\rightarrow$ 22 by Round 3
  * **Function 7 (6D):** 30 initial points $\rightarrow$ 32 by Round 3
  * **Function 8 (8D):** 40 initial points $\rightarrow$ 42 by Round 3
* **Outputs (`Y`):** Continuous scalar performance signals framed as maximisation objectives, spanning extreme numerical scales (from $\sim 10^{-118}$ on Function 1 to $8662.41$ on Function 5).

## Challenge Objectives
The primary objective is to locate the global maximum of all eight synthetic black-box functions across 13 weekly rounds (Modules 12–24), subject to:
* **Tight Evaluation Budget:** One new query per function per week, with asynchronous portal feedback returned between modules.
* **Unknown, Multi-Modal Surfaces:** Potential noise, flat plateaus, and sharp local peaks prevent gradient-based search.
* **High-Dimensional Sparsity:** In 6D–8D spaces, 30–40 points leave the unit hypercube sparsely covered, creating elevated boundary uncertainty.

## Technical Approach (Living Record: Rounds 1–3)
* **Why Bayesian Optimisation:** Each objective behaves as an expensive, derivative-free black box. Using `scikit-learn`'s `GaussianProcessRegressor` with an anisotropic `ConstantKernel * Matern(nu=2.5) + WhiteKernel` covariance structure and `normalize_y=True` provides closed-form posterior mean ($\mu$) and uncertainty ($\sigma$) estimates from small sample sizes.
* **Evolution Across Rounds 1–3:**
  * *Round 1 (Baseline Exploration):* Used Upper Confidence Bound (`UCB`, `BASE_BETA = 1.96`, scaled upward with dimensionality up to `3.14` in 8D). While useful for initial space-filling, high `beta` pushed several queries toward hypercube corners (`0.000000` / `0.999999`).
  * *Rounds 2–3 (Adaptive Overrides):* Moderated `BASE_BETA` to `1.50` and introduced function-specific `ACQ_OVERRIDES` informed by portal feedback. Switched **Functions 2–6** to Expected Improvement (`EI`, $\eta = 0.01$) to refine promising interior regions and exploit breakthroughs (such as Function 5 surging to `8662.41` in Week 2 and Function 4 hitting `0.5797` in Week 1). Retained moderated `UCB` on **Functions 1, 7, and 8** to continue exploring Function 1's flat plane and sustain momentum in 6D/8D (`1.6238` and `9.7048` in Week 2).
* **SVM Integration:** As data accumulates, a **soft-margin kernel SVM (RBF)** offers a complementary interpretability layer—classifying top-quartile observations as high-performing to delineate promising basins and filter out low-probability regions before optimising the acquisition function.

## Repository Structure
* `CapstoneProjectWeek1.ipynb` – `CapstoneProjectWeek3.ipynb` — Weekly Python notebooks implementing cumulative data loading, Gaussian Process surrogates, and adaptive acquisition functions (`UCB`, `EI`, and `PI`).
* `logs/` — Weekly JSON audit trails tracking inputs, outputs, uncertainty estimates, and strategy shifts (`week_1_bo_log.json` through `week_13_bo_log.json`).
* `plots/` — Convergence curves and 2D surrogate surface visualisations.
* `DATASHEET.md` — Documentation of dataset structure, provenance, and limitations.
* `MODEL_CARD.md` — Documentation of surrogate model assumptions, behaviour, and practical considerations.

## External Data Source
Per project guidelines, raw NumPy dataset archives (`.npy`) are stored externally rather than committed directly to GitHub. Cumulative input and output arrays are hosted via the Imperial College Executive Education Capstone Project Portal (Modules 12–24).

## Key Findings & Best Observed Results
*(Best results table will be finalised upon completing Module 24; current Round 3 baselines below)*
* **Function 1 (2D):** `0.731024-0.733000` $\rightarrow$ `7.7109e-16`
* **Function 2 (2D):** `0.702637-0.926564` $\rightarrow$ `6.1121e-01`
* **Function 3 (3D):** `0.492581-0.611593-0.340176` $\rightarrow$ `-3.4835e-02`
* **Function 4 (4D):** `0.408929-0.412155-0.349637-0.430896` $\rightarrow$ `5.7968e-01`
* **Function 5 (4D):** `0.999999-0.999999-0.999999-0.999999` $\rightarrow$ `8.6624e+03`
* **Function 6 (5D):** `0.520161-0.431178-0.719377-0.999999-0.000000` $\rightarrow$ `-5.7336e-01`
* **Function 7 (6D):** `0.000000-0.258133-0.024879-0.161960-0.362851-0.694361` $\rightarrow$ `1.6238e+00`
* **Function 8 (8D):** `0.000000-0.000000-0.267065-0.000000-0.999999-0.694421-0.000000-0.000000` $\rightarrow$ `9.7048e+00`
