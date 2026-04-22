This is the code block and dataset for a project I recently completed at the end of my Fall 2025 semester.

The purpose of the project was to find a dataset, clean it for analysis, and run multiple forms of ML in order to find the best model for future prediction.

Our team chose a hotel booking dataset, with our outcome variable being cancellations. 
We decided our goal was to find the model that could most accurately predict whether or not a customer would cancel given certain information in the dataset.

Our methodology was as follows:
1) Clean dataset for outliers, uneccessary data, collinearity, etc.
2) Create balanced test/train subsets with cross validation that can be implemented across models. This ensures best practice in using past data as a benchmark.
3) Create a benchmark model using MultinomialNB as a way of measuring how successful our models are compared to a baseline.
4) Run multiple types of ML models on the balanced test/train subsets, including but not limited to: Linear Regression, Logistic Regression, K-NN, Random Forests, Neural Networks.
5) Compare results of each model to determine which model has the highest accuracy (accounting for overfitting). 
