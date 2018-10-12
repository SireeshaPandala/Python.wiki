Name – Dileep Kumar (Class ID – 8) Name – Sireesha (class ID – 22) Team – 7

# Implementing a Model using Naive Bayes' classifier: 
## Introduction:
 Naive Bayes' classification technique based on Bayes Theorem. It assumes that the presence of a particular feature in a class is unrelated to the presence of any other feature. Linear Discriminant Analysis classifier is used to perform a supervised dimensionality reduction, by maximizing the space between the classes.
## Objectives:
 Get the data from by any source and form a prediction model using the algorithm Naive Bayes' so that we can make predictions from the data provided. Plotting the how many different kind of data we have using LDA and KNN

## Approach: 
imported data from the sklearn datasets and form the train and test data which fits the data into the Naive Bayes model and plot the data points using the model and form a prediction model.

## Parameters:
 Data is taken form the sklearn datasets and perform  the Naive Bayes algorithm.

## Conclusion: 
Applied the Naive Bayes and LDA algorithm on the Iris data and plotted the data points using the matplotlib and formed the classes of data with maximum distance so that we can predict using the data points and the class they belong to.

## ScreenShots:
 NaiveBayes Code

![Naive code](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/Naive%20Bayes%20Code.PNG)

### Output: 

![Output](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/Naive%20Bayes%20Output.PNG)

![Graph](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/Naive%20Bayes%20Graph.PNG)

# 2.	Implementing Support Vector Machine Classification Algorithm:

## Introduction: 
SVC is a classifier that is used to create a boundary between classes of data for the better and correct visualization of data.

## Objectives: 
Get the data from by any source and split the data into 20% test and 80% training data and apply SVC with poly kernel with degree 4 and SVC with RBF kernel and find the accuracies of the predicted values using both the methods.Changing gamma and C parameters in the model to see how the result may change.

## Approach: 
Got the data from the sklearn datasets and assigned the categories. Assigned the data to train and test using the train test split so that the values are assigned to the train and test. Created two models SVC poly Kernel and SVC RBF Kernel and fit the data into the models and calculated the predicted and found the accuracy score for both values which are calculated by two separate models.Changed gamma and C parameters in the model as[0.1,100] and [0.1,1000], also plotted change when gamma and C parameters are changed.

## Parameters: 
Data is taken form the sklearn datasets and perform apply the SVC algorithm.

## Conclusion: 
Applied the SVC algorithm on the data that is being collected from the sklearn data sets and calculated the predicted values using the two models SVC poly kernel and SVC RBF kernel and calculated the accuracies for the both predicted values. Accuracy score is very accurate when used RBF kernel compared to the poly kernel.Gamma is a parameter for non linear hyperplanes.The higher the gamma value it tries to exactly fit the training data set.Increasing gamma leads to overfitting as the classifier tries to perfectly fit the training data.C is the penalty parameter of the error term. It controls the trade off between smooth decision boundary and classifying the training points correctly.Increasing C values may lead to overfitting the training data.

## ScreenShots: 
### Code: 

![Code 1](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/SVM%20Code%201.PNG)

![Code 2](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/SVM%20Code%202.PNG)

## Output: 

![Gamma 1](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/SVM%20Gamma%201.PNG)

![Gamma 2](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/SVM%20Gamma%202.PNG)

![C 1](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/SVM%20C%201.PNG)

![C 2](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/SVM%20C%202.PNG)

![Ot](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/SVM%20output.PNG)

## Summary: 
Accuracy can be increased by mapping the data into feature space and separating the data using a large margin hyperplane and by the aid of new kernels. RBF kernel is best suited for the model and the accuracy level is always maximum.

# Summarization of the data from an Input file:
## Introduction: 
Summarizing the data present in a file using Tokenization, Lemmatization and Bigrams in the NLP library.

## Objectives: 
Read the data from an input file and summarizing the data using various steps and get the most frequent words that are present in the input file compared to the bigrams data which is calculated.

## Approach: 
Read the data from an input file and apply Tokenization to split the data into words and apply bigrams so that combination of word pairs is formed and find the maximum frequency of the pair and comparing the words that are present in the input file and occur most frequently.

## Parameters: 
Data is an input file which contains any information or anything.

## Conclusion:
 Applied the above approach and formed the summary of the data present in a file.

## Screenshots:
### Code:

![code](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/Program%203%20Code.PNG)

### Output:

![ot](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/Program%203%20Output.PNG)



# K Nearest Neighbor Algorithm implementation:
## Introduction: 
When an unseen instance of data is seen K nearest Neighbor Algorithm will search through the training data set for the k-most similar instances and find the accurate class for the data instance.

## Objectives:
 Plot the graph and find the accuracy using K Nearest Algorithm and find the accuracy difference when K value is changed.

## Approach: 
Got the data from the sklearn datasets and fit the data into KNeighbor Classifier and find the predicted value by changing the K value and find the difference.

## Parameters: 
Data is taken form the sklearn datasets.

## Conclusion: 
Accuracy will change when the K value is changed and the plotted graph.

## Screenshots:

## code:

![](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/K%20Neighbor%20code.PNG)

### Output when K range is between 1 and 5:

![](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/K%205%20output.PNG)

![](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/K%205%20Graph.PNG)

 ### Output when K range is between 1 and 50:

![](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/K%2050%20Output.PNG)

![](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/K%2050%20Graph.PNG)

 ### Output when K range is between 1 and 100: 
 
![](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/K%20100%20Output.PNG)

https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/K%20100%20Graph.PNG


### Source Code:

[Source code](https://github.com/SireeshaPandala/Python/tree/master/Lab%202)

 ### Youtube Video : 
https://youtu.be/L7jOWopqNtQ
