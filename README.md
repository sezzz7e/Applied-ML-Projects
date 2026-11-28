# Applied ML Projects

A collection of practical Machine Learning and Deep Learning projects developed using Python, Scikit-learn, TensorFlow, Keras, and other machine learning libraries.

This repository demonstrates practical implementation of data preprocessing, exploratory data analysis, regression, image classification, model optimization, and predictive analytics.

## About

This portfolio contains machine learning projects completed as part of a practical Machine Learning training program. Each project includes its implementation notebook, relevant datasets or dataset references, evaluation results, and visualizations.

## Projects

### Task 2 – California Housing Price Prediction

**Objective:** Predict median house values using supervised regression algorithms.

**Algorithms:**
- Linear Regression
- Ridge Regression
- Tuned Ridge Regression

**Evaluation metrics:**
- R² Score
- Root Mean Squared Error (RMSE)

**Best result:** Linear Regression achieved an R² score of 0.625734 and RMSE of 70,031.49.

[View Task 2](./Task-2-California-Housing-Regression/)

### Task 3 – CIFAR-10 CNN Image Classification

**Objective:** Develop a Convolutional Neural Network for multi-class image classification using the CIFAR-10 dataset.

**Technologies and techniques:**
- Python
- TensorFlow / Keras
- Convolutional Neural Networks
- Data Augmentation
- Max Pooling
- Dropout
- Model Evaluation

**Dataset:** CIFAR-10, containing 10 image classes.

[View Task 3](./Task-3-CIFAR10-CNN-Classification/)

### Task 4 – Clinical Disease Prediction

**Objective:** Develop a machine learning classification pipeline for diabetes prediction using clinical features.

**Dataset:** Pima Indians Diabetes Database.

**Algorithms:**
- Support Vector Machine (SVM)
- Random Forest
- XGBoost

**Techniques:**
- Exploratory Data Analysis
- Missing-value handling
- Standard Scaling
- SMOTE
- Stratified 5-Fold Cross-Validation
- GridSearchCV Hyperparameter Tuning

**Selected model:** Support Vector Machine based on the highest cross-validation recall.

**Test performance:**
- Accuracy: 72.73%
- Precision: 58.33%
- Recall: 77.78%
- F1 Score: 66.67%
- ROC-AUC: 79.31%

[View Task 4](./Task-4-Clinical-Disease-Prediction/)

## Technologies Used

| Category | Tools |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Deep Learning | TensorFlow, Keras |
| Boosting | XGBoost |
| Imbalanced Learning | Imbalanced-learn, SMOTE |
| Development | Google Colab, Jupyter Notebook |
| Version Control | Git, GitHub |

## Repository Structure

```text
Applied-ML-Projects/
├── README.md
├── Task-2-California-Housing-Regression/
├── Task-3-CIFAR10-CNN-Classification/
└── Task-4-Clinical-Disease-Prediction/
```

## How to Use

1. Clone the repository:

   ```bash
   git clone https://github.com/sezzz7e/Applied-ML-Projects.git
   ```

2. Open the required task folder.

3. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.

4. Install the required dependencies.

5. Download the dataset using the source provided in the respective task README.

6. Execute the notebook cells in order.

## Datasets

- California Housing: Scikit-learn California Housing dataset.
- CIFAR-10: https://www.kaggle.com/competitions/cifar-10
- Pima Indians Diabetes: https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database

## Disclaimer

The clinical disease prediction project is an educational machine learning experiment and is not intended for clinical diagnosis or medical decision-making.

## Author

**Abdullah Shehzad**

GitHub: [@sezzz7e](https://github.com/sezzz7e)

BS Software Engineering

## License

This repository is available under the MIT License unless otherwise specified.
