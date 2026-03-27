# MLP Architecture Study: How Depth and Width Shape Neural Network Performance



## Overview

This tutorial investigates how the **depth** (number of hidden layers) and **width** (neurons per layer) of a Multilayer Perceptron (MLP) affect classification accuracy on the MNIST handwritten-digit dataset. Through a systematic ablation study, we visualise a depth×width performance heatmap and examine training dynamics for different architectural configurations.

## Learning Objectives

After completing this tutorial, you will be able to:

1. Explain the universal approximation theorem and its practical implications
2. Distinguish between the effects of depth and width on MLP capacity
3. Conduct a controlled ablation study to select an appropriate architecture
4. Interpret learning curves and detect overfitting in neural networks
5. Make informed architecture choices for classification tasks

## Repository Structure

```
assingment1/
├── figures/                  # Generated plots used in the report
│   ├── mnist_samples.png
│   ├── depth_accuracy.png
│   ├── depth_learning_curves.png
│   ├── width_accuracy.png
│   ├── width_params.png
│   ├── depth_width_heatmap.png
│   ├── loss_curves.png
│   └── confusion_matrix.png
├── tutorial.ipynb            # Fully executable Jupyter notebook
├── report.tex                # LaTeX source for the tutorial report
├── report.pdf                # Compiled PDF report
├── requirements.txt          # Python dependencies
├── LICENSE                   # MIT licence
└── README.md                 # This file
```

## Quick Start

### Option 1 — Using the `course` conda environment

```bash
conda activate course
jupyter notebook tutorial.ipynb
```

### Option 2 — Fresh virtual environment

```bash
pip install -r requirements.txt
jupyter notebook tutorial.ipynb
```

The notebook downloads MNIST automatically via `sklearn.datasets.fetch_openml` on first run. All figures are saved to the `figures/` folder and are referenced by `report.tex`.

## References

See the references section inside `tutorial.ipynb` and `report.pdf` for the full list of cited works (LeCun et al. 1998, Cybenko 1989, Goodfellow et al. 2016, etc.).

## Licence

This project is licensed under the MIT Licence — see [LICENSE](LICENSE) for details.
