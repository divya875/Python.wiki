# Python Lab WiKi
### Task 1:
 In this task the set of the integers are given as user input we need print all the possible subsets of which can have duplicates but don’t include the null subset.
Workflow:
Giving the sample array as [ ] 
Taking the input from the user 
looping for the getting the values to the array
Declaring the empty list 
using for loop for the range of 2 power m
Parameters:
The no of the elements, the elements and their subsets 
Evaluation:
Conclusion:
Input: [1,2,2]
Output: [ [1], [2], [1,2], [2,2], [1,2,2] ]
### Task-2
2)	Concatenate two dictionaries and sort the concatenated dictionary by value. 
### Task-3
### Question-4:
Go to https://catalog.umkc.edu/course-offerings/graduate/comp-sci/and fetch the course name and overview of course. Hint: Use BeautifulSoup package. 
Solution: 
The data in the given link looks something like this:

 


In order to fetch the course name and overview of the course, the console says under which tag and class-name do they fall into.
 


 

 This would be sufficient for beautifulSoup to do its job. The printing of each course work and the overview of the course can be done by running a loop on the whole set of data and storing it in an output file. In my case it is “hello.txt”.
 

### Question-5:
Pick any dataset from the dataset sheet in the class sheet or online which includes both numeric and non-numeric features a.  Perform  exploratory  data  analysis  on  the  data  set  and plot  different patterns(like Handling null values, removing the features not correlated to the target class, encoding the categorical features, ...) b. Apply the three classification algorithms Naïve Bayes, SVM and KNN on the chosen data set and report which classifier gives better result.
Solution:
The dataset which we’ve taken in order to solve this problem is from “Kaggle-an open source of datasets for machine learning”. We have taken the titanic survival dataset wherein it has various fields which contain numeric values (age, passenger id, pclass, etc.) as well as the non-numeric (sex, name, etc.). 
 

Here, in order to find out the relationship of survived column with respect to all the related columns, we have followed certain steps:
•	Firstly, using pandas data-frame, we started reading our dataset
•	Then, we started filling out our null values using fillna which is used to fill out all the fields which are in NA with the mean value of that column
•	Moving on, we have dropped out the fields that would not be correlated with our end results
•	Using the getdummies function we converted the numeric values to non-numeric, example, the column of sex.
•	By doing so, we split our data into 70% train and 30% test datasets and took the x and y values accordingly
•	Now, using the three classification algorithms, mentioned - Naïve Bayes, SVM and KNN on the dataset, found out the value in the Naïve Bayes is more accurate than the other two algorithms
•	Screenshots attached below:
### Task -6### 
     

### Question-7:
Write a program in which take an Input file, use the simple approach below to summarize a text file: Link to input file: https://umkc.app.box.com/s/7by0f4540cdbdp3pm60h5fxxffefsvrw. 
a. Read the data from a file.
b. Tokenize the text into words and apply lemmatization technique on each word.
c. Find all the trigrams for the words.
d. Extract the top 10 of the most repeated trigrams based on their count.
e. Go through the text in the file.
f. Find all the sentences with the most repeated trigrams.
g. Extract those sentences and concatenate.
h. Print the concatenated result.

Solution:

a.	We have downloaded the content from the mentioned link and stored it in a file called nlp_input.txt which is being used in our program. The reading of the file is done
b.	Now, after the input file is read, it is decoded since it is read in the binary format and thereby, tokenization and lemmatization are applied on it using nltk library.
Word tokenization- Word tokenization is the process of dividing each individual portion in the given text data with the help of space
Sentence tokenization- Word tokenization is the process of dividing each individual portion in the given text data with the help of punctuation(.)
Lemmatization is the process of converting all the verb forms into its base form with the predefined knowledge in the system.( example- swimming becomes swim, eating, ate, eaten becomes eat)
c.	All the trigrams i.e. the three consecutive words in the same order are printed. It is used to find how each word correlates to the other word since they are stored in a sequential order.
d.	The top ten values are found out by looking into the dictionaries we stored while solving c. and thereby getting the count of each trigram and thereby finding out the largest 10 repeated trigrams
e.	We have found out the sentences using sentence tokenization 
f.	And the most repeating trigrams in the sentences using the same procedure that we followed in d.
g.	We have extracted those sentences
h.	And concatenated the result using a loop
Screenshots attached below:
i.	     






