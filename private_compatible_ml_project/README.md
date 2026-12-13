# Screen-time ML project

## Resource folders

- `resources/public_dataset/` contains the public Kaggle dataset and its source note.
- `resources/private_dataset/` contains the app-use log and daily metrics used by the models.
- `resources/kaggle_ml_dl_models/` is for any separately sourced Kaggle notebook/model and its source details.
- `resources/github_ml_dl_models/` contains the three supplied model scripts: Linear Regression, Random Forest, and Gradient Boosting.

The supplied scripts train only the three machine-learning models listed above. They predict the private daily productivity score from phone hours, social-media hours, sleep hours, and stress score. No deep-learning model is present in the supplied code.

## Run

Install the listed packages:

```powershell
python -m pip install -r requirements.txt
```

Create a local Fernet key and encrypt both private input files:

```powershell
python security/encryption.py
```

Keep `security/encryption.key` private. It is excluded from the project archive. The original CSV files remain in `resources/private_dataset/`; their values and source labels are not edited.

Run the numbered scripts from the project folder:

```powershell
python analysis/01_inspect_dataset.py
python analysis/02_clean_dataset.py
python analysis/03_explore_dataset.py
python analysis/04_visualise_dataset.py
python analysis/05_correlation_analysis.py
python analysis/06_investigate_relationships.py
python analysis/07_prepare_ml_data.py
python analysis/08_train_linear_regression.py
python analysis/09_train_random_forest.py
python analysis/10_train_gradient_boosting.py
python analysis/11_compare_models.py
```

Scripts 01–07 decrypt data in memory for analysis and keep cleaned/intermediate ML data encrypted. Scripts 08–10 save encrypted model files and encrypted predictions. Script 11 decrypts predictions in memory, writes encrypted comparison metrics, and saves `results/model_comparison.png` with aggregate scores. The other graphs are saved in `results/` as PNG files.

The private dataset contains 19 daily rows. An 80/20 random split leaves only a few testing rows, so all scores are exploratory and should not be presented as validated performance for a wider population.

The project archive includes the private source CSVs for the group workflow. Keep the archive within the project group and do not upload it publicly. The Fernet key is not included; generate a local key with the setup command after extracting the archive.

## Results from the included private records

The current seeded split used 15 training rows and 4 test rows. The model target is `Work_Productivity_Score`.

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 0.5866 | 0.6810 | -0.8550 |
| Random Forest | 0.5650 | 0.6244 | -0.5594 |
| Gradient Boosting | 0.8205 | 0.8724 | -2.0447 |

Random Forest had the lowest errors on this split. All three R² values were negative, and the four-row test set is too small to establish reliable performance.
