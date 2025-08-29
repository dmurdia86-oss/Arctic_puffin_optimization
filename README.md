# Arctic Puffin Optimization (APO) – Modified Version

This repository contains an **enhanced implementation of the Arctic Puffin Optimization (APO)** algorithm, a bio-inspired metaheuristic optimization technique modeled after the aerial flight and underwater foraging behaviors of Arctic puffins.

---

## Overview

The original APO algorithm balances **exploration** (aerial search & swooping) and **exploitation** (gathering foraging, intensified search, and predator avoidance). In this project, several **improvements** were introduced to further optimize performance on challenging benchmark problems.

---

## Key Modifications

* **Parameter Tuning:** Adjusted behavioral conversion factor *(B)* to better balance exploration and exploitation.
* **Enhanced Diversity Mechanism:** Incorporated modified position update rules to prevent premature convergence.
* **Adaptive Strategies:** Introduced adaptive controls that dynamically adjust based on iteration progress.
* **Refined Levy Flight Usage:** Improved randomization to enhance global search capability.

---

## Experimental Setup

* **Benchmark Suite:** CEC 2017 test functions (29 functions, 30D).
* **Comparisons:** Evaluated against standard APO and other state-of-the-art algorithms.
* **Metrics:** Mean, best, and standard deviation of results over multiple independent runs.

---

## Results

* The modified APO showed **consistent improvements** on a majority of CEC2017 functions.
* Demonstrated **better convergence stability** and reduced risk of local optima.
* Outperformed baseline APO and matched or exceeded several modern optimizers in robustness.

---

# Applications

This modified APO can be extended to:

* Engineering design optimization
* Constrained and unconstrained optimization problems
* High-dimensional search problems

---

## Citation

If you use this work, please cite the original APO paper:

> Wen-chuan Wang et al., *Arctic puffin optimization: A bio-inspired metaheuristic algorithm for solving engineering design optimization*, Advances in Engineering Software, 2024.

