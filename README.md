# Hotel Booking Cancellation Prediction

## Project Overview

This collaborative machine learning project investigates hotel booking cancellations using historical reservation data. The objective was to develop and evaluate classification models that predict cancellation probabilities while maximizing ROC-AUC performance in a Kaggle-style prediction challenge.

The project explores how predictive analytics can support informed decision-making within the hospitality industry.

## Project Motivation

The hotel booking dataset was assigned to all groups in our Statistical Machine Learning course as part of a class-wide Kaggle competition. Our goal was to develop a classification model that achieved the highest possible ROC-AUC score.

The competition gave us an opportunity to apply what we learned throughout the course, experiment with different modeling techniques, and see how our decisions affected predictive performance.

## Dataset

- Total observations: 3,544
- Training observations: 2,835
- Testing observations: 709
- Target variable: Booking cancellation (is_canceled)
- Problem type: Binary classification

## Tools & Technical Skills

| Area | Tools and Techniques |
|---|---|
| Programming | R |
| Data Manipulation | tidyverse |
| Preprocessing | recipes |
| Machine Learning | caret, rpart, ranger, gbm, glmnet, kknn |
| Model Evaluation | pROC, ROC-AUC |
| Validation | Five-fold cross-validation |
| Optimization | Hyperparameter grid search |
| Documentation | Quarto |

## Methodology

1. Exploratory data analysis
2. Data cleaning and preprocessing
3. Feature engineering
4. Model development and comparison
5. Hyperparameter tuning
6. Cross-validated model evaluation
7. Ensemble learning exploration
8. Interpretation and communication of findings

## Feature Engineering

Developed 10 engineered features to capture additional information about booking behavior, customer history, and cancellation risk.

| Feature | Purpose |
|---|---|
| Total nights | Overall duration of stay |
| Total guests | Total party size |
| Has children | Family booking indicator |
| Room type changed | Reserved and assigned room differences |
| Prior cancellation rate | Historical cancellation behavior |
| No deposit | Deposit commitment indicator |
| Change rate | Booking changes relative to lead time |
| No deposit × lead time | Interaction between deposit status and lead time |
| Risky booking | Interaction between deposit status and cancellation history |
| No deposit and no requests | Indicator of potentially low booking commitment |

Model-specific preprocessing included median and mode imputation, categorical encoding, normalization, and handling of uncommon or unseen factor levels where appropriate.

## Models Evaluated

- Regularized Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosted Trees
- K-Nearest Neighbors (KNN)

## Model Performance

The following results represent reported five-fold cross-validation ROC-AUC scores.

| Model | Minimal Preprocessing | Feature Engineering |
|---|---:|---:|
| Decision Tree | 0.8313 | 0.8465 |
| Logistic Regression | 0.8533 | 0.8655 |
| Random Forest | 0.8647 | 0.8758 |
| Gradient Boosted Trees | 0.8671 | 0.8765 |

KNN was also explored, but its performance was not included in the final comparison table of the technical report.

### Best Individual Model

**Gradient Boosted Trees — ROC-AUC: 0.8765**

Optimal hyperparameters reported:

- Number of trees: 400
- Interaction depth: 15
- Learning rate: 0.01
- Minimum observations per node: 1

Feature engineering improved reported cross-validation performance across all four models included in the comparison table.

## Ensemble Learning

Additional modeling strategies were explored, including:

- Gradient boosting and random forest probability blending
- Logistic regression-based stacking
- Seed-averaged model predictions

These approaches were investigated as potential methods for improving predictive performance and reducing sensitivity to random initialization and resampling.

## Business Applications

Cancellation risk predictions could potentially support:

- Reservation and occupancy planning
- Identification of higher-risk bookings
- Inventory and room availability management
- Revenue management decisions
- Development of targeted booking policies

## Repository Structure

    Hotel-Booking-Cancellation-Prediction/
    ├── README.md
    ├── Technical_Report.qmd
    ├── Non_Technical_Report.qmd
    ├── hotel_bookings_train.csv
    ├── hotel_bookings_test.csv
    ├── project.Rproj
    └── .gitignore

## Reports

- [Technical Report](Technical_Report.qmd): Documents preprocessing, feature engineering, model development, hyperparameter tuning, evaluation, and ensemble experiments.
- [Non-Technical Report](Non_Technical_Report.qmd): Communicates findings and potential hospitality industry applications to a non-technical audience.

## Getting Started

1. Clone or download this repository.
2. Open `project.Rproj` in RStudio.
3. Install the required R packages.
4. Open `Technical_Report.qmd`.
5. Execute the code chunks or render the report using Quarto.

The technical report contains computationally intensive model tuning and ensemble experiments, which may require substantial execution time.

## Limitations

- Cross-validation performance does not guarantee equivalent performance on unseen real-world booking data.
- Hyperparameter selection and evaluation using the same cross-validation process may produce optimistic performance estimates.
- Ensemble experiments require additional independent validation.
- Relationships between booking characteristics and cancellations do not establish causation.
- The project was developed for academic purposes and has not been deployed in a production environment.

## Challenges and Lessons Learned

One of the biggest challenges was figuring out which combination of feature engineering, cross-validation, and model tuning would improve our ROC-AUC score. Once we achieved a relatively good score, it became increasingly difficult to make changes that resulted in meaningful improvements.

Something our professor taught us was that sometimes it is okay to stop optimizing a model when repeated attempts produce little improvement. A higher score is not always worth the additional time and effort.

Going into the project, I expected gradient boosted trees and random forests to perform better than KNN and logistic regression. What surprised me was the potential of combining predictions from gradient boosting and random forests rather than relying on a single model.

Overall, this project helped me better understand how machine learning models are trained and optimized. I learned how interconnected feature engineering, cross-validation, hyperparameter tuning, and ensemble methods are, and how decisions in one area can influence overall model performance.

## Contributors

**Acree Tejada & Anwar Gafar**

Collaboratively contributed throughout the project, including data preprocessing, feature engineering, model development, evaluation, experimentation, and technical and non-technical reporting.

## Academic Context

Lawrence University

Statistical Machine Learning

Spring 2026
