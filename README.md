# Physics-Informed Neural Networks for Beam Deflection

Final project for **MAE 551/451 – Machine Learning** at Arizona State University.

**Authors**
- Anali Stanziola Tejeira
- Gabriela Gonzalez Ayala

## Project Overview

This project develops a Physics-Informed Neural Network (PINN) to predict the transverse deflection of Euler-Bernoulli beams.

The PINN incorporates the fourth-order Euler-Bernoulli governing equation and the corresponding boundary conditions directly into the training loss using automatic differentiation.

Independent analytical solutions are generated using SymPy and used as reference solutions to evaluate the PINN predictions.

Two numerical studies are performed:

1. **Generalization across distributed loads**
2. **Generalization across boundary conditions**

## Governing Equation

The Euler-Bernoulli beam equation is

EI d⁴w/dx⁴ = q(x),

where:

- `w(x)` is the transverse beam deflection,
- `q(x)` is the distributed load,
- `E` is Young's modulus,
- `I` is the second moment of area.

The computational model uses a nondimensional formulation for improved numerical conditioning.

## Experiment 1: Distributed Loading

A simply supported beam is evaluated under four distributed loading cases:

1. Uniform load
2. Linear load
3. Quadratic load
4. Fourth-order polynomial load

The same PINN architecture and training procedure are maintained across all four cases.

## Experiment 2: Boundary Conditions

Under uniform distributed loading, the PINN is evaluated for three classical Euler-Bernoulli boundary-condition regimes:

1. Pinned-Pinned
2. Fixed-Free (Cantilever)
3. Fixed-Fixed

The neural-network architecture remains unchanged while the physics-informed boundary-condition loss is modified for each case.

## PINN Architecture

The implemented neural network uses:

- 4 hidden layers
- 40 neurons per hidden layer
- `tanh` activation functions
- 150 collocation points
- 64-bit floating-point precision
- PyTorch automatic differentiation through the fourth spatial derivative

Training is performed in two stages:

1. Adam optimizer
2. L-BFGS refinement

## Physical Parameters

The beam parameters used in the study are:

- Beam length: `L = 2.0 m`
- Young's modulus: `E = 200 GPa`
- Second moment of area: `I = 8.333e-6 m^4`
- Characteristic distributed load: `q0 = 10,000 N/m`

## Evaluation

PINN predictions are compared against independently generated analytical solutions using:

- Relative L2 error
- Maximum absolute error
- Pointwise absolute error
- Maximum beam deflection
- Training-loss convergence

## Requirements

The project uses:

- Python 3
- NumPy
- Pandas
- SymPy
- PyTorch
- Matplotlib

The notebook can be executed directly in **Google Colab**, where the required Python environment can be installed or accessed.

## How to Run

### Google Colab

1. Open `MAE551Final.ipynb`.
2. Select **Open in Colab** or upload the notebook to Google Colab.
3. Run all cells sequentially.
4. The script trains the PINN models, evaluates them against the analytical solutions, and generates the output files.

