# README: Social Network Ads Classification

## Project Overview

This project is about predicting if a person will buy a product or not based on their **age** and **estimated salary**. The dataset used is called **Social\_Network\_Ads.csv**. To do this, we use a machine learning method called **Logistic Regression**.

## Dataset

The dataset has two main details about each person: their **Age** and their **Estimated Salary**. The output column is **Purchased**, which shows whether the person bought the product (1) or not (0).

## Steps in the Code

First, we import the needed Python libraries like pandas, numpy, matplotlib, seaborn, and sklearn. These help us handle data, create models, and make graphs.

Next, we load the dataset into Python and look at the first few rows. After that, we choose our input features, which are **Age** and **Estimated Salary**, and our output, which is **Purchased**.

We then split the dataset into two parts: one for training the model (75%) and one for testing it (25%). This helps us check how well the model performs on new data.

Since age and salary have different ranges, we use a method called **scaling** to bring the values to a similar level. This makes the model work better.

After scaling, we train the Logistic Regression model on the training data. Once the model is trained, we use it to predict results on the test data.

To check the performance, we calculate **accuracy**, create a **confusion matrix**, and print a **classification report** which shows precision, recall, and F1-score. We also make a heatmap of the confusion matrix to visualize the results.

## Output

The program will show the accuracy of the model, the confusion matrix, and other evaluation results. A chart will also appear to make it easy to understand the performance.

## How to Run

To run the project, make sure the file **Social\_Network\_Ads.csv** is in the same folder as the Python script. Then run the script in Python. You will see the results printed and a confusion matrix chart displayed.

## Conclusion

This project is a simple example of using machine learning to solve a real-world problem. It shows how to build, train, and test a model, and how to measure how well it works.
