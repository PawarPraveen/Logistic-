# Logistic Regression on Iris Dataset

This repository contains a Jupyter notebook demonstrating a logistic regression workflow using the classic Iris dataset from `scikit-learn`.

## Project Overview

The notebook `Logistic_Regression.ipynb` covers:

- loading the Iris dataset into a `pandas` DataFrame
- checking for missing values and computing basic statistics
- visualizing feature relationships and class separation
- splitting data into training and test sets
- standardizing input features with `StandardScaler`
- training a logistic regression classifier
- making predictions and printing model outputs
- evaluating model performance with accuracy and log loss
- visualizing predicted probabilities and decision boundaries

## Key Notebook Sections

1. **Data Loading and Inspection**
   - loads `iris` from `sklearn.datasets`
   - converts the data into a DataFrame
   - appends the target species labels

2. **Exploratory Data Analysis**
   - prints dataset head and summary statistics
   - plots feature vs target scatter plots
   - creates a pairplot with species coloring

3. **Data Preparation**
   - splits data into training and test sets (`train_test_split`)
   - scales features using `StandardScaler`

4. **Model Training and Prediction**
   - trains `LogisticRegression`
   - computes accuracy on the test set
   - predicts class labels and prediction probabilities
   - trains a multinomial logistic regression model as well

5. **Evaluation and Visualization**
   - computes `log_loss`
   - visualizes predicted probability curves for class 0
   - plots probability distributions for all target classes

## Dependencies

The notebook requires the following Python libraries:

- `pandas`
- `scikit-learn`
- `matplotlib`
- `seaborn`

You can install them with:

```bash
pip install pandas scikit-learn matplotlib seaborn
```

## Running the Notebook

1. Open the repository folder in VS Code or your preferred environment.
2. Launch Jupyter Notebook or JupyterLab.
3. Open `Logistic_Regression.ipynb`.
4. Run the cells in order from top to bottom.

## Notes

- The notebook uses the built-in Iris dataset, so no external data download is required.
- The workflow demonstrates a basic supervised classification pipeline with preprocessing and visualization.

## File

- `Logistic_Regression.ipynb` - main notebook containing the full analysis and model training.
