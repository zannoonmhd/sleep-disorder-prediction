# Sleep Disorder Prediction Using Machine Learning

## Project Overview

This project predicts sleep disorders based on
health and lifestyle characteristics using
machine learning classification algorithms.

### Target Classes

- No Disorder
- Insomnia
- Sleep Apnea

## Dataset

- Dataset: Sleep Health and Lifestyle Dataset
- Total Records: 374
- Training Samples: 299
- Testing Samples: 75
- Input Features: 12

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Google Colab

## Project Workflow

1. Exploratory Data Analysis
2. Data Cleaning
3. Feature Selection
4. Feature Engineering
5. Categorical Encoding
6. Train-Test Split
7. Model Training
8. Hyperparameter Tuning
9. Model Evaluation

## Model Performance

| Model | Test Accuracy |
|---|---:|
| Decision Tree | 93.33% |
| K-Nearest Neighbors | 93.33% |
| Gaussian Naive Bayes | 93.33% |
| Tuned KNN | 93.33% |

## Hyperparameter Tuning

GridSearchCV with 5-fold cross-validation
was used to tune the KNN model.

Best Parameters:

- n_neighbors: 7
- weights: distance

## Evaluation Metrics

Gaussian Naive Bayes:

| Metric | Score |
|---|---:|
| Accuracy | 93.33% |
| Weighted Precision | 0.93 |
| Weighted Recall | 0.93 |
| Weighted F1-Score | 0.93 |

## Key Learnings

- Data preprocessing
- Feature engineering
- Classification algorithms
- Hyperparameter tuning
- Model evaluation

## Future Improvements

- Feature scaling
- Improved categorical encoding
- Prevention of potential data leakage
- Evaluation on independent datasets

## Project Notebook

[View Notebook](sleep_disorderTHU.ipynb)

## Disclaimer

This project is for educational purposes
and is not intended for clinical diagnosis.
