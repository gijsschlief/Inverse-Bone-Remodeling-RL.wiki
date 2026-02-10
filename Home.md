# Inverse Bone Remodelling with Reinforcement Learning

Welcome to the wiki for the **Inverse-Bone-Remodeling-RL** project! This repository implements a Reinforcement Learning framework to solve the inverse bone remodelling problem using Proximal Policy Optimisation (PPO).

## 🎓 Project Overview

**Author:** Gijs Schlief

This project tackles the inverse bone remodelling problem: given an observed bone morphology, determine the mechanical loading conditions that produced it. While the forward problem predicts bone density changes from known loads, this framework uses RL to identify unknown mechanical loading from bone structure.

## 🏗️ Architecture (Parser Branch)

The parser branch contains a completely refactored codebase with improved structure and usability.

### Package Structure
```
bone_remodelling/ 
├── main.py # Unified CLI entry point 
├── parameters.py # Global configuration 
├── forward_model/ # FEniCS-based bone remodelling simulation 
├── forward_data/ # Training data generation 
├── surrogate_model/ # Neural network surrogate for forward model 
├── inverse_model/ # Baseline supervised learning approach 
├── rl_model/ # PPO agent implementation 
└── analysis/ # Analysis and visualisation tools
```


## Quick Start

### Installation (Linux/WSL2)

```bash
git clone https://github.com/gijsschlief/Inverse-Bone-Remodeling-RL.git
cd Inverse-Bone-Remodeling-RL
git checkout parser
pip install poetry
poetry install
```

### Using the CLI

The parser branch provides a unified command-line interface:
bash

python -m bone_remodelling.main <module> [options]

### Available modules:

    animate_forward_model - Create density animations
    generate_forward_data - Generate training data
    train_surrogate - Train surrogate models
    evaluate_surrogate - Evaluate surrogate performance
    train_inverse - Train baseline inverse models
    evaluate_inverse - Evaluate inverse models
    train_rl - Train RL agents
    evaluate_rl - Evaluate RL agents
    analysis - Run analysis tools
    train_all - Train all models in sequence
    evaluate_all - Evaluate all models

## Wiki Pages

    [Home](https://github.com/copilot/c/Home) - This page
    [CLI Guide](https://github.com/copilot/c/CLI-Guide) - Detailed command-line interface documentation
    [Architecture](https://github.com/copilot/c/Architecture) - System architecture and module details
    [Configuration](https://github.com/copilot/c/Configuration) - Configuration parameters explained
    [Results](https://github.com/copilot/c/Results) - Key findings and performance comparisons

## External Resources

    [Original Paper by Weinans et al. 1992](https://pubmed.ncbi.nlm.nih.gov/1429895/)
    [Bansod's Bone Remodelling Implementation](https://github.com/YDBansod/Bone_Remodelling)

## Contact
For questions or collaboration, please open an issue.