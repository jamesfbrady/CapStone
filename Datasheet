# Datasheet: Bayesian Black-Box Optimisation Capstone Dataset

## 1. Motivation & Context
* **Purpose:** Created for the Imperial College Business School Executive Education ML & AI Capstone Project (modeled after the NeurIPS 2020 Black-Box Optimisation Challenge) to benchmark sample-efficient sequential optimisation algorithms under strict evaluation budgets.
* **Domain Analogies:** Synthetic black-box functions representing real-world expensive experiments (e.g., chemical synthesis, hyperparameter tuning, and structural design) where internal equations and gradients are hidden.

## 2. Composition & Structure
* **Instances:** Eight independent continuous black-box functions (`function_1` through `function_8`) ranging from 2 to 8 dimensions.
* **Initial Dataset Breakdown:**
  * Function 1 (2D): 10 initial points `(10, 2)`
  * Function 2 (2D): 10 initial points `(10, 2)`
  * Function 3 (3D): 15 initial points `(15, 3)`
  * Function 4 (4D): 30 initial points `(30, 4)`
  * Function 5 (4D): 20 initial points `(20, 4)`
  * Function 6 (5D): 20 initial points `(20, 5)`
  * Function 7 (6D): 30 initial points `(30, 6)`
  * Function 8 (8D): 40 initial points `(40, 8)`
* **Sequential Augmentation:** One new input–output pair `(x_t, y_t)` per function is appended weekly across 13 submission rounds (Modules 12–24).
* **Format & Domain:** Stored as 64-bit floating-point NumPy arrays (`initial_inputs.npy`, `initial_outputs.npy`). All input coordinates lie strictly within $[0.000000, 0.999999]^d$. Outputs are continuous scalar values framed as maximisation objectives.

## 3. Collection & Preprocessing
* **Data Generation:** Initial observations were pre-sampled and provided by the course platform; subsequent points are generated interactively by querying the Capstone Project Portal once per module.
* **Preprocessing:** Input coordinates are clipped to $[0.000000, 0.999999]$ and rounded to six decimal places for portal submission. Target values (`Y`) are standardised internally (`normalize_y=True`) during Gaussian Process fitting to handle multi-order-of-magnitude scale differences across functions.

## 4. Limitations & Ethical Considerations
* **Synthetic Benchmark Scope:** While structurally representative of non-convex, noisy real-world response surfaces, the functions are synthetic mathematical benchmarks and do not contain personal, sensitive, or demographic human data.
* **Sparse Coverage in High Dimensions:** Even with 40 initial points in 8D (Function 8), coverage of the $[0, 1]^8$ hypercube is extremely sparse, creating boundary uncertainty effects that must be accounted for during modelling.
