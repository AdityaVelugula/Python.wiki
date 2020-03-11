# Python/DL Programming

## Team 5
* Chakradhar Chinnam     - 03
* Venkata Sivaram Pabolu - 17
* Aditya Velugula        - 28

**Github**: https://github.com/AdityaVelugula/Python/tree/master/LAB1       
**Video Link**:https://www.youtube.com/watch?v=3t7t1RJse0k
## INTRODUCTION
In this report we will apply some basic concepts of Python and machine learning algorithms to solve some problems.

## OBJECTIVE

Our goal is to utilize a few ideas of Python, for example, Dictionaries, Lists, Tuple, OOP's idea, web rejecting and so on to tackle a portion of the issues. Additionally we will apply AI ideas, for example, arrangement, relapse, bunching and so on .and will draw helpful bits of knowledge from information. Utilizing above given ideas in Python and profound learning we will fathom given assignments:

1. Given a collection of integers that might contain duplicates, nums, return all possible subsets. Do not include null subset.Example:Input: [1,2,2]
               Output: [ [1], [2], [1,2], [2,2], [1,2,2] ]
2. Concatenate two dictionaries and sort the concatenated dictionary by value.
3.	Write a python program to create following management systems:
    * Airline Booking Reservation System
    * Library Management System
4.	Use Beautiful Soap to find comparison of the clustering algorithms from web page (https://scikit-learn.org/stable/modules/clustering.html#clustering)
5.	Perform three classification algorithms Naïve Bayes, SVM and KNN on any dataset.
6.	Apply K-means on the dataset and report which K is the best using the elbow method.
7.	Write a program in which take an Input file, use the simple approach to summarize a text file, read the data, tokenize the text into words and apply lemmatization technique on each word, find all the trigrams for the words, extract the top 10 of the most repeated trigrams based on their count, find all the sentences with the most repeated trigrams, extract those sentences and concatenate and print the concatenated result.
8.	Create Multiple Regression by choosing a dataset of your choice. Evaluate the model using RMSE and R2.

## TASKS

### 1.Collection of integers that might contain duplicates,nums,return all possible subsets.
Example: Input: [1,2,2]Output: [ [1], [2], [1,2], [2,2], [1,2,2] ]
* Dynamic data – Input the string 
* Use 'findLongestSubstring' function.
* This checks the length of string.
* Perform the checks with all the subsequent words and display the final output
       (If there is a repetitive word, add it to the list). 

### Input snapshot
![Task Input Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/1inpt.png)
### Output snapshot
![Task Output Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/1opt.png)

### 2. Two dictionaries needs to be concatenated and sort the concatenated dictionary. 
* The data is directly given in the code. 
* Dictionaries come into picture here. 
* Store the values into a dictionary 
* Concatenate and display the output.

### Input snapshot
![Task Input Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/2inpt.png)
### Output snapshot
![Task Output Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/2opt.png)

### 3.Write a python program to create following management systems
### Airline Booking Reservation System
* Created following classes: flight, employee, passenger, baggage, fare and ticket.
* Passenger class will take input from user through console.
* Baggage class will act as the parent class for Fare class to calculate cost of ticket.
* Cost is fixed if purchasing at counter and varies if buying it online using random function.
* Using multiple inheritance concept ticket class will inherit properties of both Passenger and Fare class will calculate final cost for passenger's ticket.

### Input Snapshot
![Task Input Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/3inpt.png)
![Task Input Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/3inpt2.png)
### Output Snapshot
![Task Output Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/3opt.png)

### Library Management System

* Created various classes for Student, Library, Faculty.
* Initialised and validated the user information. 
* Post validation, display the options to redirect the functionality of the library.

### Input Snapshot
![Task Input Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/3input1.png)
![Task Input Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/3input2.png)
![Task Input Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/3input3.png)
### Output snapshot
![Task Output Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/3output.png)

### 4. Using Beautiful Soap, find  the comparison of the clustering algorithms (https://scikit-learn.org/stable/modules/clustering.html#clustering)

* Retrieve the html from the link: https://scikit-learn.org/stable/modules/clustering.html#clustering
* Imported all the libraries. 
* Using the 'table' tag, retrieve all the table info 
* Using 'thead' tag , retrive all the headings 
* Finally, save the output in the .csv file.

### Input Snapshot
![Task Input Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/4inpt.png)
### Output snapshot
![Task Output Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/4opt.png)
![Task Output Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/4opt2.png)
![Task Output Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/4opt3.png)
![Task Output Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/4opt4.png)

### 5.Classification algorithms Naïve Bayes, SVM and KNN on any dataset.

* In order to predict the income that exceeds $50K/yr ,we have taken the adult dataset (https://archive.ics.uci.edu/ml/datasets/Adult.) 
* Retrieved the variables (training features)
* Ensured to handle the missing values. In the dataset we found 0 missing values.
* The data is divided into Test and Training data.
* Trained the model by applying three classification methods ('Naive Bayes', SVM and KNN) and find the score by passing the test data to trained model
* KNN .74 is the KNN score.
* 1 is the SVM score.
* .76 is the Naïve bayes score.

### Input Snapshot
![Task Input Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/5inpt.png)
![Task Input Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/5inpt2.png)
![Task Input Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/5inpt3.png)
### Output snapshot
![Task Output Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/5opt.png)

### 6.Using the elbow method, report the best K after applying K-means on the dataset

* Inorder to find the quality wines, taken the winequality_white dataset: https://www.kaggle.com/maitree/wine-quality-selection#winequality-white.csv
* Ensured to handle the null values. 
* Identify the most connected highlights
* Data is processed.
* The number of clusters in the data set are 2 (used the elbow method)

### Input Snapshot
![Task Input Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/6inpt.png)
### Output snapshot
![Task Output Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/6opt.png)

### 7.Tokenization, lemmatization of the words

### Course of Action
* The text record is read as input.
* Using the tokenize() method ,the text is divided into tokens and saved it in .txt file.
* Using the wordnetlemmatizer() function from natural language processing toolkit to split the words according to parts of speech and stored it in lemmatize txt file.
* Performed trigram and split the sentences to the groups of 3 words and put away it in trigram text file.
* Checked the frequency of trigrams and counted the occurrence, based on count we fetched the top 10 most repeated trigram.
* We took the most repeated trigram and found its occurrence in each sentence by iterating through the sentence and Concatenated the outcome and showed it

### Input Snapshot
![Task Input Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/7inpt.png)
![Task Input Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/7inpt2.png)
### Output snapshot
### Input Text
![Task Output Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/7opt.png)
### Tokenize Text
![Task Output Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/7opt2.png)
### Trigram Text
![Task Output Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/7opt3.png)
### Top 10 Trigrams
![Task Output Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/7opt4.png)
### Concatenated Strings
![Task Output Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/7opt5.png)

### 8.Create Multiple Regression by choosing a dataset of your choice. Evaluate the model using RMSE and R2

### Course of Action
* Heart dataset from Kaggle is taken as an input file.
* Ensured to Handle the null values.
* Be sure to remove the Missing values, So that you can get most relevant features.
* The data information is preprocessed.
* Now calculate the RMSE and R^2  scores on the preprocessed data

### Input Snapshot
![Task Input Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/8inpt.png)
![Task Input Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/8inpt2.png)
### Output snapshot
![Task Output Code](https://github.com/AdityaVelugula/Python/blob/master/LAB1/ScreenShots/8opt.png)

## CONCLUSION

We figured out how to apply profound learning ideas and calculations to draw lovely experiences from information and anticipate the yield. By playing out all the assignments we got hands on understanding on Python and Machine learning ideas.

## Video

