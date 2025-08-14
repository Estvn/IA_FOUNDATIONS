
- In this lesson, our focus will be on linear regression.

# Supervised Learning

- Is a machine learning model that learns from labeled data.
- **The model learns the mapping between the input and the output.**
- Let us talk about some typical applications that use a supervised learning model.

- As a house price predictor model, we input house size in square feet and model predicts the price of a house.

- Supose we need to develop a machine learning model for detecting cancer, the input to the model would be the person's medical details. The output would be whether the tumor is malignant or not.

- If a machine learning model is developed for sentiment analysis. 
- The input to the models would be the customer/cliente reviews for products.
- The output would be positive, negative, or neural sentiment labels.

- If a machine learning models is built for stock price prediction
- The inputs would be the opening price, closing price, and volume traded.
- The output would be the price of the stock.

- Now, let us explore an example to see how the supervised training works.

## Example of How Supervised Learning Works

- In supervised learning, the mapping between the input and output is a fundamental concept.

- It involves/implica teaching a model to learn the relationship between input data and output or target values.
- Supervised learning is similar to a teacher teachind student.

- The model is trained with the past outcomes, and it learns the relationship or mapping between the input and output.

> [!NOTE]
 In supervised machine learning model, the outputs can be categorical or continuous.

 - **When the output is continuous, we use regression.**
 - **And, when the output is categorical, we use classification**

- We will discuss regression and how it is used to predict the housing prices given, the house size in square feet as input.

# Linear Regression 
# House Price Prediction 

- In this scenario, we want to predict the price of a house based on a single feature, which is the size of the house in square feet.

- The table shows the data of house size in square feet and price in dollars
- The price of the house is dependent in the size of the house

![[Pasted image 20250811165039.png]]

- The price is a dependent feature, and house size is an independent feature.
- The independent and dependent features are also called input and output.

- The independent feature is the house size, and the output label is price.
- The single row entry of input and output is a single training example or a tuple.
- This table is the training data set, which will be used for building a machine larning model.

- The input and output is plottet/diagramado in a scatter/dispersión plot/diagrama and this visualization helps in understanding the relationship between them.

- The graph shows that, when the size of the house increases, the price also increases.
- if we fit a straight line that passes through these points, we can use this line for predicting the price of a house given its size.

## Fitting/Ajustando the Line

- See, for example, we want to find the prices of a property with size is eleven hundred (1100).
- We can just find out the corresponding value from a scatter plot if we know the line passing through the points

![[Pasted image 20250811171019.png]]

+ Here, the relationship between house size and price is represented as a line.
- The slope/pendiente and the bias/sesgo of a line allows us to position the line to accomodate most of the data points.

- By changing the bias, we can move the line up and down, and by changing the slope/pendiente, the line can be tilted/inclinado upwards/hacia arriba or downwards/hacia abajo.
- We arrive al the best fitting/ajuste line by adjusting slope/pendiente and bias/sesgo iteratively.

f<sub>w,</sub><sub>b</sub> = wX + b
w = y<sub>2</sub> - y<sub>1</sub> / x<sub>2</sub> - x<sub>1</sub>

- The equation for this function is given by f<sub>w,</sub><sub>b</sub> = wX + b
- Where W the slope/pendiente of the line, and b is the y-intercept.

- The slope/pendiente in this case is the rate/calificación of change of house price with respect ti the house size.
- The slope/pendiente in this case is the rate of change of house price with respect.

## Minimizing Loss

- Loss is a number indicating how far the predicted value is from the actual value.

- Machine learning algorithm linear regression in this case adjust the positioning of the line by changing the value of the weight and bias.

- This is done so that the difference between the actual and the predicted value is reduced.
- The differenfe between the predicted and actual value is called as error.

 - Squared error is the squared difference between the predicted point and the actual data point, which needs to be minimized during training 

> [!NOTA]
> - Loss is the penalty for a bad prediction.
> - If the model's prediction is perfect, the loss is zero
> - Otherwise/por otro lado, the loss is high

- One of the ways to calculare loss is to take a difference between predicted an actual value and square it/cuadrarlo.

- The algorithm iteratively adjust the weights and bias to minimize the square loss.
- **Once we arrive at the optimal value of the weight and bias, the model can be used for prediction.**

# Summarize

- To summarize, we train a regression model by giving input and output value pairs, which we call as data set.
- The algorithm learns a function f, which is the mapping function.
- This represents a trained model.

- This function is used for prediction, if we give house size as input to the trained model, the learned function can predict a house price.

![[Pasted image 20250811195556.png]]




























































































