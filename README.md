# AI-RD Parametric Curve Parameter Estimation

## Project Overview

This project estimates the unknown parameters of a nonlinear parametric curve using Differential Evolution optimization. The objective is to recover the parameters θ (Theta), M, and X from a given set of x-y coordinates by minimizing the L1 (Manhattan) distance between the predicted curve and the observed dataset.

The implementation includes data exploration, mathematical modelling, parameter optimization, visualization, and detailed error analysis.

---

## Problem Statement

Given a dataset containing sampled x-y coordinates of a nonlinear parametric curve, estimate the unknown parameters:

- θ (Theta)
- M
- X

The estimated parameters should reconstruct the original curve as accurately as possible using Differential Evolution optimization.

---

## Mathematical Model

The parametric equations used in this project are:

**x(t)**

```math
x(t)=t\cos(\theta)-e^{M|t|}\sin(0.3t)\sin(\theta)+X
```

**y(t)**

```math
y(t)=42+t\sin(\theta)+e^{M|t|}\sin(0.3t)\cos(\theta)
```

where:

- θ = Rotation angle
- M = Exponential scaling parameter
- X = Horizontal translation
- 6 ≤ t ≤ 60

---

## Methodology

The complete workflow is:

1. Load the dataset
2. Perform exploratory data analysis
3. Visualize the dataset
4. Implement the parametric equations
5. Generate the parameter t
6. Define the objective function using L1 distance
7. Apply Differential Evolution optimization
8. Estimate θ, M and X
9. Generate the predicted curve
10. Compare original and predicted curves
11. Perform detailed error analysis

---

## Repository Structure

```
AI-RD-Parametric-Curve-Parameter-Estimation
│
├── AI_R&D_Parametric_Curve_Parameter_Estimation.ipynb
├── xy_data.csv
├── README.md
├── requirements.txt
├── .gitignore
├── LICENSE
├── images/
└── results/
```

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- Jupyter Notebook

---

## Optimization Technique

The unknown parameters are estimated using **Differential Evolution**, a population-based global optimization algorithm.

The optimization minimizes the total **L1 (Manhattan) distance** between the predicted curve and the observed dataset.

---

## Results

The optimized parameters successfully reconstruct the original curve with a low L1 matching error.

The notebook also includes:

- Original curve visualization
- Predicted curve visualization
- Overlay comparison
- Largest error visualization
- Point-wise L1 error analysis
- Top-20 error analysis
- Error distribution histogram

---

## How to Run

Clone the repository:

```bash
git clone https://github.com/SaicharanMaturu/AI-RD-Parametric-Curve-Parameter-Estimation.git
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
AI_R&D_Parametric_Curve_Parameter_Estimation.ipynb
```

Run all cells sequentially.

---

## Future Work

Possible future improvements include:

- Comparison with L2 distance optimization
- Alternative optimization algorithms such as CMA-ES and Particle Swarm Optimization
- Robust parameter estimation under noisy observations
- Faster nearest-neighbor matching techniques
- Extension to more complex nonlinear parametric models

---

## Author

**Sai Charan Maturu**

GitHub: https://github.com/SaicharanMaturu
