# Physics-Informed Neural Networks for Beam Deflection

Final project for **MAE 551/451 – Machine Learning** at Arizona State University.

## Authors

- Gabriela Gonzalez Ayala
- Anali Stanziola Tejeira

## Overview

This project implements a Physics-Informed Neural Network (PINN) for predicting the transverse deflection of Euler–Bernoulli beams. The model is implemented in PyTorch and uses automatic differentiation to incorporate the governing physics and boundary conditions into the training process.

Analytical solutions generated with SymPy are used as independent references for evaluating the PINN predictions.

The project contains two numerical studies:

- Different distributed loading functions
- Different beam boundary conditions

## Numerical Studies

### Distributed Loads

A simply supported beam is evaluated under:

- Uniform load
- Linear load
- Quadratic load
- Fourth-order polynomial load

The same PINN architecture and training procedure are used for each case.

### Boundary Conditions

Under uniform distributed loading, three beam configurations are evaluated:

- Pinned–Pinned
- Fixed–Free (Cantilever)
- Fixed–Fixed

The network architecture remains unchanged, while the boundary-condition terms in the loss function are modified for each configuration.

## Model Setup

- 4 hidden layers
- 40 neurons per hidden layer
- `tanh` activation
- 150 collocation points
- 64-bit floating-point precision
- Adam optimization followed by L-BFGS refinement
- PyTorch automatic differentiation

## Physical Parameters

- Beam length: `L = 2.0 m`
- Young's modulus: `E = 200 GPa`
- Second moment of area: `I = 8.333e-6 m^4`
- Characteristic distributed load: `q0 = 10,000 N/m`

## Evaluation

The PINN predictions are compared with analytical reference solutions using:

- Relative L2 error
- Maximum absolute error
- Pointwise absolute error
- Maximum beam deflection
- Training-loss convergence

## Repository Files

- `MAE551Final.ipynb` – Complete Jupyter notebook for running the project
- `mae551final.py` – Python version of the implementation
- `README.md` – Project documentation

## Requirements

- Python 3
- NumPy
- Pandas
- SymPy
- PyTorch
- Matplotlib

## How to Run

The project can be run directly in **Google Colab**.

1. Open or upload `MAE551Final.ipynb` in Google Colab.
2. Run the notebook cells in order.
3. The notebook trains the PINN models, generates the analytical reference solutions, evaluates the predictions, and produces the corresponding plots and output files.
