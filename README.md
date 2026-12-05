# Fractional Smoking Model: Numerical Reproducibility

Notebook and saved outputs accompanying **“Backward Bifurcation and Persistence in a Fractional Smoking Model.”** The notebook implements the paper’s four-compartment Caputo model and reproduces its equilibrium, stability, and trajectory figures.

## Repository contents

- `smoking_model.ipynb` — Jupytext-generated Jupyter notebook containing the numerical implementation.
- `smoking_model_results/` — saved numerical arrays, parameter tables, and generated figures (PDF, PNG, and interactive HTML).

The results directory is uploaded directly; no ZIP archive or `.py` source file is required.

## Run

Install `numpy`, `scipy`, `pandas`, `matplotlib`, and `plotly` in the notebook’s Python environment. Open `smoking_model.ipynb` and run the cells from top to bottom, with the repository root as the working directory so the notebook can find `smoking_model_results/`.

By default, `RUN_EXPERIMENTS = False` loads the saved arrays and regenerates the figures in `smoking_model_results/`. Set it to `True` to recompute the trajectories as well. Fractional-order trajectories use the uniform-grid Adams–Bashforth–Moulton PECE method; the classical case (`alpha = 1`) uses SciPy’s DOP853 solver.