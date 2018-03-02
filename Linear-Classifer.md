Train and run a logistic regression model to evaluate the predictions using 10-fold cross-validation.
We implemented: 

MultinomialLogRegression.py
- Multiclass classification that used built-in function and newton-cg as solver
Results:
1. Multiclass Logistic regression Train Accuracy :: 0.5576407506702413
2. Multiclass Logistic regression Test Accuracy :: 0.55625
3. CV-prediction error rate :: [ 0.50617284  0.61490683  0.52795031  0.50625     0.5375      0.6375      0.5
  0.525       0.53797468  0.51592357]
4. Average of CV-values:: 0.5409
With the accuracies obtained from training and testing set, we figured that the approach of multiclass logistic regression is not an applicable linear classifier for the multiclass dataset. Hence, it is unavailable to compare the result of CV-average with the accuracies above.

LogisticRegression.py
- Binary classification that used built-in function on binary classified wine datasets
Results:
1. Binary Logistic regression Train Accuracy :: 0.9615728328865059
2. Binary Logistic regression Test Accuracy :: 0.9604166666666667
3. CV-prediction error rate :: [ 0.95652174  0.95652174  0.95652174  0.9625      0.9625      0.9625
  0.96226415  0.96855346  0.96226415  0.96226415]
4. Average of CV-values:: 0.9612
With the binary transformed classes, the linear classifier was easily adapted to the modified dataset. Hence, the accuracies obtained show that training accuracy is a bit higher than the testing accuracy. And, the average of CV-values is smaller than the training accuracy and bigger than the test accuracy. Generally, the CV-prediction underestimates the test accuracy; however, in this case, there are fluctuations of error rates for CV-prediction(some are higher than test error, some are lower).Linear classifier as binary logistic regressions results in better accuracy, hence we conclude that binary classes are much better classified with linear classifier. 