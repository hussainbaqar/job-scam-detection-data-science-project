# Job Scam Detection — Data Science Final Project

A data science project focused on detecting fraudulent job postings using machine learning and text-based feature engineering. The project analyzes a dataset of **17,880 job postings** and builds classification pipelines to distinguish real postings from fake/scam listings.

## Overview

This repository contains the final project notebook for a machine learning workflow that combines:

- text preprocessing and TF-IDF feature extraction
- exploratory analysis and visualization
- sentiment-based and engineered numeric features
- imbalance handling with SMOTE
- baseline and advanced classification models
- ensemble modeling and threshold tuning
- evaluation with confusion matrices, ROC curves, and precision-recall analysis

## Project Highlights

- **Problem:** Identify fraudulent job ads from posting content and metadata
- **Dataset size:** 17,880 rows, 24 columns
- **Target variable:** `fraudulent`
- **Primary artifact:** Jupyter notebook with end-to-end modeling workflow
- **Additional deliverables:** Medium article and presentation link

## Repository Structure

```text
job-scam-detection-data-science-project/
├── Final Project ML Notebook.ipynb
├── Medium Article Link.txt
├── Presentation Link.txt
├── README.md
└── .gitignore
```

## Methods Used

The notebook includes or references the following techniques:

- **Data preprocessing**
  - text cleaning and preparation
  - handling structured and unstructured job-posting fields
- **Feature engineering**
  - TF-IDF vectorization for text
  - sentiment-derived features using NLTK VADER
  - numeric and metadata-based engineered features
- **Class imbalance handling**
  - SMOTE oversampling
- **Models explored**
  - Logistic Regression
  - Gradient Boosting Classifier
  - Voting / ensemble classifier
- **Evaluation**
  - classification report
  - confusion matrix
  - ROC-AUC
  - precision-recall analysis
  - threshold tuning for classification decisions

## Results

The notebook demonstrates an end-to-end fraud-detection pipeline and compares multiple modeling approaches. For exact metrics, visualizations, and threshold choices, open the notebook:

- [`Final Project ML Notebook.ipynb`](./Final%20Project%20ML%20Notebook.ipynb)

## How to Run

1. Clone the repository.
2. Open the notebook in Jupyter Notebook, JupyterLab, or VS Code.
3. Install the required Python packages if needed.
4. Run the notebook cells in order.

Suggested packages based on the notebook:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn nltk wordcloud jupyterlab
```

The notebook also contains an install cell for selected package versions.

## Related Resources

- **Medium article:** see [`Medium Article Link.txt`](./Medium%20Article%20Link.txt)
- **Presentation / demo:** see [`Presentation Link.txt`](./Presentation%20Link.txt)

## Resume-Friendly Summary

This project demonstrates practical experience in:

- machine learning for classification
- NLP / text feature engineering
- imbalanced-dataset handling
- model evaluation and decision-threshold optimization
- communicating results through notebooks, presentations, and written summaries

## Notes

- The original presentation video file was intentionally not included in this repository to keep the repo lightweight and portfolio-friendly.
- If you want, you can showcase the video or slides via the included external presentation link.

## License

This repository is shared for academic and portfolio purposes. If you plan to reuse the work, please credit the original authors appropriately.
