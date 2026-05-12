# Disease Prediction System

## Overview
This project is a Machine Learning-based Disease Prediction System that predicts possible diseases based on user symptoms. The system uses multiple machine learning algorithms and provides predictions along with confidence scores.

The project includes:
- Command Line Interface (CLI) prediction system
- GUI-based disease prediction system using Tkinter
- Data visualization and exploratory data analysis
- PCA analysis and feature importance visualization

---

## Features
- Disease prediction using symptoms
- Multiple Machine Learning models:
  - Random Forest
  - Support Vector Machine (SVM)
  - Naive Bayes
- GUI interface using Tkinter
- Top 3 disease predictions with confidence scores
- Data preprocessing and cleaning
- Feature importance visualization
- Symptom frequency analysis
- Correlation heatmap
- PCA analysis and visualization
- Confusion matrix generation

---

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Tkinter

---

## Project Structure

```text
Disease prediction - Copy/
│── graphs/
│   ├── confusion_matrix.png
│   ├── correlation_heatmap.png
│   ├── feature_importance.png
│   ├── pca_loadings.png
│   ├── pca_scatter.png
│   ├── pca_variance.png
│   ├── symptom_frequency.png
│   ├── top_symptoms.png
│
│── dataset.csv
│── Testing.csv
│── disease prediction .py
│── main.py
│── prediction_result.txt
│── requirements.txt
│── README.md
```

---

## Machine Learning Models Used
- Random Forest Classifier
- Support Vector Machine (SVM)
- Gaussian Naive Bayes

---

## How to Run

### 1. Create Virtual Environment (Optional)

```bash
python -m venv .venv
```

### 2. Activate Virtual Environment

#### PowerShell

```bash
.venv\Scripts\activate
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Run CLI Disease Prediction System

```bash
python "disease prediction .py"
```

### 5. Run GUI Disease Prediction System

```bash
python main.py
```

---

## Outputs
- Disease prediction based on symptoms
- Top 3 possible diseases with confidence scores
- Accuracy evaluation
- Feature importance graphs
- PCA visualizations
- Confusion matrix
- Symptom analysis graphs

---

## Sample Graphs Generated
- Confusion Matrix
- Correlation Heatmap
- Feature Importance
- PCA Scatter Plot
- PCA Variance Plot
- Symptom Frequency Graph

---

## Conclusion
This project demonstrates the use of Machine Learning in healthcare analytics for predicting diseases using symptom-based inputs. It combines prediction models, data visualization, and user-friendly interfaces to provide an interactive disease prediction system.

---

## Note
All generated graphs are automatically saved inside the `graphs` folder after execution.