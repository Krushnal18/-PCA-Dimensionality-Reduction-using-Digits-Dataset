# PCA – Dimensionality Reduction 


This repository contains the implementation of **Principal Component Analysis (PCA)** for dimensionality reduction using the **Sklearn Digits dataset**.  
The task demonstrates how PCA reduces features while retaining maximum variance and compares model performance before and after dimensionality reduction.


##  Objective
- Understand dimensionality reduction using PCA
- Reduce high-dimensional image data
- Compare model accuracy before and after PCA
- Visualize data in 2D using PCA


## Tools & Technologies Used
- Python
- Scikit-learn
- NumPy
- Matplotlib
- Jupyter Notebook


## Dataset
- **Sklearn Digits Dataset**
- 1797 samples of handwritten digits
- Each image size: 8×8 pixels (64 features)


## Steps Performed

1. Loaded digits dataset and flattened images
2. Applied feature scaling using StandardScaler
3. Applied PCA with components: 2, 10, 30, 50
4. Plotted cumulative explained variance
5. Selected optimal number of components
6. Reduced dataset dimensionality
7. Trained Logistic Regression model
8. Compared accuracy (original vs PCA)
9. Visualized PCA 2D scatter plot


## Results

| Model Type | Accuracy |
|-----------|----------|
| Without PCA | ~97% |
| With PCA (30 components) | ~95–96% |

✔ PCA significantly reduced features with minimal accuracy loss.


## Visualizations
- Explained Variance vs Components plot
- PCA 2D Scatter Plot for digit separation