
- We going to do another example with the previous code.
- Let's start by adding a few more libraries
- Click on the kernel and restart and clean the outputs.

- Let´s import all the libraries which we need for the section of the demo.

```
import pandas as pd
from sklearn.linear_model import LogisticRegression
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import accuracy_score
```

- Numpy is used for numerical computations and provides arrays and mathematical functions.
- We have imported train_test_split for sklearn.selection_model. This function is used to split the data setting to training and testing sets.
- We have imported the StandardScaler class for the sklearn.preprocessing model. This class is used to standarize the features by scalling them to hace a mean of and standard deviation of 1.

- Whe've imported accuracy_score function from sklearn.metrics model. This function is used to calculate tha accuracy of the model predictions.
- **So let´s see what these libraries are axactly doing.**

# Standarization in Machine Learning 

- Let's take the case of standarization
- Standarization is the process of transforming data, so that it has mean of 0 and a standard deviation of 1.
- It's important in ML because that insures all the features and variables in the same scale, preventing some features from dominating and learning process to the largest magnitude.

- For example, let's see the building of a machine learning model to predict house prices and you have two features, square footage / pies cuadrados and number of bedrooms.
- The square footage values let's say it ranges from 1,000 to 5,000 square feet, while the number of bedrooms ranges from 1 to 6.

- **In the case you don't standarize this features, the model might get more weight to a square footage because it has larger values.**
- And this could result in an inaccurate model as the number of bedrooms, might also be a significant predictor.

- So the standarization scales both those / escala ambas features to have comparable means and standard deviation and hance / riesgo, allowing the model to treat equally.

Model learns the differences between the labels turned in this step.

![[Pasted image 20250813081129.png]]

- Basically, let's see how a model is performed in the unseen data, once it has learn the patterns from the training data.

![[Pasted image 20250813082058.png]]

- The accuracy_score function provides the accuracy as a metric
- A higher accuracy score means your model is better.
- The 1.0 means your model is 100% accurate

- This is the code of example for a new data prediction using numpy

```
new_data = np.array([
                    [5.1, 3.5, 1.4, 0.2],
                    [6.3, 2.9, 5.6, 1.0],
                    [4.9, 3.0, 1.4, 0.2]
                    ])
```

- Let's again start with standarize new data samples 

We standarize the new data in the same way we did for the training on the testing data

```
new_data_scales = scaler.transform(new_data)
```

- Let´s make predictions

We use the train models to make predictions of the standarize new data points 

```
# Make predictions
predictions = model.predict(new_data_scaled)
```

- The model will now predict the species of the iris flowers, based on his attributes 

I will display the predicted classes based on the sample new data 

![[Pasted image 20250813083958.png]]










