# PCA Classification Analysis

Applied Principal Component Analysis (PCA) on the Breast Cancer Wisconsin dataset to study the effect of dimensionality reduction on classification performance.

- Reduced the original 30 features to multiple lower-dimensional representations using PCA.
- Trained Logistic Regression models on both original and PCA-transformed datasets.
- Compared classification accuracy across different numbers of principal components.
- Visualized the relationship between dimensionality reduction and model performance.

## Results

| Dataset           | Features | Accuracy |
|-------------------|----------|----------|
| Original          |    30    |  97.37%  |
| PCA (5 Components)|     5    |  98.25%  |



This experiment demonstrates how PCA can significantly reduce feature dimensions while retaining most of the predictive performance.
