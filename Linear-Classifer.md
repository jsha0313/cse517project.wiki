Train and run a logistic regression model to evaluate the predictions using 10-fold cross-validation.
We implemented: 

MultinomialLogRegression.py
- Multiclass classification that used built-in function and newton-cg as solver
Results:
1. Multiclass Logistic regression Train Accuracy :: 0.5576407506702413
2. Multiclass Logistic regression Test Accuracy :: 0.55625
3. CV-prediction error rate :: [ 0.50617284  0.61490683  0.52795031  0.50625     0.5375      0.6375      0.5
  0.525       0.53797468  0.51592357]

LogisticRegression.py
- Binary classification that used built-in function on binary classified wine datasets
Binary Logistic regression Train Accuracy :: 0.9615728328865059
Binary Logistic regression Test Accuracy :: 0.9604166666666667
CV-prediction error rate :: [ 0.95652174  0.95652174  0.95652174  0.9625      0.9625      0.9625
  0.96226415  0.96855346  0.96226415  0.96226415]