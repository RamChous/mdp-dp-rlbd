# Assignment 2 — MDPs and Dynamic Programming

**Course:** Reinforcement Learning for Big Data  
**Student:** Rakhmettula Ramazan | BDA-2406 | 240511

## Overview

This project models stochastic warehouse robot navigation as a finite Markov Decision Process (MDP). It implements iterative policy evaluation, policy iteration, and value iteration from scratch, investigates discount-factor sensitivity, verifies the results through Monte Carlo simulation, and validates the algorithms on FrozenLake 8×8.

## Files

- `Assignment2_RLBD.ipynb` — implementation, experiments, and visualizations.
- `Assignment2_RLBD_Report.pdf` — report containing results and conclusions.

## How to run

Install the required Python packages:

```bash
pip install numpy pandas matplotlib gymnasium jupyter
```

Open the notebook and run all cells in order:

```bash
jupyter notebook Assignment2_RLBD.ipynb
```

The notebook can also be executed in Google Colab.

## Key results

| Method | Environment | V(start) | Success rate |
|---|---|---:|---:|
| Random Policy | Warehouse | -38.4221 | 0.22% |
| Policy Iteration | Warehouse | -12.4682 | 55.46% |
| Value Iteration | Warehouse | -12.4682 | 55.46% |
| Policy / Value Iteration | FrozenLake 8×8 | 0.4146 | 86.06% |

Policy iteration and value iteration produced identical optimal warehouse policies. Monte Carlo simulation supported the consistency of the computed optimal value.

## Reproducibility

Warehouse generation uses Student ID `240511` as the random seed. The default discount factor is `0.95`, and the slip probability is `0.30`. Simulation results are averaged across five seeds (240511–240515).
