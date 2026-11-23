# Reinforcement Learning Lab

This repository contains the **Reinforcement Learning Lab** experiments and resources for the course.

## Overview

A collection of hands-on reinforcement learning experiments, implemented and explored by me.

## Tech Stack

- **Python:** 3.14
- **Reinforcement Learning:** `gymnasium`, `stable-baselines3`, `torch`
- **Scientific Computing:** `numpy`, `scipy`, `matplotlib`
- **Environment:** Virtual environment via `.venv/`

## Setup

```bash
# Create and activate a virtual environment
python -m venv .venv
.venv\Scripts\Activate.ps1   # Windows
source .venv/bin/activate    # Linux/Mac

# Install required libraries
pip install matplotlib gymnasium stable-baselines3 torch numpy scipy
```

## Running the Experiments

Open and run the Jupyter notebooks in the repository using:

```bash
jupyter notebook
```

## Repository Structure

```
.
├── .gitignore        # Ignores .venv/, PDFs, text files, etc.
├── README.md
└── LAB1/             # Lab experiment files
    └── *.ipynb       # Experiment notebooks
```

## License

This is a lab repository for academic purposes.
