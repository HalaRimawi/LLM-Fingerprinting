# LLM Fingerprinting — ML Course Project

Compare One-vs-All Logistic Regression and Random Forest on a balanced, matched-prompt subset of four language models.

## Notebooks

- **01_LLM_Fingerprinting_Main.ipynb** — main submission: brief dataset and feature summary, model implementations, hyperparameter experiments, final test accuracy and confusion matrices.
- **02_LLM_Fingerprinting_Data_Preparation.ipynb** — supporting notebook: matching, balancing, grouped 80/20 split, text features, Information Gain, redundancy removal, feature-count selection and CSV export.

## How to Run

Both notebooks can be executed independently in Google Colab.

### 1. Main Notebook

- Open `01_LLM_Fingerprinting_Main.ipynb` in Google Colab.
- Select **Runtime → Run all**.
- The prepared datasets are automatically loaded from GitHub.

### 2. Data Preparation Notebook

- Open `02_LLM_Fingerprinting_Data_Preparation.ipynb` in Google Colab.
- Select **Runtime → Run all**.
- The original dataset is automatically loaded from GitHub.

No manual dataset download or upload is required. Running the data preparation notebook is optional, as the prepared datasets are already included in the repository.
## Prepared data

- `prepared_development.csv`: 1,604 development rows, 73 original numerical features, model labels and one validation-fold number per row.
- `prepared_holdout.csv`: 404 reserved test rows, the 30 final features and model labels.
- `feature_sets.csv`: 30 training-selected feature names for each of the five folds and 30 final development-selected features. The folds retain their individual feature lists to prevent selection leakage.

The main notebook uses the fold labels to create training/validation matrices and standardizes LR from training statistics only. The hold-out is loaded for final evaluation. Results are internal hold-out estimates, not an external benchmark.

## Dataset and attribution

[Name That LLM – 13k API Responses with Provenance](https://www.kaggle.com/datasets/alisheryusufov/name-that-llm-13k-api-responses-with-provenance), published by **alisheryusufov**, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The included `train.csv` is unchanged; the prepared numerical files are derived by matching, sampling, splitting and feature extraction. Original license and WordNet attribution are included.

Course references and practical adaptations are listed in the notebooks.
