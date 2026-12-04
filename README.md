# Binary Predictions of Poisonous Mushrooms

* **This repository holds an attempt to predict the edibility of mushrooms by using Decision Tree and Random Forest classifiers fort he Kaggle Challenge "Binary Predictions of Poisonous Mushrooms"**
"Binary Predictions of Poisonous Mushrooms" Kaggle challenge (https://www.kaggle.com/competitions/playground-series-s4e8/overview)

## Overview

* This section could contain a short paragraph which include the following:
  * **Definition of the tasks / challenge** - The purpose of this challenge is to use machine learning to analyze a dataset of categorical and numerical variables which describe attributes of mushrooms in order to predict if a mushroom is poisonous or edible. 
  * **Approach** - The approach used in this repository involves training a Decision Tree classifier and a Random Forest classifier on the same preprocessed dataset. The predictive performance of the two classifiers is compared using accuracy scores, confusion matrices, and classification reports. The better-performing model is then used to generate predictions for submission to the Kaggle competition.
  * **Summary of the performance achieved** - The Decision Tree achieved a prediction accuracy of 98.295%, while the Random Forest achieved an accuracy of 98.775%. The Random Forest was selected for submission to the Kaggle competition, resulting in a public score of 0.93297.

## Summary of Workdone

The dataset was inspected and found to contain numerous invalid values within the categorical variables. Invalid values were replaced with the string 'Invalid' to preserve observations that may contain information useful to the training of the models. The cleaned dataset was then split into training and testing subsets, and the categorical variables were numerically encoded.

A Decision Tree classifier was implemented using scikit-learn and achieved a prediction accuracy of 98.295%. A Random Forest classifier was then implemented with a maximum depth of 15 and a total of 20 decision trees. This classifier achieved a prediction accuracy of 98.775%, outperforming the individual Decision Tree by 0.480 percentage points.

The trained Random Forest classifier was then used to generate predictions for the unlabeled competition dataset, test.csv. These predictions were exported to submission.csv and submitted to the Kaggle competition, resulting in a final private Matthews Correlation Coefficient (MCC) score of 0.93297.

### Data

* Data:
  * Type: 17 categorical variables, 3 numerical variables
    * Input: CSV file containing physical characteristics of mushrooms, including cap diameter, cap shape, gill color, stem height, and habitat.
    * Output: Binary classification of mushrooms as edible (1) or poisonous (0).
  * Size: 3,116,945 rows
  * Instances (Train, Test, Validation Split):
    * Training: 2,493,556 rows (80% of cleaned dataset)
    * Testing: 623,389 rows (20% of cleaned dataset)
    * Validation: None
    * Competition testing: Separate unlabeled dataset provided by Kaggle.
     

#### Preprocessing / Clean up

* The dataset contained many invalid values in multiple variables. Instead of removing the rows containing these values, the invalid values were instead replaced with the string "Invalid". This was done in order to not lose potentially valuable data. No rows were removed from the training dataset.


#### Data Visualization

![Data Visualization](DataVisualization.png)
* Data Visualization of categorical variables with invalid values replaced with 'invalid'. 0 refers to poisonous mushrooms, 1 refers to edible mushrooms.

### Problem Formulation

* **Input / Output**
  * **Input:** 17 categorical variables and 3 numerical variables describing the physical and environmental characteristics of mushrooms. Categorical variables were transformed using one-hot encoding prior to model training.
  * **Output:** Binary classification of mushrooms as edible (1) or poisonous (0).

* **Models**
  * **Decision Tree Classifier:** A Decision Tree was selected as the baseline model due to its ability to identify nonlinear relationships between features and classifications without requiring feature scaling.
  * **Random Forest Classifier:** A Random Forest was selected to investigate whether combining multiple Decision Trees would improve predictive accuracy and generalization compared to an individual Decision Tree.

* **Loss, Optimizer, and Other Hyperparameters**
  * **Loss/Criterion:** Both classifiers use the default Gini impurity criterion to evaluate the quality of each split within a Decision Tree.
  * **Optimizer:** Neither classifier requires a conventional optimizer, such as gradient descent. Instead, the trees are constructed using a greedy splitting algorithm that seeks to maximize the reduction in impurity.
  * **Decision Tree Hyperparameters:** Default scikit-learn parameters were used, with no restriction on the maximum depth of the tree.
  * **Random Forest Hyperparameters:**
    * `n_estimators = 20`: Number of Decision Trees within the forest.
    * `max_depth = 15`: Maximum depth of each individual tree.
    * `n_jobs = -1`: Utilizes all available CPU cores for parallel computation.
    * `random_state = 42`: Ensures reproducibility of the model.
  * The number of trees and maximum depth were restricted to reduce computational expense during training.

### Training

* **Software and Hardware:** Both classifiers were implemented using scikit-learn in a Python Jupyter Notebook running through Windows Subsystem for Linux (WSL). Training was performed locally on a Lenovo ThinkPad, with 28 GB of RAM allocated to WSL.

* **Training Duration:** The Decision Tree required significantly less training time than the Random Forest. The initial attempt to train a Random Forest with the default hyperparameters ran for over two hours before the connection was lost. Training was subsequently completed using a reduced number of trees and a restricted maximum depth.

* **Training Curves:** Traditional training curves displaying loss as a function of epochs are not applicable to these classifiers, as neither model uses epoch-based training. Model performance was instead evaluated using accuracy scores, confusion matrices, and classification reports.

* **Stopping Criteria:** The Decision Tree was allowed to grow until its nodes were pure or no further valid splits could be made. For the Random Forest, each individual tree was restricted to a maximum depth of 15, and training concluded once all 20 trees had been constructed.

* **Difficulties and Resolutions:** The primary difficulty encountered during training was the computational expense of the Random Forest due to the large number of observations in the dataset. This was resolved by reducing the number of trees from 100 to 20, restricting the maximum depth to 15, and enabling parallel computation across all available CPU cores.

### Performance Comparison

* **Performance Metrics:**
  * **Accuracy:** The proportion of correctly classified mushrooms relative to the total number of observations.
  * **Precision:** The proportion of predictions for a given class that were correctly classified.
  * **Recall:** The proportion of actual observations belonging to a given class that were correctly identified.
  * **F1-score:** The harmonic mean of precision and recall.
  * **Matthews Correlation Coefficient (MCC):** A binary classification metric ranging from -1 to 1 that accounts for all four outcomes of the confusion matrix. This is the primary evaluation metric used by the Kaggle competition.

#### Model Comparison

| Performance Metric | Decision Tree | Random Forest |
|---|---:|---:|
| Accuracy | 98.295% | 98.775% |
| Macro Average Precision | 0.98 | 0.99 |
| Macro Average Recall | 0.98 | 0.99 |
| Macro Average F1-score | 0.98 | 0.99 |
| Kaggle Public MCC Score | N/A | 0.93297 |
| Kaggle Private MCC Score | N/A | 0.93285 |

Both classifiers demonstrated high predictive accuracy, with the Random Forest outperforming the individual Decision Tree by approximately 0.480 percentage points. The Random Forest also demonstrated improvements in precision, recall, and F1-score. Based on these results, the Random Forest was selected to generate predictions for the Kaggle competition.

#### Confusion Matrices

The confusion matrices below illustrate the distribution of correct and incorrect classifications for both models. Of particular interest are the instances in which poisonous mushrooms were incorrectly classified as edible.

<img src="DecisionTree_CM.png" width="48%"> <img src="RandomForest_CM.png" width="48%">

### Conclusions

Both the Decision Tree and Random Forest classifiers demonstrated high predictive accuracy in determining whether a mushroom is poisonous or edible based on its physical characteristics. The Random Forest outperformed the individual Decision Tree, suggesting that combining multiple decision trees improves classification performance for this dataset.

Despite restrictions on the number of trees and maximum depth due to computational limitations, the Random Forest achieved an accuracy of 98.775% and a private Kaggle MCC score of 0.93297. These results demonstrate that a relatively constrained Random Forest can achieve strong predictive performance on a large dataset containing both categorical and numerical variables.

Further improvements could potentially be achieved through hyperparameter optimization, alternative data cleaning techniques, and the implementation of additional classification algorithms.

### Future Work

* **Hyperparameter Optimization:** The next step would be to investigate how increasing the number of trees and maximum depth of the Random Forest affects predictive performance. Given access to greater computational resources, a more extensive hyperparameter search could be conducted.

* **Alternative Classification Models:** Additional ensemble methods, such as Gradient Boosting and XGBoost, could be implemented to determine whether they outperform the Random Forest.

* **Feature Importance:** Further analysis could be conducted to determine which physical and environmental characteristics contribute most significantly to the classification of mushrooms as edible or poisonous.

* **Data Preprocessing:** Alternative methods for handling missing and invalid values could be investigated to determine their impact on model performance.

* **Misclassification Analysis:** Further investigation into the characteristics of incorrectly classified mushrooms could provide insight into the limitations of the models, particularly in cases where poisonous mushrooms are incorrectly classified as edible.

## How to Reproduce Results

### Installation and Setup

1. Clone the GitHub repository:

   ```bash
   git clone https://github.com/mlecooklive-code/Kaggle_Project.git
   cd Kaggle_Project
   ```

2. Install Git LFS and retrieve the dataset files:

   ```bash
   git lfs install
   git lfs pull
   ```

3. Install the required Python libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn jupyterlab
   ```

4. Launch JupyterLab:

   ```bash
   jupyter lab
   ```

### Reproducing the Results

1. Ensure that `train.csv` and `test.csv` are located in the same directory as the Jupyter Notebook.
2. Open `Mushroom_Final_Classification.ipynb`.
3. Execute all cells sequentially. The notebook performs the following:
   * Data exploration and cleaning.
   * Exploratory data analysis and visualization.
   * Training and testing data partitioning.
   * Missing value imputation and categorical feature encoding.
   * Decision Tree training and evaluation.
   * Random Forest training and evaluation.
   * Prediction on the unlabeled Kaggle test dataset.
   * Generation of `submission.csv`.
4. Upload the generated `submission.csv` to the [Kaggle competition](https://www.kaggle.com/competitions/playground-series-s4e8) to obtain an MCC score.

### Computational Resources

Due to the size of the dataset, access to sufficient RAM and a multicore CPU is recommended. GPU or TPU acceleration is not required, as both classifiers use CPU-based implementations through scikit-learn. The notebook can be executed locally or through a cloud-based environment, such as Google Colab or Kaggle Notebooks, provided sufficient memory is available.

### Reproducibility

A random state of 42 was specified for the training/testing split and the Random Forest classifier to ensure reproducibility. Minor variations in the Decision Tree results may occur because a random state was not explicitly specified for this classifier.

### Overview of files in repository

* `train.csv` - Labeled training dataset used for data exploration, preprocessing, model training, and evaluation.
* `test.csv` - Unlabeled test dataset used to generate predictions for the Kaggle competition.
* `Mushroom_Final_Classification.ipynb` - Final Jupyter Notebook containing data cleaning, exploratory data analysis, preprocessing, model training, evaluation, and prediction.
* `DataVisualiztion.png` - Visualization of categorical variable distributions for edible and poisonous mushrooms.
* `DecisionTree_CM.png` - Confusion matrix for the Decision Tree classifier.
* `RandomForest_CM.png` - Confusion matrix for the Random Forest classifier.
* `submission.csv` - Final exported CSV file containing the Random Forest predictions submitted to Kaggle.
* `README.md` - Project report detailing the problem formulation, methodology, implementation, results, conclusions, and instructions for reproducing the results.

### Software Setup

#### Required Python Packages

| Package | Purpose |
|---|---|
| `numpy` | Numerical operations and array manipulation |
| `pandas` | Data loading, cleaning, and manipulation |
| `matplotlib` | Data visualization |
| `seaborn` | Statistical data visualization |
| `scikit-learn` | Data preprocessing, model training, and performance evaluation |
| `ipython` | Interactive display of data |
| `jupyterlab` | Execution of the Jupyter Notebook |
| `pathlib` | File path management (Python standard library) |

#### Installation

The required Python packages can be installed using pip:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn ipython jupyterlab
```

Git and Git LFS are also required to clone the repository and retrieve the dataset files. Installation instructions can be found at:

* [Git](https://git-scm.com/downloads)
* [Git LFS](https://git-lfs.com/)

This project is implemented as a standalone Jupyter Notebook and does not require installation as a separate Python package. Once the repository has been cloned and the required dependencies have been installed, the notebook can be executed directly through JupyterLab.

### Data

#### Data Acquisition

The original datasets are available through the [Binary Prediction of Poisonous Mushrooms Kaggle Competition](https://www.kaggle.com/competitions/playground-series-s4e8/data).

The datasets (`train.csv` and `test.csv`) are also included in this repository and can be retrieved using Git LFS:

```bash
git lfs pull
```

#### Data Preprocessing

All preprocessing steps are implemented in `Mushroom_Final_Classification.ipynb`. No manual preprocessing is required prior to executing the notebook.

The training data preprocessing procedure consists of the following steps:

1. Load the original training dataset using pandas.
2. Convert the target variable into binary numerical values, with edible mushrooms represented by 1 and poisonous mushrooms represented by 0.
3. Remove the `id` column from the training features.
4. Identify invalid categorical values and replace them with `Invalid` to preserve observations.
5. Partition the cleaned dataset into 80% training data and 20% testing data using stratified sampling.
6. Replace missing categorical values with `Missing` and missing numerical values with the median of their respective features.
7. Transform categorical variables using one-hot encoding.

The preprocessing transformer is fitted exclusively on the training partition and subsequently applied to the local testing partition and the unlabeled Kaggle test dataset.

### Training

Both models can be trained directly by executing the cells in `Mushroom_Final_Classification.ipynb` following data preprocessing.

1. Initialize the Decision Tree classifier using the default scikit-learn hyperparameters.
2. Train the Decision Tree using the preprocessed training partition and corresponding target labels.
3. Generate predictions on the local testing partition and evaluate model performance.
4. Initialize the Random Forest classifier with the following hyperparameters:
   * `n_estimators = 20`
   * `max_depth = 15`
   * `n_jobs = -1`
   * `random_state = 42`
5. Train the Random Forest using the same preprocessed training partition and corresponding target labels.
6. Generate predictions on the local testing partition and evaluate model performance.
7. Compare the accuracy scores, classification reports, and confusion matrices of both classifiers.

Both models are trained using the scikit-learn `fit()` method, and predictions are generated using the `predict()` method. Training and evaluation are performed automatically when the notebook is executed sequentially.

#### Performance Evaluation

Performance evaluation is implemented directly in `Mushroom_Final_Classification.ipynb` following the training of each classifier.

1. Generate predictions on the preprocessed local testing partition using the `predict()` method.
2. Calculate classification accuracy using `accuracy_score()`.
3. Generate a classification report using `classification_report()` to obtain precision, recall, F1-score, and support for each class.
4. Generate a confusion matrix using `confusion_matrix()` and visualize the results using `ConfusionMatrixDisplay()`.
5. Compare the performance metrics and confusion matrices of both classifiers.

To evaluate performance on the Kaggle competition dataset, execute the remaining notebook cells to generate predictions using the trained Random Forest classifier. Upload the resulting `submission.csv` file to the Kaggle competition to obtain a Matthews Correlation Coefficient (MCC) score.

All local performance evaluation steps are executed automatically when the notebook is run sequentially.


## Citations

* ChatGPT was used as a supplementary resource throughout this project for programming guidance, troubleshooting, clarification of machine learning concepts, and assistance with the organization and formatting of project documentation.
