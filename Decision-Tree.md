### Include files
* __*decisionTree.py*__: Decision Tree  

   -> This is a plain decision tree, a non parametric learning algorithm.  

* __*decisionTreeBagging.py*__: Decision Tree with Bagging

   -> This is a plain decision tree with bagging that draws random subsets implemented.  

* __*randomForest.py*__: Random Forest

   -> This is a random forest algorithm that uses multiple trees to find the mean output for an input. Users can input how many trees to use.  

* __*adaboost.py*__: Adaboost

   -> This file implements adaboost that learns a hypothesis function from multiple weak learners. Users can input how many weak learners to learn from.


### Usage      

```
>> python decisionTree.py <DATASET_PATH_RED> <DATASET_PATH_WHITE>
>> python decisionTree_bagging.py <DATASET_PATH_RED> <DATASET_PATH_WHITE>
>> python randomForest.py <DATASET_PATH_RED> <DATASET_PATH_WHITE> <n_estimator>
>> python adaBoost.py <DATASET_PATH_RED> <DATASET_PATH_WHITE> n_estimator
```

### Example Output

```
-------------Red Wine Evaluation-------------
Decision Tree Multinomial Classification Train Accuracy :: 1.0
Decision Tree Multinomial Classification Test Accuracy :: 0.554166666667
Multinomial CV-prediction error rate :: [ 0.42592593  0.47204969  0.47204969  0.475       0.4         0.4125      0.425
  0.475       0.49367089  0.49044586]
Decision Tree Binary Classification Train Accuracy :: 1.0
Decision Tree Binary Classification Test Accuracy :: 0.939583333333
Binary CV-prediction error rate :: [ 0.90062112  0.9378882   0.9378882   0.93125     0.8625      0.9375
  0.89308176  0.9245283   0.91823899  0.88050314]

-------------White Wine Evaluation-------------
Decision Tree Multinomial Classification Train Accuracy :: 1.0
Decision Tree Multinomial Classification Test Accuracy :: 0.597916666667
Multinomial CV-prediction error rate :: [ 0.40123457  0.45962733  0.43478261  0.4625      0.40625     0.45625
  0.41875     0.49375     0.48734177  0.50318471]
Decision Tree Classification Train Accuracy :: 1.0
Decision Tree Classification Test Accuracy :: 0.929166666667
Binary CV-prediction error rate :: [ 0.90062112  0.94409938  0.9378882   0.93125     0.83125     0.93125
  0.88050314  0.93081761  0.88679245  0.88679245]
```

### Resources used
* [Scikit Learn](http://scikit-learn.org/stable/)
* "Wine Quality" dataset imported from [UCI data repository](http://archive.ics.uci.edu/ml/datasets.html)

### Results
__About classes..__  
We realized that although the anticipated classes are from 1 to 10, there were only 6 classes, ranging from 3 to 8. Also, the score itself is approximately normally distributed, and there are only a few data points for both ends of the score spectrum. So when we tried to use multiclass classification, classifying them to their true classes, we got very low accuracies, ranging from around 40% to 60%. To improve the accuracy, we used binary classification--which we realize this is not optimal for our usage--that increased the accuracies up to ~95%.

__About different methods..__ 
```
|method		|multi		|binary		|multi		|binary		|
|		|r train|r test |r train|r test |w train|w test |w train|w test|
|---------------|-------|-------|-------|-------|-------|-------|-------|-----|
|decision tree	|100.0%	|58.1%	|100.0%	|93.8%	|100.0%	|57.7%	|100.0%	|92.3%|
|dec. bagging	|91.3%	|57.3%	|98.2%	|95.6%	|89.6%	|61.5%	|97.2%	|97.7%|
|random forest5	|95.2%	|60.8%	|99.4%	|96.5%	|96.2%	|61.0%	|99.1%	|94.2%|
|random forest10|98.7%	|68.3%	|99.9%	|96.0%	|98.5%	|63.3%	|99.8%	|95.4%|
|adaboost 5	|46.5%	|45.0%	|96.1%	|96.9%	|32.9%	|30.8%	|96.0%	|95.4%|
|adaboost 20	|47.2%	|47.3%	|96.1%	|95.6%	|50.1%	|48.8%	|97.7%	|93.8%|
```

As seen in the table above, decision tree with bagging performs the best. Without bagging, the method overfits, which can be seen from 100% train accuracy. 
 
### To Improve
We would like to find a way to better aggregate classes.

### Authors:
* Ryun Han
* Annie Lee