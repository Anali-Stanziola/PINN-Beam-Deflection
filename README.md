# Physics-Informed Neural Networks for Beam Deflection

Final project for **MAE 551/451 – Machine Learning** at Arizona State University.

## Authors

- Gabriela Gonzalez Ayala
- Anali Stanziola Tejeira 

## Overview

This project uses Physics-Informed Neural Networks (PINNs) to predict the transverse deflection of Euler–Bernoulli beams. The beam governing equation and boundary conditions are included directly in the training loss, with the required derivatives computed using PyTorch automatic differentiation.

Analytical solutions are generated independently with SymPy and used to evaluate the PINN predictions.

The project includes two studies:

1. Beam response under different distributed loads.
2. Beam response under different boundary conditions.

## Governing Equation

The Euler–Bernoulli beam equation is

\[
EI\frac{d^4w}{dx^4} = q(x)
\]

where:

- `w(x)` is the transverse beam deflection
- `q(x)` is the distributed load
- `E` is Young's modulus
- `I` is the second moment of area

A nondimensional form of the equation is used during PINN training to improve numerical conditioning.

## Experiments

### 1. Distributed Loads

A simply supported beam is analyzed under four distributed loading cases:

- Uniform
- Linear
- Quadratic
- Fourth-order polynomial

The same PINN architecture and training procedure are used across all four cases.

### 2. Boundary Conditions

A beam under uniform distributed loading is analyzed using three boundary-condition configurations:

- Pinned–Pinned
- Fixed–Free (Cantilever)
- Fixed–Fixed

The network architecture remains unchanged, while the boundary-condition terms in the physics-informed loss are adjusted for each configuration.

## PINN Setup

The model uses:

- 4 hidden layers
- 40 neurons per hidden layer
- `tanh` activation functions
- 150 collocation points
- 64-bit floating-point precision
- PyTorch automatic differentiation through the fourth spatial derivative
- Adam optimization followed by L-BFGS refinement

## Beam Parameters

- Beam length: `L = 2.0 m`
- Young's modulus: `E = 200 GPa`
- Second moment of area: `I = 8.333e-6 m^4`
- Characteristic distributed load: `q0 = 10,000 N/m`

## Evaluation

PINN predictions are compared with the corresponding analytical solutions using:

- Relative L2 error
- Maximum absolute error
- Pointwise absolute error
- Maximum beam deflection
- Training-loss convergence

## Requirements

- Python 3
- NumPy
- Pandas
- SymPy
- PyTorch
- Matplotlib

## Running the Project

The complete project is contained in `MAE551Final.ipynb` and can be run directly in Google Colab.

1. Open or upload `MAE551Final.ipynb` in Google Colab.
2. Run the notebook cells in order.
3. The notebook trains the PINN models, generates the analytical reference solutions, evaluates the predictions, and produces the corresponding plots and output files.
