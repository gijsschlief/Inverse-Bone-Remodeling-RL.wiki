# System Architecture

## Core Modules

### 1. Forward Model (`forward_model/`)
*The physical engine of the framework.*
* **Purpose:** Simulates bone remodeling via Finite Element Analysis (FEA) using FEniCS.
* **Scientific Basis:** Weinans et al. (1992) theory (Poisson's ratio: 0.3, Modulus scaling: 3790, Exponent: 3.0).
* **Input:** Multi-axial force profiles (Load Form Builder).
* **Output:** Steady-state bone density fields ($N \times N$ arrays).
* **Implementation:** `DensitySimulation` class with modular builders for boundary conditions and stiffness matrices.

---

### 2. Forward Data (`forward_data/`)
*The bridge between physics and machine learning.*
* **Purpose:** Large-scale dataset generation for surrogate and inverse model training.
* **Data Strategy:** * **Merger:** High-variance force combinations for broad surrogate generalization.
    * **Triangular:** Targeted distributions for baseline inverse testing.
* **Format:** Optimized `.jsonl` streaming for high-throughput I/O.
* **Key Files:** `generator.py` (orchestrator), `triangular_profiles.py`.

---

### 3. Surrogate Model (`surrogate_model/`)
*The high-speed emulator for RL optimization.*
* **Purpose:** A neural network approximation to bypass expensive FEniCS computations.
* **Performance:** Accelerates inference from ~seconds per simulation to ~milliseconds (approx. 1000x speedup).
* **Architecture:** Fully connected Deep Neural Network (MLP) mapping force vectors to density fields.
* **Key Files:** `train_surrogate.py`, `surrogate_predictor.py`.

---

### 4. Inverse Model (`inverse_model/`)
*The supervised learning baseline.*
* **Purpose:** Direct mapping from morphology (density) back to the loading environment (force).
* **Role:** Serves as a performance baseline for the RL agent.
* **Constraint:** Explicitly addresses the "ill-posed" nature of bone remodeling (non-unique solutions).
* **Key Files:** `train_inverse.py`, `evaluate_inverse.py`.

---

### 5. RL Model (`rl_model/`)
*The optimization agent solving the inverse problem.*
* **Purpose:** A PPO-driven agent that "discovers" force profiles to match target bone morphologies.
* **Agent Logic:** * **Algorithm:** Proximal Policy Optimization (PPO).
    * **Action Space:** Continuous adjustments to force peak, location, and magnitude.
    * **Reward:** Similarity-based (SSIM) or Negative MSE between predicted and target densities.
* **Key Files:** `BoneRemodelingEnvironment` (Gymnasium wrapper), `run_rl_environment.py`.

---

### 6. Analysis & Visualization (`analysis/`)
*The metrics and publication-ready output engine.*
* **Purpose:** Quantitative evaluation and figure generation.
* **Capabilities:** Parameter sweeps, convergence plots, and diversity metrics.
* **Visualization:** Matplotlib-based force profile overlays and density animations.
* **Key Files:** `cli.py` (central dispatch), `plotting_utils.py`.

---

## Technical Summary

| Module | Primary Technology | Input | Output |
| :--- | :--- | :--- | :--- |
| **Forward** | FEniCS (FEM) | Forces | Density Field |
| **Data** | Multiprocessing | Parameters | `.jsonl` Dataset |
| **Surrogate** | PyTorch (MLP) | Forces | Predicted Density |
| **Inverse** | PyTorch (CNN/MLP) | Density | Predicted Forces |
| **RL** | Stable Baselines3 | Target Density | Optimized Forces |