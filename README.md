# 🏀 NBA Player Career Length Prediction

## Project Overview

This project aims to predict whether an NBA player will have a **long professional career** or a **short career** based on early performance statistics.
The objective is to explore how machine learning models can support decision-making in talent evaluation and long-term player investment strategies.

Two classification models were developed and compared:
    -   **Logistic Regression**
    -   **Decision Tree Classifier**

The study evaluates their predictive performance and analyzes which model is more appropriate depending on the strategic objective.

## Purpose of the Study

In professional sports analytics, predicting career longevity can provide valuable insights for:

    -   Talent scouting.
    -   Contract negotiation.
    -   Resource allocation.
    -   Long-term investment decisions.

However, prediction errors have different consequences:

    -   Missing a potentially long-career player may result in lost opportunity.
    -   Overestimating a short-career player may lead to inefficient resource allocation.

This project investigates how different machine learning models handle this trade-off.

## Methodology

The dataset contains player performance metrics such as shooting efficiency, rebounds, steals, and games played.

The workflow included:

    -   Data cleaning and validation.
    -   Removal of highly correlated variables to reduce multicollinearity.
    -   Outlier detection using statistical methods.
    -   Train-test splitting.
    -   Hyperparameter tuning using cross-validation.
    -   Model evaluation using ROC-AUC, precision, recall, F1-score, sensitivity, and specificity.

## Models Developed

### 1️⃣ Decision Tree Classifier

The Decision Tree model captures **non-linear relationships** and interactions between features.

It demonstrated:

    -   Higher sensitivity (stronger at detecting long-career players).
    -   Clear interpretability through rule-based decision paths.

This makes it more suitable when **missing high-potential players is costly**, such as in talent scouting scenarios.

### 2️⃣ Logistic Regression

Logistic Regression provides a **linear and interpretable model** for classification. It is particularly useful when:

    -   Feature relationships are approximately linear.
    -   Interpretability is important.
    -   Stability and generalization are priorities.

In this study, Logistic Regression achieved:

    -   Slightly higher overall accuracy.
    -   Better specificity (stronger at correctly identifying short-career players).

This makes it more suitable when **false positives are costly**, such as when financial or contractual investments are involved.


## Model Comparison & Insights

While both models performed similarly in overall accuracy, their strengths differ:

    -   **Decision Tree → Higher sensitivity**
    -   **Logistic Regression → Higher specificity**

The choice of model depends on the organization's strategic objective:

    -   If the goal is to **identify as many promising players as possible**, the Decision Tree is preferable.
    -   If the goal is to **minimize risky investments**, Logistic Regression is preferable.

There is no universally "best" model, the optimal choice depends on the cost of prediction errors.

## Key Takeaways

    -   Model selection should align with business objectives.
    -   Sensitivity and specificity are often more informative than accuracy alone.
    -   Removing multicollinearity improves model stability.
    -   Interpretable models are valuable in high-stakes decision environments like sports analytics.

## Conclusion

This study demonstrates how machine learning can support data-driven decisions in sports analytics. By comparing linear and non-linear classifiers, it highlights the importance of aligning predictive modeling with strategic priorities.

The final recommendation depends on whether the priority is **maximizing talent detection** or **minimizing investment risk**.