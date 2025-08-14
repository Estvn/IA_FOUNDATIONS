
- In this lesson we will learn about unsupervised machine learning 

# What is Unsupervised Learning?

- Unupervised machine learning is a type of learning where there aren't labeled outputs.
- The algorithm learns the patterns an relationships in the data and groups similar data items.

- In unsupervised machine learning the patterns in the data are explored explicitly without begin told what to look for.
- For example, if you give a set of different colores LEGO pieces to a child and ask to it, it may the LEGO pieces based on any patterns they observe.

- It could be bases on same color or same size or same type.
- Similarly, in unsupervides learning we group unlabeled data sets.

- One more example could be, say, imagine, you have a basket with various fruits, say, apples, bananas and oranges, and your task is to group these fruits based on their similarities.
- You observe that some fruits are round and red, while other are elongated/alargados and yellow.

- Without being told explicitly, you decice to group the round and red fruits together as one cluster and elongated/alargados and yellow fruits is another cluster.
- **You have just performed/realizar an unsupervised learning task**

# Clustering 

- Clustering is a method of grouping data items based in similarites.
- Within a cluster, the data items/artículos are more similar than the items outside the cluster.
- If some data items do not fall/cae within a cluster, these data items are **deemed**/considerado as outlier/parte aislada points.

- For example, grapes do have different shape/forma, size and colors of apple, pears, and strawberry, and **hence**/por lo tanto could be an **outlier**/parte aislada.

- Having seen what clustering is, let us explore some of its important use cases.

## Use Case 1

- The first use case of unsupervised machine learning is market segmentation
- In market segmentation, one example is providing the purchasing details of an online shop to a clustering algorithm.
- Based on the items purchased and purchasing behavior.

Action

- Input is purchasing details
- Identify similar customers based on purchasing **behavior**/comportamiento

- The clustering algorithm can identify customers based on the similarity between the products purchased.

- For example, customers with a particular age group who buy protein diet products can be shown in advertisement/anunciado of sport-related products.

## Use Case 2

- The secoond use case is on oulier/parte aislada analysis.
- On typical example for outlier analysis is to provide credit card purchase data for clustering.
- Fraudulent transactions can be detected by a bank by using outliers/partes aisladas

- In some transaction amounts are too high or recurring, ir signifies an outlier.

## Use Case 3

- The third use case is recommendation systems
- An example for recommendation systems is to provide users movie viewing history as input to clustering algorithm

- It cluster users bases on the type or rating of movies they have matched.
- The output helps to provide personalized movie recommendation to users, for example, Netflix.
- The same applies for music recommendations also.

> [!NOTE]
> - **Let's explore the steps involved in unsupervised machine learning.**
> - Before that, we need to understand the concept of similarity.

# Similarity

- Similarity is how close two data points are to each other and is a value between 0 and 1.

- Similarity between objects decide which cluster thet will fall into, and hence/por lo tanto important for clustering.

-  Now supose from a basket of fruits we need to identify similar fruits, we can do it, say, based on color.
- Then apple and cherry are similar to each other based on color.
- More the similarity between objects the closer is the value to 1.
- So for apple and cherry, in this case, similarity would have a value closer to 1.

- There are various types of similarity measures/medidad used in clustering.
- **Let's look at the steps involved in supervised learning, and let´s see how similary metrics are used.**

# Unsupervised Workflow 

- Just like supervised learning, unsupervised learning also follows a workflow to cluster.
- The data, for example, the fruits data, the following steps are followed 

Workflow:

1. **While preparing the data**, the basic preprocessing steps like removing missing values, normalizing the data and feature scaling are performed.

2. **The choice on which similarity/semejanza metrics** to use depends in the nature of the data, and the specific clustering algorithm being used.
- Some common similarity metrics which are frequently used are:
	- Eucledian distance metric
	- Manhattan distance metric
	- cosine similarity
	- Jaccard similarity metrics

3. **Run the clustering algorithm**, clustering algorithms use similarity metrics to cluster the data
- The different types of clustering algorithms are:
	- partition-based
	- hierarchical-based
	- density-based
	- distribution-based

4. **Interpret the results and adjust your clustering.** Checking the quality of your clustering output is iterative and exploratory, because there is not labeled output, clustering lacks/carece the ground truth (carece de la verdad fundamental) that can verify the output.

![[Pasted image 20250813234452.png]]

- Verify the results against expectations at the cluster level and the example level.
- Improving the result requires iteratively experimenting with the previous steps to see how they affect the clustering 






















































































