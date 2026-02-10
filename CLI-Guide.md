# CLI Guide
### 1. Forward Model Animation

Create visualisations of the bone remodelling process.

```bash
python -m bone_remodelling.main animate_forward_model --type validation --animator matplotlib
```

### 2. Generate Forward Data

Generate training datasets for surrogate and inverse models.

```bash

# Generate merger-type data (100k samples)
python -m bone_remodelling.main generate_forward_data --samples 100000 --type merger

# Generate triangular-type data (50k samples)
python -m bone_remodelling.main generate_forward_data --samples 50000 --type triangular
```

### 3. Train Surrogate Model

Train a neural network to approximate the forward model.
```bash

python -m bone_remodelling.main train_surrogate
```

### 4. Evaluate Surrogate Model

Assess surrogate model accuracy against the true forward model.
```bash

python -m bone_remodelling.main evaluate_surrogate
```

### 5. Train Inverse Model

Train a baseline supervised learning model for comparison.
```bash

python -m bone_remodelling.main train_inverse
```

### 6. Evaluate Inverse Model

Evaluate the baseline inverse model performance.
```bash

python -m bone_remodelling.main evaluate_inverse
```

### 7. Train RL Agent

Train the PPO agent to solve the inverse problem.
```bash

python -m bone_remodelling.main train_rl
```

### 8. Evaluate RL Agent

Test the trained RL agent on validation data.
```bash

python -m bone_remodelling.main evaluate_rl
```

### 9. Analysis Tools

Run various analysis and visualisation tools.
```bash

python -m bone_remodelling.main analysis
```

### 10. Full Training Pipeline

Run the complete training sequence for all models.
```bash

python -m bone_remodelling.main train_all
```
Training sequence:  
* Generate 100k merger-type samples  
* Train surrogate model  
* Generate 50k triangular samples  
* Train inverse baseline  
* Train the RL agent  

### 11. Full Evaluation Pipeline

Run a complete evaluation for all models.
```bash

python -m bone_remodelling.main evaluate_all
```