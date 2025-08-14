
- We'll discuss how classification works

# Types of Supervised Learning

- In supervised machine learning model, **the output can be either categorical or continous**.

- When the output is **continuous**, we use the **regression** to predics a numeric output.
- And when the output is **categorical**, we use **classification** to predict a category or a label.

Regresssion

- We have seen **regression** earlier while building a house price predictor.

Classification

- On the other hand, **classification** is a supervised learning problem, where the goal is to assign a category or label to the outcome.

Classification Types 

- If the classifier predicts wheter an email is a spam or not, then it is an example of a **binary classification**.
- If we set up a model for sentiment prediction, where a classifier can identify the positive, negative and neutral sentiments in a given text, it is a **multi-class classifier**.

![[Pasted image 20250810200350.png]]

# Classification

- A supervised ML technique use to categorize or assign data points into predefined classes bases on their features or attributes.

- Classifier is trained on a labeled data set
- Spam classifier for emails is an example of classification. The outcome in this came would be binary that is, if an email is spam or not.

## Logistic Regression

- Let's see one simple machine learning algorithm that's used for classification, the logistic regression.

> [!NOTE]
 Logistic regression helps in predictig something is True or False instead of predicting something continuous such as the house prices.

- Let's discuss a simple model if pass or fail among a set of students given the hours of study

Example of Logistic Regression

- The input feature here is the hours of study, which is the independent variable and the output is binary that is pass or fail in this case.
- Depending on the hours of study, the student belongs to either pass class where he hass passed the test or a failed class if he has failed the test.

![[Pasted image 20250810201853.png]]

- Instead of fitting/encajar a straight line to the data, Logistic Regressioon fits a S-shaped curve to the data.

> [!NOTE] Sigmoid function
>  **Unlike linear regression, which used a straight line to fit the data, logistic regression uses an S-shaped curve called the sigmoid function to fit the data.**

- The sigmoid function takes any real valued number, and squashes/aplasta it into a range between 0 and 1.
- This property is essential for interpreting the output as a probability.

- In this case, we input hours of study to the sigmoid function, and we get corresponding probability of passing the test.
- Based on this probability, we can decide if its a pass or fail decision.

- Output from the sigmoid function is to be compared with a threshold/límite value of 0.5
- If output is more than 0.5, it would be classified as a pass.
- If less than 0.5 it will be classified as a fail.

- For example, a student who studies for six hours and having 80% probability to pass in the test is classified as "pass".
- A student who studies for four hours and have a 20% probability to pass the test is classified as "failed".

![[Pasted image 20250810204521.png]]

# Demo: Iris Dataset

- In the upcoming/próximo demo we use iris dataset.
- This is a Standard machine learning data set having 150 instances of three types of iris flowers.
- The flowers are cararaterized according to four attributes 

- Because there are three classes to be categorized on the bases of the input features, this is a case of multi-class classification.
- Logistic regression will be used to classify flowers in the upcoming demo.

- We hace four features and a output label with three values representing the three classes.

# Functions Used for Binary and Multiple Answers of the classification

- Sigmoide function is used for binary classification
- Softmax function is used got multi-class classification








































