# GN2026CodeNumericalExperiments_public
This repository contains the Python implementation of the numerical experiments presented in the accompanying paper, "Mean-Field Incentive Mechanism Design under Adverse Selection and Bounded Rationality".

# **Installation**

Install the required dependencies:

pip install -r requirements.txt

# **Numerical experiments**

Open CodeNumericalExperiments_public.ipynb in Google Colab or Jupyter Notebook and execute all cells sequentially.

The notebook reproduces the numerical experiments presented in Section 4 of the paper:
- Section 4.1: Multiplicative case.
- Section 4.2: Non-multiplicative case.
- Section 4.3.1: Sensitivity to the rationality parameter.
- Section 4.3.2: Sensitivity to the budget constraint.

The numerical experiments are self-contained and require no external datasets.

# **Reproducibility**

We fix random seeds and enable deterministic PyTorch operations. Numerical results may vary across hardware and software environments.

# **Citation**

If you use this code, please cite the accompanying paper.

# **License**

This code is distributed under the MIT License.
