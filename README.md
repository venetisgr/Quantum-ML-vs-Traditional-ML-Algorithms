# Quantum-ML-vs-Traditional-ML-Algorithms

Notebooks that benchmark **Quantum Machine Learning** against **Traditional Machine
Learning** on famous datasets. Every notebook trains both a classical and a
quantum model, then compares **speed** (training and inference time) and
**accuracy** at the end.

All notebooks are self-contained and **runnable on Google Colab** - just open and
run all cells. The first cell installs every dependency.

## Notebooks

| # | Dataset | Classical model | Quantum model | Notebook |
|---|---------|-----------------|---------------|----------|
| 1 | Iris | RBF-kernel SVM | Quantum Kernel SVM | [`notebooks/01_iris_qml_vs_ml.ipynb`](notebooks/01_iris_qml_vs_ml.ipynb) |
| 2 | Breast Cancer (Wisconsin) | Logistic Regression | Variational Quantum Classifier | [`notebooks/02_breast_cancer_qml_vs_ml.ipynb`](notebooks/02_breast_cancer_qml_vs_ml.ipynb) |
| 3 | Digits (0 vs 1) | Random Forest | Quantum Kernel SVM | [`notebooks/03_digits_qml_vs_ml.ipynb`](notebooks/03_digits_qml_vs_ml.ipynb) |

## Stack

- [PennyLane](https://pennylane.ai/) for quantum circuits and the `default.qubit`
  state-vector simulator
- [scikit-learn](https://scikit-learn.org/) for the classical baselines, data
  loaders and metrics
- `matplotlib` and `pandas` for the comparison plots and tables

## Running on Google Colab

1. Open the notebook on GitHub.
2. Click **Open in Colab** (or replace `github.com` with `colab.research.google.com/github` in the URL).
3. `Runtime -> Run all`.

No GPU or paid runtime is required - the quantum circuits run on a CPU simulator.

## Running locally

```bash
pip install pennylane scikit-learn matplotlib pandas numpy jupyter
jupyter notebook notebooks/
```

## What you should expect

For these small, well-behaved datasets the classical baselines are extremely
strong and run in milliseconds. The quantum models can match the accuracy on
some tasks, but at substantially higher runtime cost on a simulator. The point
of these notebooks is to make the trade-off concrete and reproducible, not to
claim a quantum advantage.
