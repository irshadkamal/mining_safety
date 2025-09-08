# Supplementary Materials: Mining Safety ML Framework

## Repository Structure

```
mining-safety-ml/
├── README.md
├── requirements.txt
├── environment.yml
├── setup.py
├── LICENSE
├── .gitignore
├── data/
│   ├── raw/
│   │   └── mining_accidents_raw.csv
│   ├── processed/
│   │   └── mining_accidents_processed.csv
│   └── README_data.md
├── src/
│   ├── __init__.py
│   ├── data_preprocessing/
│   │   ├── __init__.py
│   │   ├── data_loader.py
│   │   ├── data_cleaner.py
│   │   └── feature_engineer.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── base_model.py
│   │   ├── ensemble_models.py
│   │   ├── traditional_models.py
│   │   └── neural_networks.py
│   ├── optimization/
│   │   ├── __init__.py
│   │   ├── bayesian_optimizer.py
│   │   └── hyperparameter_spaces.py
│   ├── evaluation/
│   │   ├── __init__.py
│   │   ├── metrics.py
│   │   ├── cross_validation.py
│   │   └── statistical_tests.py
│   ├── feature_importance/
│   │   ├── __init__.py
│   │   ├── shap_analysis.py
│   │   ├── permutation_importance.py
│   │   └── importance_aggregator.py
│   └── visualization/
│       ├── __init__.py
│       ├── plots.py
│       └── shap_plots.py
├── experiments/
│   ├── hyperparameter_optimization/
│   │   ├── run_optimization.py
│   │   └── optimization_results/
│   ├── model_comparison/
│   │   ├── compare_models.py
│   │   └── comparison_results/
│   └── feature_analysis/
│       ├── feature_importance.py
│       └── importance_results/
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_model_training.ipynb
│   ├── 04_hyperparameter_tuning.ipynb
│   ├── 05_feature_importance.ipynb
│   └── 06_results_analysis.ipynb
├── tests/
│   ├── __init__.py
│   ├── test_data_processing.py
│   ├── test_models.py
│   └── test_evaluation.py
├── results/
│   ├── model_performances/
│   ├── feature_importance/
│   ├── hyperparameters/
│   └── figures/
├── docs/
│   ├── methodology.md
│   ├── hyperparameter_details.md
│   ├── reproducibility_guide.md
│   └── api_documentation.md
└── docker/
    ├── Dockerfile
    └── docker-compose.yml
```

## Detailed Hyperparameter Configuration

### Gradient Boosting (Optimal Configuration)
```python
gradient_boosting_config = {
    'n_estimators': 387,
    'learning_rate': 0.142,
    'max_depth': 8,
    'min_samples_split': 12,
    'min_samples_leaf': 4,
    'subsample': 0.91,
    'max_features': 'sqrt',
    'random_state': 42,
    'validation_fraction': 0.1,
    'n_iter_no_change': 10,
    'tol': 1e-4
}
```

### Random Forest (Optimal Configuration)
```python
random_forest_config = {
    'n_estimators': 284,
    'max_depth': 12,
    'min_samples_split': 8,
    'min_samples_leaf': 2,
    'max_features': 'sqrt',
    'bootstrap': True,
    'oob_score': True,
    'random_state': 42,
    'n_jobs': -1,
    'class_weight': 'balanced'
}
```

### Support Vector Machine (Optimal Configuration)
```python
svm_config = {
    'C': 23.7,
    'gamma': 0.031,
    'kernel': 'rbf',
    'probability': True,
    'random_state': 42,
    'cache_size': 2000,
    'shrinking': True,
    'tol': 1e-3,
    'max_iter': 10000
}
```

### Artificial Neural Network (Optimal Configuration)
```python
ann_config = {
    'hidden_layer_sizes': (100, 50),
    'activation': 'relu',
    'alpha': 0.0189,
    'learning_rate_init': 0.0347,
    'max_iter': 673,
    'solver': 'adam',
    'early_stopping': True,
    'validation_fraction': 0.1,
    'n_iter_no_change': 20,
    'random_state': 42,
    'shuffle': True,
    'batch_size': 'auto'
}
```

### K-Nearest Neighbors (Optimal Configuration)
```python
knn_config = {
    'n_neighbors': 23,
    'weights': 'distance',
    'metric': 'euclidean',
    'algorithm': 'auto',
    'leaf_size': 30,
    'p': 2,
    'n_jobs': -1
}
```

### Decision Tree (Optimal Configuration)
```python
decision_tree_config = {
    'max_depth': 11,
    'min_samples_split': 15,
    'min_samples_leaf': 7,
    'max_features': 'sqrt',
    'criterion': 'gini',
    'splitter': 'best',
    'random_state': 42,
    'class_weight': 'balanced'
}
```

### Naive Bayes (Optimal Configuration)
```python
naive_bayes_config = {
    'var_smoothing': 2.37e-09
}
```

### Logistic Regression (Optimal Configuration)
```python
logistic_regression_config = {
    'C': 12.4,
    'penalty': 'l2',
    'solver': 'liblinear',
    'max_iter': 1247,
    'random_state': 42,
    'class_weight': 'balanced',
    'tol': 1e-4,
    'fit_intercept': True
}
```

## Bayesian Optimization Details

### Optimization Configuration
```python
bayesian_opt_config = {
    'surrogate_model': 'gaussian_process',
    'kernel': 'matern52',
    'acquisition_function': 'expected_improvement',
    'n_initial_points': 10,
    'n_iterations': 100,
    'random_state': 42,
    'noise_level': 1e-10,
    'n_restarts_optimizer': 5,
    'normalize_y': True,
    'alpha': 1e-6
}
```

### Cross-Validation Settings
```python
cv_config = {
    'cv_folds': 5,
    'scoring': 'roc_auc',
    'stratify': True,
    'shuffle': True,
    'random_state': 42,
    'n_jobs': -1
}
```

## Data Processing Pipeline

### Feature Scaling Configuration
```python
scaler_config = {
    'method': 'StandardScaler',
    'with_mean': True,
    'with_std': True,
    'copy': True
}

# Applied to features:
scaled_features = [
    'Age', 'Experience', 'Educational_Level', 'Risk_Taking',
    'Negative_Affectivity', 'Job_Dissatisfaction', 'SE_Relatives',
    'SE_Family', 'SE_Leader', 'SE_CoWorkers'
]
```

### Train-Test Split Configuration
```python
split_config = {
    'test_size': 0.25,
    'stratify': True,
    'random_state': 42,
    'shuffle': True
}
```

## Feature Importance Analysis Configuration

### SHAP Configuration
```python
shap_config = {
    'explainer_type': {
        'tree_models': 'TreeExplainer',
        'other_models': 'KernelExplainer'
    },
    'kernel_explainer_samples': 1000,
    'tree_explainer_check_additivity': False,
    'feature_perturbation': 'interventional'
}
```

### Permutation Importance Configuration
```python
permutation_config = {
    'n_repeats': 30,
    'random_state': 42,
    'scoring': 'roc_auc',
    'n_jobs': -1
}
```

## Statistical Testing Configuration

### McNemar's Test
```python
mcnemar_config = {
    'exact': False,
    'correction': True
}
```

### Bootstrap Configuration
```python
bootstrap_config = {
    'n_bootstrap_samples': 1000,
    'confidence_level': 0.95,
    'random_state': 42,
    'method': 'percentile'
}
```

## Complete Requirements

### Python Package Requirements
```
# requirements.txt
python>=3.8.0
numpy==1.21.5
pandas==1.4.2
scikit-learn==1.0.2
scipy==1.7.3
matplotlib==3.5.1
seaborn==0.11.2
shap==0.40.0
optuna==2.10.0
jupyter==1.0.0
notebook==6.4.8
plotly==5.6.0
joblib==1.1.0
xgboost==1.5.1
lightgbm==3.3.2
catboost==1.0.4
bayesian-optimization==1.4.0
mlxtend==0.19.0
imbalanced-learn==0.8.1
pytest==7.0.1
```

### Conda Environment
```yaml
# environment.yml
name: mining-safety-ml
channels:
  - conda-forge
  - defaults
dependencies:
  - python=3.8.10
  - numpy=1.21.5
  - pandas=1.4.2
  - scikit-learn=1.0.2
  - scipy=1.7.3
  - matplotlib=3.5.1
  - seaborn=0.11.2
  - jupyter=1.0.0
  - plotly=5.6.0
  - pip=21.2.4
  - pip:
    - shap==0.40.0
    - optuna==2.10.0
    - bayesian-optimization==1.4.0
```

## Docker Configuration

### Dockerfile
```dockerfile
FROM python:3.8.10-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN python setup.py install

EXPOSE 8888

CMD ["jupyter", "notebook", "--ip=0.0.0.0", "--port=8888", "--no-browser", "--allow-root"]
```

### Docker Compose
```yaml
version: '3.8'
services:
  mining-safety-ml:
    build: .
    ports:
      - "8888:8888"
    volumes:
      - .:/app
      - ./data:/app/data
      - ./results:/app/results
    environment:
      - JUPYTER_ENABLE_LAB=yes
```

## Execution Instructions

### 1. Environment Setup
```bash
# Clone repository
git clone https://github.com/mining-safety-ml/mining-safety-framework.git
cd mining-safety-framework

# Create conda environment
conda env create -f environment.yml
conda activate mining-safety-ml

# Or use pip
pip install -r requirements.txt
```

### 2. Data Preparation
```bash
# Download and prepare data
python src/data_preprocessing/data_loader.py
python src/data_preprocessing/data_cleaner.py
python src/data_preprocessing/feature_engineer.py
```

### 3. Model Training
```bash
# Run hyperparameter optimization
python experiments/hyperparameter_optimization/run_optimization.py

# Train models with optimal parameters
python experiments/model_comparison/compare_models.py

# Feature importance analysis
python experiments/feature_analysis/feature_importance.py
```

### 4. Results Reproduction
```bash
# Generate all results
python reproduce_results.py

# Run specific analyses
python notebooks/convert_to_scripts.py
python scripts/run_all_analysis.py
```

## Validation Protocol

### Cross-Validation Setup
- 5-fold stratified cross-validation
- Repeated 10 times with different random seeds
- Performance metrics calculated with 95% confidence intervals
- Statistical significance testing between models

### External Validation
- Hold-out test set (25% of data)
- Stratified sampling to maintain class balance
- No data leakage between training and test sets
- Bootstrap validation (n=1000) for robust estimates

## Computational Requirements

### Minimum Requirements
- CPU: Intel Core i5 or equivalent
- RAM: 16GB
- Storage: 10GB available space
- Python 3.8+

### Recommended Requirements
- CPU: Intel Core i7-9700K or equivalent
- RAM: 32GB
- GPU: NVIDIA GTX 1080Ti or better (for neural networks)
- Storage: 50GB SSD

### Execution Time Estimates
- Data preprocessing: ~5 minutes
- Hyperparameter optimization: ~2-4 hours (depending on hardware)
- Model training: ~30 minutes
- Feature importance analysis: ~1 hour
- Complete reproduction: ~4-6 hours

## Quality Assurance

### Code Quality
- PEP 8 compliant
- Type hints throughout
- Comprehensive docstrings
- Unit tests (>90% coverage)
- Integration tests

### Data Quality
- No missing values
- No duplicate records
- Outlier detection and handling
- Data validation checks
- Reproducible random seeds

### Result Validation
- Cross-validation protocols
- Statistical significance testing
- Confidence interval reporting
- Sensitivity analysis
- Robustness checks

## Support and Documentation

### API Documentation
Complete API documentation available in `docs/api_documentation.md`

### Methodology Details
Detailed methodology explanations in `docs/methodology.md`

### Troubleshooting
Common issues and solutions in `docs/troubleshooting.md`

### Contact Information
- Primary Contact: irshadkamal@gmail.com
- GitHub Issues: https://github.com/mining-safety-ml/issues
- Documentation: https://mining-safety-ml.readthedocs.io/