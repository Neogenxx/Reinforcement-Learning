# Reinforcement Learning Lab

This repository contains the experiments and lab work for **Reinforcement Learning** (BTech Sem 6).

## Experiment 1: Probability & Tensor Foundations

- **Notebook:** `LAB1/Expt1_Probability_Tensors_Student.ipynb`
- **Lab Documents:** (PDFs stored locally, excluded via `.gitignore`)

### Objective
This experiment lays the mathematical and implementation groundwork for reinforcement learning by exploring:

- Probability distributions and sampling
- Tensor operations and foundations used in RL algorithms

These concepts form the basis for state spaces, action spaces, and neural network-based function approximators used in modern RL.

### Tech Stack
- **Python:** 3.14
- **Reinforcement Learning:** `gymnasium`, `stable-baselines3`, `torch`
- **Scientific Computing:** `numpy`, `scipy`, `matplotlib`
- **Virtual Environment:** `.venv/`

### Setup

```bash
# Create and activate a virtual environment
python -m venv .venv
.venv\Scripts\Activate.ps1   # Windows
source .venv/bin/activate    # Linux/Mac

# Install required libraries
pip install matplotlib gymnasium stable-baselines3 torch numpy scipy
```

### Running the Experiment

Open and run the notebook:

```
LAB1/Expt1_Probability_Tensors_Student.ipynb
```

using Jupyter / Jupyter Lab:

```bash
jupyter notebook
```

### License
This is a lab repository for academic purposes.
