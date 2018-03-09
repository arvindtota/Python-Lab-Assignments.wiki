## Welcome to Python Lab Assignment 3

## Author: Arvind Tota
## Objectives: Design programs for the given tasks using python 3.0

## Features:
1. Make a prediction using LDA
2. Comparing the accuracy of predicted data between Linear and RBF kernels using SVM.
3. Observing the Lemmitization, bigrams word frequency and  top 5 bigrams in a sentence.
4. Observing the accuracy of KNN algorithm when the K value is changed.

## Task 1:
In this task we were asked to make a prediction of our imagination by taking a dataset of our choice using LDA.

## Code:
![](https://github.com/arvindtota/Python-Lab-Assignments/blob/master/Lab%20Assignment%203/Documentation/one-c.PNG)

## Output:
![](https://github.com/arvindtota/Python-Lab-Assignments/blob/master/Lab%20Assignment%203/Documentation/one-o.PNG)

From the above output screenshot it can be observed that the application predicts if the weather would be hot, cold or normal.

## Task 2:
In this task we were asked to observe the accuracy of predicted dada between the Linear and RBF kernels using SVM.

## Code:
![](https://github.com/arvindtota/Python-Lab-Assignments/blob/master/Lab%20Assignment%203/Documentation/two-c.PNG)

## Output:
![](https://github.com/arvindtota/Python-Lab-Assignments/blob/master/Lab%20Assignment%203/Documentation/two-o.PNG)

Comparing the accuracy from the above screenshot, it can be observed that linear kernel SVM is more than 45% accurate than the RBF kernel SVM.

## Task 3:
Observing the lemmitization, bigram word frequency for an input file.

## Code:
![](https://github.com/arvindtota/Python-Lab-Assignments/blob/master/Lab%20Assignment%203/Documentation/three-c1.PNG)
![](https://github.com/arvindtota/Python-Lab-Assignments/blob/master/Lab%20Assignment%203/Documentation/three-c2.PNG)

## Output:
![](https://github.com/arvindtota/Python-Lab-Assignments/blob/master/Lab%20Assignment%203/Documentation/three-o.PNG)

From the above screenshot we can observe the lemmitization, bigrams frequency, top 5 bigram words for the given input file.

## Task 4:
Observing the accuracy of KNN algorithm when the K value is updated with a higher value.

## Code:
![](https://github.com/arvindtota/Python-Lab-Assignments/blob/master/Lab%20Assignment%203/Documentation/four-c.PNG)

## Output:
![](https://github.com/arvindtota/Python-Lab-Assignments/blob/master/Lab%20Assignment%203/Documentation/four-o.PNG)

The above output screenshot displays the accuracy of K for different values. It can be observed that the accuracy for K=10 is greater than the accuracy for k=50.

## Configuration:
Python 3.0
Pycharm IDE
Inbuilt python libraries like numpy.

## Limitations:
1. Task 1 takes more time to execute for the limited number of values in the dataset, if the values in the dataset are very high then the application consumes more time and space, which is the same for the task 3.
2. Accuracy of K cannot be predicted exactly as accuracy of 'k' increases from k=10 to k=15, but it decreases from k=10 to k=25 to k=50.

## References:
1. Reference for task 1: https://nicholastsmith.wordpress.com/2016/02/13/wine-classification-using-linear-discriminant-analysis-with-python-and-scikit-learn/
2. Data set for task 1: https://archive.ics.uci.edu/ml/datasets.html
3. Text for Bigram task: https://en.wikipedia.org/wiki/Stephen_Hawking
4. www.stackoverflow.com