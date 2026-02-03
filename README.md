# Objective
The objective of this task is to build and evaluate a Support Vector Machine (SVM) model to classify breast cancer tumors as malignant or benign. This task demonstrates kernel-based classification, hyperparameter tuning, and performance evaluation.

# Dataset Used
- Scikit-learn Breast Cancer Dataset
Contains features computed from breast mass images.

# Target Variable:
0 → Malignant
1 → Benign

# Tools & Libraries
- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- VS Code (Jupyter Notebook)

# Steps Performed
- Dataset Loading & Inspection
- Loaded the dataset using load_breast_cancer().
- Train–Test Split
- Split data into 80% training and 20% testing sets.
- Feature Scaling
- Applied StandardScaler to normalize features.
- Baseline Model (Linear Kernel)
- Trained an SVM with linear kernel and evaluated accuracy.
- RBF Kernel Model
- Trained an SVM with RBF kernel for non-linear classification.
- Hyperparameter Tuning
- Used GridSearchCV to find optimal values of C and gamma.

Model Evaluation
Evaluated using:
- Accuracy
- Confusion Matrix
- Classification Report
- ROC Curve & AUC
-Plotted ROC curve and calculated AUC score.

# Key Insights
- Feature scaling is essential for SVM performance.
- RBF kernel generally performs better than linear kernel.
- Hyperparameter tuning significantly improves accuracy.
- ROC and AUC provide strong evaluation beyond accuracy.

# Final Outcome
A robust SVM classification model was built and evaluated for breast cancer prediction. This task provided hands-on understanding of kernel methods, model tuning, and advanced evaluation techniques.

# Repository Contents
- Task11_SVM_BreastCancer.ipynb – Full notebook
- ROC curve plot
- Confusion matrix