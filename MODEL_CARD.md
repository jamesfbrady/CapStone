# Model Card: Gaussian Process Bayesian Optimiser

## 1. Model Details
* **Model Architecture:** Probabilistic surrogate model using `scikit-learn`'s `GaussianProcessRegressor` paired with multi-start `L-BFGS-B` acquisition optimisation (`scipy.optimize.minimize`).
* **Covariance Kernel:** Anisotropic `ConstantKernel * Matern(nu=2.5) + WhiteKernel`.
  * `Matern(nu=2.5)` models twice-differentiable functions without over-smoothing sharp local peaks.
  * Automatic Relevance Determination (`length_scale=np.ones(dim)`) learns independent sensitivity scales per input variable.
  * `WhiteKernel` accounts for observation noise in black-box evaluations.
* **Acquisition Functions:**
  * **Upper Confidence Bound (`UCB`):** $\mu(x) + \beta\sigma(x)$ with dimensionality-aware and week-decaying $\beta$ (starting from $\beta = 1.96$).
  * **Expected Improvement (`EI`) & Probability of Improvement (`PI`):** Computed with exploration margin $\eta = 0.01$ and numerical stability guard ($\epsilon = 10^{-12}$) for comparative diagnostics and late-stage exploitation.

## 2. Intended Use
* **Primary Use:** Sequential decision-making to maximise unknown, derivative-free continuous functions under tight evaluation budgets (1 query per week across 13 weeks).
* **Out-of-Scope Use:** Not suited for discrete/categorical search spaces without specialized kernels, or massive datasets ($N > 5,000$) where exact $O(N^3)$ GP matrix inversion becomes computationally prohibitive.

## 3. Assumptions & Behaviour
* **Stationarity & Smoothness:** Assumes function correlations depend on pairwise distances governed by the Matérn kernel and that noise is homoscedastic Gaussian.
* **Exploration–Exploitation Dynamics:** Early iterations weight posterior uncertainty $\sigma(x)$ heavily to map unexplored gaps; later iterations decay $\beta$ or switch to `EI`/`PI` to refine promising peaks.

## 4. Limitations & Interpretability
* **Boundary Bias in High Dimensions:** In 5D–8D spaces, GP uncertainty peaks near hypercube corners (`0.000000` or `0.999999`), which can cause high-$\beta$ UCB queries to probe boundaries before interior regions.
* **Flat-Gradient Regions:** On functions with near-zero flat plains and isolated narrow spikes (e.g., Function 1), initial length-scale hyperparameters may hit optimisation bounds until a non-zero signal region is discovered.
* **Interpretability:** Learned ARD length scales provide direct insight into feature sensitivity—shorter learned length scales indicate input dimensions that strongly drive output variations.
