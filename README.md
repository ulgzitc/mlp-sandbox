# MLP Sandbox

A collection of Jupyter notebooks for learning about perceptrons and
implementing multilayer perceptrons (MLPs) with NumPy. The notebooks progress
from simple classification examples to backpropagation, mini-batch training,
and an experiment with the Adam optimizer on a vehicle-auction dataset.

This is an educational, exploratory project: the models are implemented in
notebooks, and the repository does not currently expose a command-line
application or an installable Python package.

## Contents

| Notebook | What it explores |
| --- | --- |
| [`src/simple_perceptron.ipynb`](src/simple_perceptron.ipynb) | A step-by-step simple perceptron, including adding a bias term. |
| [`src/nn.ipynb`](src/nn.ipynb) | A small neural network tested on generated points and the XOR problem. |
| [`src/epochs_nn.ipynb`](src/epochs_nn.ipynb) | XOR classification with a NumPy neural network trained over epochs; prints periodic loss and predictions. |
| [`src/general_MLP.ipynb`](src/general_MLP.ipynb) | Data preparation and MLP experiments, including backpropagation and an Adam-optimized variant, on the vehicle-auction data. |
| [`src/nn_mini-batch-gd_bce_xavier_arctan.ipynb`](src/nn_mini-batch-gd_bce_xavier_arctan.ipynb) | An MLP example with mini-batch gradient descent, Xavier-style weight initialization, and sigmoid/arctan activations. The notebook defines the model but does not train or evaluate it. |

## Requirements

Python and Jupyter are required. The packages used across the notebooks are
listed in [`requirements.txt`](requirements.txt): NumPy, pandas, scikit-learn,
Matplotlib, Seaborn, category-encoders, and PyTorch, as well as Jupyter.

## Setup

From the repository root, create and activate a virtual environment, then
install the dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows PowerShell, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

## Open the notebooks

Start Jupyter from `src/` so that the relative dataset paths in
`general_MLP.ipynb` resolve correctly:

```bash
cd src
python -m jupyter lab
```

Open a notebook in the Jupyter interface and run its cells in order. You can
also start the classic Notebook interface with `python -m jupyter notebook`.

## Vehicle-auction data

The `general_MLP.ipynb` experiment reads two CSV files from
`src/data/dontgetkicked/`:

- `training.csv` includes the `IsBadBuy` target column.
- `test.csv` contains the corresponding vehicle features without that target.

The notebook splits the labeled data into chronological training, validation,
and test partitions using `PurchDate`, then preprocesses the features for its
MLP experiments. Keep the CSV files in their existing directory and run the
notebook with `src/` as the working directory.

## Notes on results

The notebooks are experiments, not a benchmark suite. Some initialize model
parameters randomly, so results can vary between runs. In particular, the
accuracy printed for the Adam example in `general_MLP.ipynb` is measured on
the training data; it should not be interpreted as held-out performance. The
notebook also discusses the effect of later, unseen categories on its
chronological validation/test results.

To reproduce a notebook's displayed outputs, run its cells from top to
bottom. Existing saved outputs may reflect a previous run or environment.
