Kaggle competition : San Fransisco Crime
========================================

1. <a href=#what> What is kaggle_SF_Crime ? </a>
2. <a href=#learn> What did we learn ? </a>

<a name="what" />
##What is kaggle_SF_Crime ?

As a part of a Machine Learning class at École Centrale Paris, with pierre I took part in a Kaggle Challenge that focused on predicting the type of Crime from given information on the time and place the crime took place.
You can find the full description of the challenge on [the dedicated kaggle page](https://www.kaggle.com/c/sf-crime).

The original data used for the project can also be found and downloaded from the [kaggle page](https://www.kaggle.com/c/sf-crime/data).

This repository contains the data, the code that was used for that data analysis and graphs that were created during the first stages of data analysis.

We participated in the challenge as a team with [pierrestock](https://github.com/pierrestock/), who pubished his analysis with the K-neirest neighbours method [here](https://github.com/pierrestock/sklearn_project).


<a name="learn" />
##What did we learn ?

We decided to split the work between Pierre and myself and I specifically focused on plot generation, SVM and Decision Trees. 

We went through the following steps : 

1. Data preparation
    + Data cleaning : detection and deletion of (the few) outliers
    + Data transformation : extracted relevant time and space variables and translated them to usable format

2. Data analysis
    + Data visualization
    + Training of the algorithms on test data
    + Evaluation of algorithm on kept out data

3. Competition 
    + Predicted results using the best performing algorithms
    + Saved results under a format that could be read by Kaggle
    + Submitted the results for ranking on the Kaggle Challenge leaderboard



##Path for improvement 

As a first project 

You need to decompress the data.zip to the existing data folder in order to execute the code

To follow the unraveling of the project's development the logical jupyter notebooks reading order is :

Average Prediction Classifier
ML plot
ML Decision Tree Feature Selection
ML Decision Tree Criterion Selection
ML Decision Tree Calibration Comparison
ML Decision SVM



