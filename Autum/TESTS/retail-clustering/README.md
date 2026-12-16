
# Retail Customer Clustering

## Python version
3.13.3

## Installation

Create a virtual environment and install dependencies:

python -m venv .venv

Activate the environment and run:

pip install -r requirements.txt

## Execution

Place the original dataset in data/raw/.

Launch Jupyter from the project root:

jupyter notebook

Open the notebook in notebooks/ and run all cells.

## Methodology

- Data cleaning and validation
- Median imputation
- StandardScaler
- PCA with 85% explained variance
- K-Means clustering
- Silhouette, CH and DB evaluation

Random seed: 42
Selected clusters: 2

## Outputs

- data/interim/: Intermediate dataset
- data/processed/: Cleaned and clustered datasets
- reports/figures/: Visualizations
- reports/tables/: Evaluation results
- configs/config.json: Model configuration
