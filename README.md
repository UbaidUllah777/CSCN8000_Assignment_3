# CSCN8000 Assignment 3

CSCN8000 Artificial Intelligence Algorithms and Mathematics · Ubaid Ullah

Part A covers heart disease data preprocessing, logistic regression and random forest classification with bagging, and Apriori market basket analysis. Part B uses Iris petal length and width for K-means and hierarchical clustering.

## Data sources

- `heart.csv` is the copy supplied in the course Resources folder. The assignment credits [Fedesoriano’s Heart Failure Prediction Dataset on Kaggle](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction).
- `apriori_dataset.csv` is the market basket dataset supplied for Assignment 3 on eConestoga.
- Iris is bundled with scikit-learn and available through [`sklearn.datasets.load_iris`](https://scikit-learn.org/1.7/modules/generated/sklearn.datasets.load_iris.html).

Place the two CSVs in the repository root. If you extract the lecture ZIPs, use the local `lecture_materials/` directory.

## Environment setup

Run these commands from the repository root in PowerShell using Python 3.13.7.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
```

## Run and export

Open `Ubaid_Ullah_Assignment_3.ipynb` from the repository root and select `.venv\Scripts\python.exe` as the kernel. Restart the kernel, run all cells, and save the notebook with its outputs. From PowerShell, run the export command in the project environment to produce `Ubaid_Ullah_Assignment_3.html`.

```powershell
cmd.exe /d /c ".venv\Scripts\activate.bat && python -m jupyter nbconvert --to html Ubaid_Ullah_Assignment_3.ipynb"
```
