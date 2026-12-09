# Python & Data Analytics Workshop

Hands-on Jupyter notebooks from a 90-hour foundation workshop for engineering students. The sessions cover Python basics, pandas, matplotlib, seaborn, simple linear regression, logistic regression, and a brief introduction to basic electronics for EV systems.

## Contents

| # | Notebook | Topics | Dataset |
|---|----------|--------|---------|
| 1 | [Python Basics](notebooks/Python_Exe.ipynb) | Data types, user input, f-strings, lists, dictionaries, loops | None |
| 2 | [Pandas](notebooks/Pandas.ipynb) | DataFrames, loading and cleaning data, filtering and grouping | `airlines.csv`, `nba.csv`, `music.csv` |
| 3 | [Matplotlib](notebooks/matplotlib.ipynb) | Line, bar, and scatter plots, customizing charts | `Automobile_data.csv` |
| 4 | [Seaborn](notebooks/seaborn.ipynb) | Statistical plots, heatmaps, distribution visualizations | `tips` (built into seaborn) |
| 5 | [Simple Linear Regression](notebooks/SLR.ipynb) | Fitting and interpreting a basic regression model | `appliance_energy.csv` |
| 6 | [Logistic Regression](notebooks/DLR.ipynb) | Binary classification, sigmoid function, predicting categories | `green_tech_data.csv` |

## How to Run

Open any notebook on GitHub to view it, or run it in [Google Colab](https://colab.research.google.com/) by uploading the notebook.

To run locally:

```bash
pip install jupyter pandas matplotlib seaborn numpy scikit-learn
jupyter notebook
```

## Datasets

Each notebook's CSV files are in a matching subfolder of [`data/`](data/):

- `data/Pandas/`: `airlines.csv`, `nba.csv`, `music.csv`
- `data/matplotlib/`: `Automobile_data.csv`
- `data/SLR/`: `appliance_energy.csv`
- `data/DLR/`: `green_tech_data.csv`

The notebooks load them directly from GitHub, so no manual download is needed.

