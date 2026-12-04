# Can a Machine Learning Model Classify the credibility of a News Article?

The purpose of this project is to develop multi-classification models trained on data from the [Fake News Corpus](https://github.com/several27/FakeNewsCorpus) to determine whether multiclassification models can distinguish article types based on their content (e.g. fake, satire, bias, conspiracy).

**Do note that this is an ongoing project, and the work you see here is still in progress.**

**Target Variable:** `type` (multi-class classification with 12 classes)
**Input Features:** `title` and `content`

## Dataset
- **Name:** FakeNewsCorpus
- **Source:** GitHub
- **Licence:** Apache 2.0

The original dataset is approximately 27GB in size and contains over 9 million records with a serious class imbalance. To make the dataset more manageable, I have taken a balanced sample of 2500 records per class (totalling 30,000 altogether in my sample dataset).

*Note: The full raw dataset and the generated sample CSV are not committed to this repository due to GitHub file size limits. However, the notebook `balanced-sampler.ipynb` contains the code used to generate the sample.*

## Project Structure
- `notebooks/01_balanced_sampler.ipynb` contains the script used to draw a balanced sample from the original dataset.
- `notebooks/02_data_audit.ipynb` contains the data audit.
- `notebooks/03_preprocessing.ipynb` contains the baseline model setup, cross-validation and initial evaluation results.
- `notebooks/04_model_comparison.ipynb` contains the Logistic Regression setup, Decision Tree setup, cross-validation and hypertuning results. Note that not all configurations are included here.
- `requirements.txt` the Python dependencies required to run the project.

## Setup Instructions
1. Clone the repository and navigate into the folder:
```bash
git clone https://github.com/hestiiia/NewsLens
```
2. [Download](https://github.com/several27/FakeNewsCorpus/releases/tag/v1.0) the full FakeNewsCorpus dataset from here.

3. Use an extraction tool such as 7-Zip, WinRAR, or Unarchiver to extract the full multi-part archive.

4. Once extracted, move `news_cleaned_2018_02_13.csv` into the `datasets/` sub-directory of the project.
5. Create and activate a virtual environment:
```bash
python -m venv .venv
source .venv/bin/activate
```

6. Install the required dependencies:
```bash
pip install -r requirements.txt
```

## How to Run:
To reproduce the results, run the notebooks in the following order: 

1. `01_balanced_sampler.ipynb`: Requires the raw `datasets/news_cleaned_2018_02_13.csv` file to be placed in the directory. This will output `news_sample_balanced.csv` in the `datasets/` directory.

2. `02_data-audit.ipynb` is the data audit carried out on `news_sample_balanced.csv`. This is a read-only notebook.

3. `03_preprocessing.ipynb` carries out data cleaning and preprocessing steps listed in the data audit It outputs 4 CSVs after splitting the dataset: `X_train.csv`, `X_test.csv`, `y_train.csv`, `y_test.csv`.

4. `04_model_comparison.ipynb` reads `X_train.csv`, `X_test.csv`, `y_train.csv`, `y_test.csv` and encodes the data for training with Logistic Regression, Decision Tree and Random Forest models. The models are trained, and their performances are compared using accuracy, precision, recall and macro-F1 scores as the evaluation metrics. 

5. `05_type_classification_wordclouds.ipynb` was used for error analysis across the class labels based on the confusion matrix results, and outputs word clouds for all 12 classes which is saved in `visuals/multiclass-wordclouds.png`. 

**Note:** I've included the notebook I used for hyperparameter tuning in the submission but I haven't pre-loaded it prior to submission due to the long loading time (>3 hours). Running this notebook isn't necessary as I've included the best results I found in `04_model_comparison.ipynb`.
