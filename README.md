# Foundational ML: First-Principles Implementation

## Overview
This repository contains low-level implementations of fundamental machine learning algorithms. By avoiding high-level abstractions like Scikit-Learn for the core logic, this project demonstrates a deep understanding of gradient descent, weight optimization, and the mathematical mechanics of linear classifiers.

## Implemented Algorithms
- **Perceptron Classifier:** A binary linear classifier implemented from scratch using NumPy. Features include configurable learning rates and convergence monitoring.
- **Polynomial Regression:** Implementation of non-linear mapping using basis function expansion and least-squares optimization.
- **Decision Boundary Visualization:** Custom plotting logic to visualize how the Perceptron learns to separate feature spaces.

## Technical Highlights
- **Vectorized Implementation:** Leveraged NumPy for efficient matrix operations, avoiding slow Python loops.
- **Optimization:** Developed stochastic gradient descent (SGD) logic for weight updates.
- **Analysis:** Visualized the impact of learning rate ($\eta$) on convergence stability.

## Structure
- `Linear_Optimization_and_Classifiers.ipynb`: Main implementation and experimental log.
- `requirements.txt`: Standard environment setup (NumPy, Matplotlib, Pandas).
