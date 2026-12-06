# ml-practice-notebooks

Machine learning practice notebooks from 2022, written while learning scikit-learn: linear regression exercises and a diabetes classifier with a small Flask front end.

## Contents

| Folder | What it is |
| --- | --- |
| `Linear Regression/Home Price Prediction` | Single-variable linear regression: home price from area |
| `Linear Regression/Per capita income prediction` | Single-variable linear regression: Canada per-capita income by year |
| `Linear Regression With Multivariate/Home Price Prediction` | Multiple linear regression: price from area, bedrooms and age, with median imputation |
| `Linear Regression With Multivariate/Job` | Multiple linear regression: salary from experience (words converted with `word2number`) and test scores |
| `Diabetes Prediction/Diabetes Classification.ipynb` | Exploration and model comparison on the Kaggle Pima diabetes dataset |
| `Diabetes Prediction/Diabetes prediction/` | Flask app that serves the trained random forest through a form |

## Tech stack

Python, Jupyter, pandas, NumPy, scikit-learn, Matplotlib, Flask.

## How to run

Notebooks: open them in Jupyter with pandas, scikit-learn and Matplotlib installed (and `word2number` for the Job notebook). Each notebook reads the CSV files in its own folder.

Diabetes Flask app:

```bash
cd "Diabetes Prediction/Diabetes prediction"
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install flask numpy scikit-learn
python app.py                    # http://127.0.0.1:5000
```

`Diabetes Predictor - Deployment.py` retrains the model and rewrites `diabetes-prediction-rfc-model.pkl`. It expects `kaggle_diabetes.csv` in the working directory (the file is in `Diabetes Prediction/dataset/`). The pinned versions in `requirements.txt` (Flask 1.1, Werkzeug 0.15) are from 2019 and may not install on current Python.

## Notes and limitations

- These are learning exercises, not production models.
- The diabetes dataset has 2,000 rows but only 744 unique ones, and duplicates are not removed before the train/test split. The same rows end up in both sets, so the notebook's 98.75% test accuracy overstates real performance.
- The deployment script computes an imputed copy of the data but trains on the original, un-imputed frame.
- The Flask app folder carries its own GPL-3.0 `LICENSE` file. There is no license for the rest of the repository.
