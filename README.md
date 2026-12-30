# Quantum Teleportation — Project Guide

This repository contains our implementation of the quantum teleportation project
assigned in the Quantum Programming course (QC803). We used Qiskit to implement the
protocol, run the simulations, and analyze the results.

The [`report/`](report/) folder contains the final written report. It explains each
completed task, the methods used, and the observed results. The
[`Project_notebook/project.ipynb`](Project_notebook/project.ipynb) contains the
corresponding implementation and figures.

## Where to start

For the clearest overview, read the files in this order:

1. [`description/quantum_teleportation_project.md`](description/quantum_teleportation_project.md) -
   the original assignment.
2. [`Project_notebook/project.ipynb`](Project_notebook/project.ipynb) - the implementation,
   simulations, tests, plots, and results.
3. [`report/`](report/) - the final report describing the theory, work completed,
   and conclusions.

## How to run the project

We recommend using Python 3.9 or newer with Jupyter Notebook or Jupyter support in
VS Code.

```bash
python -m venv .venv
```

Activate the environment on Windows:

```bash
.venv\Scripts\activate
```

Activate the environment on Linux or macOS:

```bash
source .venv/bin/activate
```

Install the required libraries and start Jupyter:

```bash
python -m pip install --upgrade pip
python -m pip install qiskit qiskit-aer qiskit-experiments jinja2 jupyter matplotlib numpy pandas
jupyter notebook
```

Open [`Project_notebook/project.ipynb`](Project_notebook/project.ipynb), select the
virtual environment as the kernel, and run the cells from top to bottom. Running the
notebook from the repository root allows relative paths to find the
[`figures/`](figures/) folder correctly.

In case of an issues, please email Adriana Jaworska - adjaw23@student.sdu.dk or Clara Marie Witte -clwit26@student.sdu.dk .

## Report

The [`report/`](report/) folder contains the final report for the project.
It describes each task, the implementation and theory behind it, the experimental
results, and the conclusions. It should be used as the detailed reference for the
work completed.

## Figures

The [`figures/`](figures/) directory contains the diagrams and plots used in the
analysis and report.

