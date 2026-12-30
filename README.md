# Student Performance Prediction

A machine learning project for predicting and classifying student academic performance using the UCI Student Performance datasets.

## Project Overview

This project uses student information and academic-related attributes to build machine learning models for student performance prediction.

The original notebook was provided by the course professor and was designed to run in Google Colab. This version has been adapted for a professional local development workflow in Visual Studio Code while preserving the original machine learning workflow.

## Objectives

The project covers two prediction tasks:

1. **Regression** — predict a student's final numeric grade.
2. **Classification** — classify a student into a Pass/Fail category.

The notebook also includes exploratory data analysis, visualization, model evaluation, and discussion of the results.

## Dataset

The project uses two CSV files:

- `student-mat.csv` — student performance data for Mathematics.
- `student-por.csv` — student performance data for Portuguese.

Both files should be placed inside the project's `data/` directory.

Expected structure:

```text
StudentPerformancePrediction/
├── data/
│   ├── student-mat.csv
│   └── student-por.csv
├── notebooks/
│   ├── StudentPerformancePrediction.ipynb

├── requirements.txt
├── README.md
└── .gitignore
```

## Technologies Used

- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Visual Studio Code

## Machine Learning Workflow

The notebook follows the general workflow below:

1. Load and explore the datasets.
2. Inspect the structure and contents of the data.
3. Prepare and combine the relevant data.
4. Perform exploratory data analysis.
5. Visualize relationships between variables.
6. Prepare features and target variables.
7. Train a Linear Regression model for continuous grade prediction.
8. Evaluate the regression model using appropriate regression metrics.
9. Create a Pass/Fail classification target.
10. Train a Logistic Regression model.
11. Evaluate the classification model using classification metrics.
12. Discuss the results and prepare the final report.

## Local VS Code Environment

The project uses a project-specific Python virtual environment.

Create the environment from the project folder:

```powershell
python -m venv .venv
```

Activate it in PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Upgrade pip:

```powershell
python -m pip install --upgrade pip
```

Install the required packages:

```powershell
python -m pip install -r requirements.txt
```

Register the environment as a Jupyter kernel:

```powershell
python -m ipykernel install --user --name studentperformanceprediction --display-name "Python (StudentPerformancePrediction)"
```

Then open `StudentPerformancePrediction.ipynb` in VS Code and select:

```text
Python (StudentPerformancePrediction)
```

as the notebook kernel.

## Running the Project

1. Open the project folder in VS Code.
2. Make sure `.venv` is activated.
3. Confirm that both CSV files are inside `data/`.
4. Open `StudentPerformancePrediction.ipynb`.
5. Select the `Python (StudentPerformancePrediction)` kernel.
6. Run the notebook cells from top to bottom.

The notebook checks for the required dataset files and reports a clear error if they are missing.

## Google Colab to VS Code Adaptation

The professor's original notebook was written for Google Colab. The local version removes Colab-specific assumptions and metadata.

The main local adaptation is dataset loading.

Instead of assuming that the CSV files exist directly in the notebook's working directory, the VS Code version uses:

```python
from pathlib import Path

DATA_DIR = Path("data")
```

and loads:

```python
student_mat = pd.read_csv(DATA_DIR / "student-mat.csv", sep=";")
student_por = pd.read_csv(DATA_DIR / "student-por.csv", sep=";")
```

This makes the project independent of Google Colab's temporary runtime environment.

## Reproducibility

The project uses a dedicated virtual environment and a `requirements.txt` file so that the Python dependencies can be recreated on another machine.

Do not commit the `.venv/` directory to version control.

## Important Note

This repository contains a VS Code adaptation of the professor-provided notebook. The adaptation is intended to change the execution environment, file organization, and Colab-specific parts without silently changing the underlying assignment workflow.

## Project Status

**Environment:** VS Code / local Python  
**Notebook:** Jupyter Notebook  
**Status:** Environment setup and Colab-to-VS Code adaptation
