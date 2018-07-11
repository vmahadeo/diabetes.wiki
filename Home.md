Welcome to the diabetes project wiki!

### Introduction and Objectives

The goal of this project is to predict the readmission status of diabetes patients using machine learning algorithms.  Our data comes from the UCI Machine Learning Repository ([see here](http://archive.ics.uci.edu/ml/datasets/Diabetes+130-US+hospitals+for+years+1999-2008)).  Our study is an extension of the paper "Impact of HbA1c Measurement on Hospital Readmission Rates: Analysis of 70,000 Clinical Database Patient Records" ([see here](https://www.hindawi.com/journals/bmri/2014/781670/)).

To predict whether a patient has been readmitted or not, we will use binary classifiers.  The first attempt is using a simple Decision Tree with a Gini Index for splitting.  We will then use the Information Gain function for splitting and compare the two results.