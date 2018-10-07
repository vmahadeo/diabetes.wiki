Welcome to the diabetes project wiki!

# Introduction and Objectives

The goal of this project is to predict the readmission status of diabetes patients using machine learning algorithms.  Our data comes from the UCI Machine Learning Repository ([see here](http://archive.ics.uci.edu/ml/datasets/Diabetes+130-US+hospitals+for+years+1999-2008)).  Our study is an extension of the paper "Impact of HbA1c Measurement on Hospital Readmission Rates: Analysis of 70,000 Clinical Database Patient Records" ([see here](https://www.hindawi.com/journals/bmri/2014/781670/)).

To predict whether a patient has been readmitted or not, we will use binary classifiers.  The first attempt is using a simple Decision Tree with a Gini Index for splitting.  To assess our classifiers we will use ROC plots and confusion matrices.

## Decision Tree Results
Our first attempt at this model is using a basic decision tree in which the splitting is determined by the Gini Index.  Below we show the confusion matrix for this case.


|  | Readmitted (actual) | Not Readmitted (actual) |
|---|------------|----------------|
| ***Readmitted (predicted)*** | 14.8% | 17.4% |
| ***Not Readmitted (predicted)*** | 26.1% | 41.7% |

As can be seen from the table above, our decision tree model only predicts the correct result approximately 55% of the time whereas the rest is either a Type I or Type II error.  Clearly, this needs to be improved.

Below we show an ROC curve for this decision tree at various tree depths.
![](https://github.com/vmahadeo/diabetes/blob/master/dt_roc_md.png)

In an ROC plot, the diagonal line (black, dashed line) represents a completely random classifier.  Curves above the line are better than random and curves below are worse than random. The decision tree algorithm is slightly better than random, but there is significant room for improvement.  We also note that we get better results with a pruned tree with a maximum depth between 5 and 10 levels.  The worst results occur when there is no maximum depth enforced.

To rectify the problems with the decision tree model, we will attempt a Random Forest Model.

## Random Forest Results
Here is the confusion matrix for a random forest containing 100 decision trees.

|  | Readmitted (actual) | Not Readmitted (actual) |
|---|------------|----------------|
| ***Readmitted (predicted)*** | 15.8% | 18.4% |
| ***Not Readmitted (predicted)*** | 25.2% | 40.6% |

The first thing we notice is that there is very little difference between a single decision tree model and a random forest model in terms of the confusion matrix.  In other words, a single decision tree is a good approximation for the entire forest.

The ROC plot for the random forest model is shown below:
![](https://github.com/vmahadeo/diabetes/blob/master/rf_roc_md.png)

Once again, the results are very similar to the single decision tree case.

## Principal component analysis
Here we show the contribution of the original feature space after constructing a new set of orthogonal features using PCA.

![](https://github.com/vmahadeo/diabetes/blob/master/PCA_FEAT.png)

We can see that race and gender contribute the most to the variation of this dataset.  

## Potential Improvements
In order to improve these results we will first look at the Gini importance of all the features.  This will help us decide how to prune our model by eliminating features that are simply adding noise without significantly helping with the classification.
![](https://github.com/vmahadeo/diabetes/blob/master/pie_import.png)

It is clear from the above pie chart that the three least important features for classification are age, admission source ID, and gender.  In the next sections will try to improve our results by removing these features from our trees.