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



### Problem Formulation

* Define:
  * Input / Output
  * Models
    * Describe the different models you tried and why.
  * Loss, Optimizer, other Hyperparameters.

### Training

* Describe the training:
  * How you trained: software and hardware.
  * How did training take.
  * Training curves (loss vs epoch for test/train).
  * How did you decide to stop training.
  * Any difficulties? How did you resolve them?

### Performance Comparison

* Clearly define the key performance metric(s).
* Show/compare results in one table.
* Show one (or few) visualization(s) of results, for example ROC curves.

### Conclusions

* State any conclusions you can infer from your work. Example: LSTM work better than GRU.

### Future Work

* What would be the next thing that you would try.
* What are some other studies that can be done starting from here.

## How to reproduce results

* In this section, provide instructions at least one of the following:
   * Reproduce your results fully, including training.
   * Apply this package to other data. For example, how to use the model you trained.
   * Use this package to perform their own study.
* Also describe what resources to use for this package, if appropirate. For example, point them to Collab and TPUs.

### Overview of files in repository

* Describe the directory structure, if any.
* List all relavent files and describe their role in the package.
* An example:
  * utils.py: various functions that are used in cleaning and visualizing data.
  * preprocess.ipynb: Takes input data in CSV and writes out data frame after cleanup.
  * visualization.ipynb: Creates various visualizations of the data.
  * models.py: Contains functions that build the various models.
  * training-model-1.ipynb: Trains the first model and saves model during training.
  * training-model-2.ipynb: Trains the second model and saves model during training.
  * training-model-3.ipynb: Trains the third model and saves model during training.
  * performance.ipynb: loads multiple trained models and compares results.
  * inference.ipynb: loads a trained model and applies it to test data to create kaggle submission.

* Note that all of these notebooks should contain enough text for someone to understand what is happening.

### Software Setup
* List all of the required packages.
* If not standard, provide or point to instruction for installing the packages.
* Describe how to install your package.

### Data

* Point to where they can download the data.
* Lead them through preprocessing steps, if necessary.

### Training

* Describe how to train the model

#### Performance Evaluation

* Describe how to run the performance evaluation.


## Citations

* Provide any references.
