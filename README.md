# Screen-Time Project Resources

## Contents

- `presentation/` — the editable 23-slide PowerPoint. Upload the PPTX to Canva to edit it there.
- `public_dataset/` — the cleaned public CSV and its Kaggle source note.
- `private_dataset/` — the supplied private app-use and daily-metrics CSV files.
- `kaggle_ml_dl_models/` — a self-contained copy of the supplied model code and private dataset.
- `github_ml_dl_models/` — a self-contained copy of the supplied model code and private dataset.
- `model_graphs/` — the exploratory graphs and the model-comparison graph.

Each Kaggle and GitHub folder includes all 11 numbered analysis scripts, the Fernet encryption/decryption code, requirements, the private CSVs, and result graphs. The same three regressors from the provided code are kept: Linear Regression, Random Forest, and Gradient Boosting. The supplied source does not include a deep-learning model.

## Run the model code

From inside either `kaggle_ml_dl_models/` or `github_ml_dl_models/`:

```powershell
python -m pip install -r requirements.txt
python security/encryption.py
python analysis/07_prepare_ml_data.py
python analysis/08_train_linear_regression.py
python analysis/09_train_random_forest.py
python analysis/10_train_gradient_boosting.py
python analysis/11_compare_models.py
```

Scripts 01–06 run the dataset inspection and graph steps. The private dataset folders contain plaintext source CSVs, as requested. Keep this resource pack within the project group; do not post the private CSVs publicly. The Fernet key is not included in the pack. Running `security/encryption.py` creates a local key and encrypted copies for analysis.

## Current model results

The current 80/20 split used 15 training rows and 4 test rows. The model predicts productivity from phone hours, social-media hours, sleep, and stress.

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 0.5866 | 0.6810 | -0.8550 |
| Random Forest | 0.5650 | 0.6244 | -0.5594 |
| Gradient Boosting | 0.8205 | 0.8724 | -2.0447 |

The small test split makes these exploratory results only. No model is validated for broader use.
