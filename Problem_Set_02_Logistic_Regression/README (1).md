# Bank Marketing Prediction Using Logistic Regression

## Approach
This project predicts whether a bank customer will subscribe to a term deposit using binary logistic regression. The target column `y` is encoded as 1 for yes and 0 for no.

## Dataset
The dataset contains 45,211 records and 17 columns, including the target. There are 39,922 non-subscribers and 5,289 subscribers, indicating substantial class imbalance.

## Methodology
- Loaded the semicolon-separated CSV using pandas and inspected its structure, missing values and duplicate records.
- Removed exact duplicate rows where present and excluded `duration` to avoid using call length that would not be known before a call.
- Used a stratified 80:20 train-test split with random state 42, resulting in 36,168 training and 9,043 testing samples.
- Applied median imputation and standard scaling to numeric features, and most-frequent imputation and one-hot encoding to categorical features.
- Combined preprocessing and logistic regression in a scikit-learn pipeline, fitted only on training data, with a maximum of 1,000 iterations.
- Evaluated predictions using accuracy, precision, recall, F1-score and a confusion matrix.

## Findings
Test accuracy: **89.33%**.

| Class | Precision | Recall | F1-score | Support |
| --- | ---: | ---: | ---: | ---: |
| No | 0.90 | 0.99 | 0.94 | 7,985 |
| Yes | 0.66 | 0.18 | 0.28 | 1,058 |

| Actual / Predicted | No | Yes |
| --- | ---: | ---: |
| No | 7,889 | 96 |
| Yes | 869 | 189 |

The model correctly identified most non-subscribers but missed 869 of 1,058 actual subscribers. A majority-class baseline on the test set would achieve approximately 88.30% accuracy, so the improvement in overall accuracy is modest. The low subscriber recall is an important limitation.

## Conclusion
Logistic regression provides a useful baseline, but accuracy alone is insufficient for this imbalanced dataset. Future work could evaluate class weighting and decision thresholds using validation data to improve subscriber recall while monitoring precision.

## How to run
Open `logistic_regression.ipynb` in Google Colab, download the instructor-provided dataset, update the CSV path if needed and run the cells in order.

[Dataset](https://drive.google.com/file/d/18KwSR9aVTZRNaOVF76VE9USSEkqnYzzQ/view?usp=sharing)
