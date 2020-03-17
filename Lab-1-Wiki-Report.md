# Report for Lab Assignment 1
## Class ID - 24


## I. Introduction

The Module-1 of CS5590 class provides the introduction to core data structures of the Python programming language. Focused was to explore and to use the python built-in data structure such as lists, dictionary, tuples, web scraping, Object Oriented Concepts and Scientific packages in Python. We also learned different Machine Algorithms  and techniques such as Linear Regression, Logistic Regression, K-Mean Clustering, NLTK and different Classifications and learn data exploratory techniques. I used the learnt concept from Module-1 and developed the solutions for given problem in Lab-1


## II. Objectives

1. Given a collection of integers that might contain duplicates, nums, return all possible subsets. Do not include null subset.

2. Concatenate two dictionaries and sort the concatenated dictionary by value.

3. Create a python program for Airline Booking Reservation System.

4. Go to https://catalog.umkc.edu/course-offerings/graduate/comp-sci/ and fetch the course name and overview of course using BeautifulSoup package.

5. Perform exploratory data analysis on the data set and plot different patterns(like Handling null values, removing the features not correlated to the target class, encoding the categorical features, ...) and apply the three classification algorithms Naïve Bayes, SVM and KNN on the chosen data set and report which classifier gives better result.

6. Apply K-means on the dataset and visualize the clusters using matplotlib or seaborn. Report which K is the best using the elbow method and Evaluate with silhouette score or other scores relevant for unsupervised approaches (before applying clustering clean the data set with the EDA learned in the class).

7. Write a program in which take an Input file, use the simple approach below to summarize a text file, read the data from a file, tokenize the text into words and apply lemmatization technique on each word, find all the trigrams for the words, extract the top 10 of the most repeated trigrams based on their count, find all the sentences with the most repeated trigrams, extract those sentences and concatenate and print the concatenated result.

8. Create Multiple Regression by choosing a dataset of your choice. Evaluate the model using RMSE and R2 and report if you saw any improvement before and after the EDA.


## III. Tools/Software: 
* PyCharm
* Python3 Interpreter
* Anaconda


## IV. Datasets Used:

* Boston Housing: https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_boston.html
* Kaggle: https://www.kaggle.com/prasadperera/the-boston-housing-dataset


## IV. Problems

### Question 1: Given a collection of integers that might contain duplicates, nums, return all possible subsets. Do not include null subset.

![1](https://user-images.githubusercontent.com/55365082/76816254-c0462300-67cd-11ea-85f7-c45a6e0fe3de.png)

### Workflow/Approaches:

* Create a list to store the values made available
* Identify the number of elements the list shall contain from the user
* Obtain the individual elements made available by the user
* Evaluate each of the element provided by the user creating multiple lists with varying number of elements in each generating the following lists with no null values
- Lists containing only one unique element each
- Lists containing a combination of 2 elements from the input made available
- List containing a combination of ‘n’ (all 3) elements of the input

![2](https://user-images.githubusercontent.com/55365082/76816278-cb994e80-67cd-11ea-9846-902b6fcbb931.png)



### Question 2: Concatenate two dictionaries and sort the concatenated dictionary by value.

![2_1](https://user-images.githubusercontent.com/55365082/76816954-968dfb80-67cf-11ea-837e-aa3f52276002.png)

### Workflow/Approaches:

* Create 2 dictionaries containing unique set of values
* Merge the 2 dictionaries into one by appending the contents of the second dictionary into the first
* Sort the concatenated dictionary to display its items in an ascending order of its values

![2_2](https://user-images.githubusercontent.com/55365082/76816961-9b52af80-67cf-11ea-84a8-f7407c02d0d9.png)


### Question 3: Create a python program for Airline Booking Reservation System.
* We created the multiple super and sub-classes for Airline, Person, Flight, Passenger and Employee.
* Then we defined the variables and functions within each class and classify them as public or private.
* We created a main function that calls for the flight booking system which presents the pilot and passenger information as output.

![3_1](https://user-images.githubusercontent.com/55365082/76817061-dce35a80-67cf-11ea-8a1a-aaf86eb35aa0.png)
![3_2](https://user-images.githubusercontent.com/55365082/76817062-dd7bf100-67cf-11ea-9284-5b891947ded2.png)
![3_3](https://user-images.githubusercontent.com/55365082/76817063-de148780-67cf-11ea-9ad0-4119fcf6b002.png)
![3_4](https://user-images.githubusercontent.com/55365082/76817065-de148780-67cf-11ea-9c5e-d95af599dcfd.png)



### Question 4: Go to https://catalog.umkc.edu/course-offerings/graduate/comp-sci/ and fetch the course name and overview of course using BeautifulSoup package.

![4_1](https://user-images.githubusercontent.com/55365082/76817153-161bca80-67d0-11ea-9f95-2af3026c8b66.png)

### Workflow/Approaches:
* The goal is to extract the course name and the overview of its description from the catalog available online.
* Identify the URL of the course whose information needs to be extracted
* Import the appropriate library to parse the information from the website
* Apply the ‘findAll’ function to identify the information required
* Identify the title and description sections available from the information obtained to be displayed

![4_2](https://user-images.githubusercontent.com/55365082/76817155-16b46100-67d0-11ea-880b-04468696beec.png)

### Question 5: Perform exploratory data analysis on the data set and plot different patterns(like Handling null values, removing the features not correlated to the target class, encoding the categorical features, ...) and apply the three classification algorithms Naïve Bayes, SVM and KNN on the chosen data set and report which classifier gives better result?.

![5_1](https://user-images.githubusercontent.com/55365082/76817157-16b46100-67d0-11ea-85d3-8e154d95c7e6.png)
![5_2](https://user-images.githubusercontent.com/55365082/76817158-16b46100-67d0-11ea-879b-a9bf0dff5f97.png)
![5_3](https://user-images.githubusercontent.com/55365082/76817159-174cf780-67d0-11ea-86db-1a046ef9272a.png)
![5_4](https://user-images.githubusercontent.com/55365082/76817160-174cf780-67d0-11ea-837b-a4016a88382c.png)

### Workflow/Approaches:
* The process of achieving the above goals is as follows.
* Import the appropriate libraries as needed
* Identify the data set (Boston data set) to be used and read the same
* Evaluate the distribution of the data identifying the skewness associated with it
* Normalization of the distribution of the data spread considering it is highly skewed
* Identifying the features that are highly (positively) correlated to the target variable versus the ones that are negatively correlated
* Visualization of the median valuation of the homes identified using the pivotal features identified using a correlation factor having a value of greater than 0.5
* Identification of the null values within the data set and managing the same
* Identification of the feature predictors (x) and target (y) variables from the data set
* Splitting the data set into training and test sets for fitting the model and evaluating its accuracy
* Define the model to be used such as Gaussian Naïve Bayes/SVM/KNN
* Using the training data set, fit the appropriate model
* Using the test data set, evaluate the performance of the model fit based on the mean squared error computed for the same
* Evaluation of the error values across the 3 different methods and identifying the more efficient method having the lowest value of error 

![5_1](https://user-images.githubusercontent.com/55365082/76817225-4499a580-67d0-11ea-9fe3-728859797c2c.png)
![5_2](https://user-images.githubusercontent.com/55365082/76817223-44010f00-67d0-11ea-814b-5c560b22652d.png)
![5_3](https://user-images.githubusercontent.com/55365082/76817224-4499a580-67d0-11ea-9cb7-f5ad8ab9ba88.png)

![5_5](https://user-images.githubusercontent.com/55365082/76817161-174cf780-67d0-11ea-9151-38a7619f37a7.png)
![5_6](https://user-images.githubusercontent.com/55365082/76817162-174cf780-67d0-11ea-9426-7dd683c3ef22.png)


### Question 6: Apply K-means on the dataset and visualize the clusters using matplotlib or seaborn. Report which K is the best using the elbow method and Evaluate with silhouette score or other scores relevant for unsupervised approaches (before applying clustering clean the data set with the EDA learned in the class)?

![6_1](https://user-images.githubusercontent.com/55365082/76817345-94786c80-67d0-11ea-8d45-a44b4f8e24ec.png)
![6_2](https://user-images.githubusercontent.com/55365082/76817347-95110300-67d0-11ea-944d-2d75d539e105.png)
![6_3](https://user-images.githubusercontent.com/55365082/76817349-95110300-67d0-11ea-93b5-9e365b80b140.png)
![6_4](https://user-images.githubusercontent.com/55365082/76817350-95a99980-67d0-11ea-8e64-59a1208156fd.png)

### Workflow/Approaches:
* Import the appropriate libraries as needed
* Identify the data set (Boston housing data set) to be used and read the same
* Identification of the feature predictors (x) and target (y) variables from the data set
* Identification of the features that are highly (positively) correlated to the target variable versus the ones that are negatively correlated
* Identification of the null values within the data set and managing the same
* Identification and visualization of the clusters to be formed or generated from the given data set
* Identification of the optimum number of clusters to be generated from the data set using the Elbow point method
* Processing of the data to standardize (normalize) its distribution
* Defining the number of clusters along the K-Means method to be used
* Evaluate the performance of the cluster analysis using the feature predictors
* Update the number of clusters to be generated and identify the score obtained correspondingly
* Evaluate the scores obtained across different number of clusters and identify the optimal clusters maximizing the performance using K-Means clustering

![6_1](https://user-images.githubusercontent.com/55365082/76817384-a78b3c80-67d0-11ea-8a50-5179f8152c63.png)
![6_2](https://user-images.githubusercontent.com/55365082/76817386-a78b3c80-67d0-11ea-999e-274f76a32223.png)
![6_3](https://user-images.githubusercontent.com/55365082/76817387-a823d300-67d0-11ea-9ee6-f6763f9aff1c.png)
![6_4](https://user-images.githubusercontent.com/55365082/76817389-a823d300-67d0-11ea-9fd3-234b0aa5bb01.png)
![6_5](https://user-images.githubusercontent.com/55365082/76817391-a823d300-67d0-11ea-8dbf-fc26d6dc0b44.png)

![6_5](https://user-images.githubusercontent.com/55365082/76817351-95a99980-67d0-11ea-80ed-43dfc5b553b3.png)
![6_6](https://user-images.githubusercontent.com/55365082/76817353-95a99980-67d0-11ea-9d4a-513b82849b5c.png)



### Question 7: Write a program in which take an Input file, use the simple approach below to summarize a text file, read the data from a file, tokenize the text into words and apply lemmatization technique on each word, find all the trigrams for the words, extract the top 10 of the most repeated trigrams based on their count, find all the sentences with the most repeated trigrams, extract those sentences and concatenate and print the concatenated result?

![7_1](https://user-images.githubusercontent.com/55365082/76817466-e3be9d00-67d0-11ea-9fae-be7ba6b70178.png)

![7_2](https://user-images.githubusercontent.com/55365082/76817458-e1f4d980-67d0-11ea-89be-a80bc5a7e699.png)

### Workflow/Approaches:
* The primary objective is to summarize text data made available as a text file. The process of text summarization involved the following steps.
* Identify and read the input data available in the form of a text file
* Perform tokenization on the text data resulting in the splitting of the entire data into individual words (terms)
* Perform lemmatization on the tokens identified to derive the root word of each of the tokens identified
* Identify the list of trigrams (3 consecutive words) present within the data 
* Evaluate the trigrams resulting in the identification of the top 10 trigrams that have appeared most frequently
* Evaluate the input data to identify the sentences containing the top 10 trigrams 
* Extract the sentences identified containing the most frequented tri-grams
* Concatenate the sentences identified and display the result obtained

![7_3](https://user-images.githubusercontent.com/55365082/76817460-e28d7000-67d0-11ea-91cb-69ae2c529593.png)
![7_4](https://user-images.githubusercontent.com/55365082/76817461-e28d7000-67d0-11ea-996c-37cfcb3d9a02.png)
![7_5](https://user-images.githubusercontent.com/55365082/76817462-e3260680-67d0-11ea-91fa-f19dd9658782.png)
![7_6](https://user-images.githubusercontent.com/55365082/76817463-e3260680-67d0-11ea-9762-88a938a4f9ea.png)
![7_7](https://user-images.githubusercontent.com/55365082/76817465-e3260680-67d0-11ea-9781-53308915ae2f.png)




### Question 8: Create Multiple Regression by choosing a dataset of your choice. Evaluate the model using RMSE and R2 and report if you saw any improvement before and after the EDA?

![8_1](https://user-images.githubusercontent.com/55365082/76817509-094ba680-67d1-11ea-9182-3985d32e256b.png)
![8_2](https://user-images.githubusercontent.com/55365082/76817511-09e43d00-67d1-11ea-828e-7e180520a7c6.png)

### Workflow/Approaches:

* The primary objective is to perform multiple regression on a data set of our choice and evaluate its performance.
* Import the appropriate libraries as needed
* Identify the data set (Boston data set) to be used and read the same
* Identification of the feature predictors (x) and target (y) variables from the data set
* Splitting the data set into training and test sets for fitting the model and evaluating its accuracy
* Define the regression model to be used
* Using the training data set, fit the appropriate model
* Using the test data set, evaluate the performance of the model fit based on the mean squared error computed for the same
* Now, identify the null values present within the data set and handle the same using the mean value of the feature associated to
* Using the training data set, fit the appropriate model on the revised data set with the handling of the null values
* Using the test data set, evaluate the performance of the model fit based on the mean squared error computed for the same
* Evaluate the performance of the model with and without the nulls values processed within the data set


![8_3](https://user-images.githubusercontent.com/55365082/76817512-09e43d00-67d1-11ea-82fe-52ba266b83d9.png)
![8_4](https://user-images.githubusercontent.com/55365082/76817513-0a7cd380-67d1-11ea-8ae5-fcc0467fa9a8.png)



