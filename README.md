The system incorporates three supervised machine learning classifiers evaluated with strict separation between training and test sets, audited by evaluate_models.py:

Classification Performance (Dataset A — 2,500 Samples, 25 Crops)
Random Forest Classifier (100 Trees, Depth 15):
Stratified 5-Fold Cross-Validation: 99.16% Mean Accuracy (Folds: 99.2%, 99.2%, 99.4%, 99.2%, 98.8%)
Holdout Test Set (80/20 Stratified Split, 500 Test Samples): 98.80% Accuracy
Weighted Precision: 98.80% | Weighted Recall: 98.80% | Weighted F1-Score: 0.9878
Test Misclassifications: Only 6 out of 500 samples (1.20%), occurring at borderline agro-climatic thresholds (e.g., Ragi vs. Coffee under borderline elevation/rainfall).
Support Vector Machine (RBF Kernel, C=10.0):
Stratified 5-Fold Cross-Validation: 98.40% Mean Accuracy
Weighted F1-Score: 0.9839
Deep Neural Network (MLP: 128 -> 64 Hidden Units, Early Stopping):
Stratified 5-Fold Cross-Validation: 98.32% Mean Accuracy
Weighted F1-Score: 0.9838
Data Leakage & Feature Importance Audit
Duplicate Rows: 0 (Zero duplicate leakage across feature vectors).
Data Scaling: Scaler is fitted strictly on training folds and applied to test folds.
Top Predictive Features (Random Forest Gini Importance):
Rainfall: 22.13%
Relative Humidity: 21.15%
Potassium (K): 17.57%
Phosphorus (P): 14.68%
Nitrogen (N): 11.50%
Temperature: 7.52%
Soil pH: 5.45%







