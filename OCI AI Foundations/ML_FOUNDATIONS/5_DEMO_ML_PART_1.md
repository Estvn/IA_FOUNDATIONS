
- Before we implement a machine learning use case, let´s revisit a typical machine learning process, which involves loading of the data, preprocessing the data, training a model, evaluating the model and making predictions

**Typical ML process:**

1. **Loading the data**
2. **Preprocessing the data**
3. **Training a model**
4. **Evaluating a model** 
5. **Making predictions**

# Explaining the Example Using a Logistic Regression Function of the Supervised Learning of Classification

- The code which we'll write will to demostrate a simple ML workflow using **logistic regression**, which is a **classifier.**

- In ML, a classifier is a type of algorithm or model, that is used for taks of classification.
- Classification is a supervised learning problem, where the goal is to assign a category or label to given input based on its features.

- Again, the primary purpose of the classifier is to learn patterns and relationships of the training data, so they can make predictions or decisions about the category or label of new unseen data points.

- Our code will load the data, will prepare it for training or train the model, and we make prediction and print the results.
- Example which will to be using, it´s a very foundational example on how ML model is built and used for classification tasks.

# Making the Example

- We will start with a importing some Python ML libraries, which will we need to run code

```
import pandas as pd
from sklearn.linear_model import LogisticRegression
```

- Pandas is used for data and emulation, and provides data structures like data frames and series for handle data efficiently.
- The second line imports the LogisticRegression class from sklearn or square library

- The sklearn is a popular machine learning library that provides two offer data processing, model training and evaluation.
- If you run this out, you might not be able to successfully import these libraries, and these are not part of your Kernel.

## Loading the dataset

- **Next, we will load the dataset**
- We load the dataset and display with few rows. 

```
# Loading the dataset and displaying the first few rows
iris_data = pd.read_csv('iris.csv')
iris_data.head()
```

- we use Pandas to read theh CSV file 
- Store in the dataframe called iris_data (unserscore / pleca baja)
- This lines loads the data set into memory and making it available for analysis.
- This data set contain information about different species about flowers.

![[Pasted image 20250812154553.png]]

- Shows the first five rows
- The head method is used to inspect the dataset and get a quick overview of it's content.
- This is a very usefull method to understand the structure of the data.

## Slip the columns in different variables

- **The next step we will split the data into features x and label y.
- The features denoted as x contains the attributes of the iris flowers
- The y label to know the species of the iris, while the labels denoted as Y represents the species of the iris. 
- We also got rid/deshacernos of the ID, this column which is not usefull attribute for the flowers, it's just a number in all the rows.

```
x = iris_data.drop[columns=['Id, 'Species']]
y = iris_data['Species']
x.head()
```

- In the X variable we'll create a new dataframe, dropping the id and Species column from iris underscore/subrayado data.
- In the Y variable line we're going to create the series that contains the species colums from the iris underscore/subrayado data dataframe. **This represents the target variable of the labels.**

![[Pasted image 20250812163359.png]]

## Create the Machine Learning Model

```
# Create a ml model
model = LogisticRegression()
```

- Create a class that is LogisticRegression(), this is a classifier.
- In this Demo, we will initialize as model equals LogisticRegression using the logistic regression imported.

- This line initialize as a model with default settings.
- **Next come the training part.**

## Training the Model

```
# Train the model
model.fit(x.values, y)
```

- In this step we will train a model
- The fit method is called to train a Logistic Regression Model on features X in the corresponding labels 
- Y this step involves learning and relationships between the features and the target variable.

- **Once runned the code, the model was trained**.
- **Next come the prediction.**

## Making the Predictions

- Let's make the prediction of a few data points.
- You can see the data points in the next code

```
# Predict using the trained model
predictions = model.predict([[4.6, 3.5, 1.5, 0.2]])
```

- This points corresponds at a row of the iris data set.
- Now, let´s print the predict on the console 

![[Pasted image 20250812173153.png]]

# Summarize

- In this demo, we load a dataset
- putting in the features and labels 
- Create a machine learning model 
- Train the model, and using to make and print predictions on the console.
- 






































































































