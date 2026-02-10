This page documents all configuration parameters used across the system.

## Global Constants
Defined in `ConfigurationParameters`. These set the physical boundaries of the problem.

| Parameter | Default | Units | Description |
|:---|:---:|:---:|:---|
| `force_top_resolution` | `10` | - | Resolution of the force profile along the top edge. |
| `force_side_resolution` | `10` | - | Resolution of the force profile along the side edges. |
| `mesh_top_resolution` | `10` | elements | FEM mesh density (Horizontal). |
| `mesh_side_resolution` | `10` | elements | FEM mesh density (Vertical). |
| `min_density` | `0.01` | $g/cm^3$ | Lower bound for bone density (prevents numerical singularity). |
| `max_density` | `1.74` | $g/cm^3$ | Upper cortical bone density limit. |
| `output_dir` | `"data"` | path | Root directory for logs, models, and datasets. |

**Note:** Mesh and force resolutions must remain consistent between Data Generation and RL training for the Surrogate Model to remain valid.

---

## Biomechanical Physics (Forward Model)
Defined in `SimulationParameters`. These follow the **Weinans et al. (1992)** remodelling theory.

### Material Properties
| Parameter | Default | Units | Physical Significance |
|:---|:---:|:---:|:---|
| `poisson_ratio` | `0.3` | - | Lateral strain ratio. |
| `elastic_modulus_scale` | `3790.0` | MPa | Stiffness scaling factor ($E = B \cdot \rho^3$). |
| `stimulus_threshold` | `0.25` | $J/g$ | The "Lazy Zone" width where no remodelling occurs. |
| `modulus_exponent` | `3.0` | - | Relationship between density and stiffness. |

### Solver Convergence
| Parameter | Default | Description |
|:---|:---:|:---|
| `time_steps` | `250` | Maximum iterations for a single FEA simulation to reach steady-state. |
| `convergence_tolerance` | `1e-9` | Accuracy threshold for the density delta ($\Delta\rho$). |
| `density_element_order` | `0` | DG0 (Discontinuous Galerkin) elements used for density fields. |

---

## RL Agent
Defined in `RLParameters`. Controls the behaviour of the Inverse Solver.

### Environment Dynamics
* **`max_steps` (25):** The "episode budget." The agent must find the correct force within 25 adjustments.
* **`force_boundary` (200.0 N):** Clamps the agent's action space to realistic loading limits.
* **`per_step_force_change` (10.0 N):** Prevents erratic "teleporting" of force magnitudes between steps.

### PPO Optimisation
| Parameter | Default | Description |
|:---|:---:|:---|
| `learning_rate` | `1e-3` | Initial step size for gradient updates. |
| `n_steps` | `2048` | Horizon for computing Generalised Advantage Estimation (GAE). |
| `batch_size` | `64` | Sub-sample size for the SGD optimizer. |
| `ent_coef` | `0.01` | Encourages exploration by penalizing a deterministic policy. |

### Run Execution & Hardware
* **`forward_type`:** Set to `"surrogate"` for RL training (High Speed) or `"fenics"` for final validation (High Accuracy).
* **`number_of_environments`:** Number of parallel CPU processes for vectorised training.
* **`device`:** Automatically set to `"cuda"` if a GPU is detected, otherwise defaults to `"cpu"`.

---

## Modifying Configuration

Configuration can be modified in three ways:

### 1. Edit Source Code
Modify default values in the dataclass definitions.

### 2. Pass via CLI
Some modules accept command-line arguments:
```bash
python -m bone_remodelling.main generate_forward_data --samples 50000 --type triangular
```
### 3. Programmatic Override
When using as a library:
```Python
from bone_remodelling.parameters import ConfigurationParameters

config = ConfigurationParameters(
    mesh_top_resolution=20,
    mesh_side_resolution=20,
    seed=42
)
```