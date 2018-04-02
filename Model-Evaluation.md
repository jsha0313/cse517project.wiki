**This code provides statistical test to conclude if a method performs significantly better than the other. We are using Welch's T-test.**

### Include files
* __*modelEvaluation.py*__: Model Evaluation using t-test  

### Usage      
```
>> python modelEvaluation.py <NAME OF MODEL_1 FILE> <NAME OF MODEL_2 FILE> <DATASET_PATH>
```
### Example Output
```
New degree of freedom: 192.98644434745617  
Test T-Score: 8.303210942193562  
Comparable T-score: 2.60154434562431  
Significantly, kernelSVM.py is better than adaBoost.py / kernelSVM.py mean accuracy: 0.594957282 / adaBoost.py mean accuracy: 0.514168987  
```
### Resources used
* [Scikit Learn](http://scikit-learn.org/stable/)
* "Wine Quality" dataset imported from [UCI data repository](http://archive.ics.uci.edu/ml/datasets.html)

### Evaluation   
For the model evaluation, we first ran 10 rounds of 10-fold cross validation for two different methods. Then, we have 100 (10*10) accuracy values for both methods. We used these and conducted 2-independent sample difference of mean Welch’s T-test because:
1. we are not sure about the population for both samples.  
2. we are not sure about population variances for both samples.  
3. We are not sure whether two populations (for respective samples) have the same population variance.  
The following are the results of the different model evaluations.  

**kernelSVM vs adaBoost(n=10)**  
*For adaBoost, we used the parameter of 10, considering both heuristic efficiency and the time consumed for calculation.*
  
New degree of freedom: 192.98644434745617  
Test T-Score: 8.303210942193562  
Comparable T-score: 2.60154434562431  
Significantly, kernelSVM.py is better than adaBoost.py / kernelSVM.py mean accuracy: 0.594957282 / adaBoost.py mean accuracy: 0.514168987  

**kernelSVM vs decisionTree**  
New degree of freedom: 144.6621397054777  
Test T-Score: 18.5734545545312  
Comparable T-score: 2.6102419259465246  
Significantly, kernelSVM.py is better than decisionTree.py / kernelSVM.py mean accuracy: 0.594957282 / decisionTree.py mean accuracy: 0.4644024291  

**kernelSVM vs randomForest(n=8)**  
*For randomForest, we used the parameter of 8, considering both heuristic efficiency and the time consumed for calculation.*
  
New degree of freedom: 170.8970672086863  
Test T-Score: 8.152562194950022  
Comparable T-score: 2.6049033087764633  
Significantly, kernelSVM.py is better than randomForest.py / kernelSVM.py mean accuracy: 0.594957282 / randomForest.py mean accuracy: 0.5335187611  

**kernelSVM vs MultinomialLogRegression**  
New degree of freedom: 197.8093814878416  
Test T-Score: 0.41469629349765436  
Comparable T-score: 2.6009116454295658   
Statistically, no difference detected. But in this sample, kernelSVM.py is slightly better. kernelSVM.py mean accuracy: 0.594957282 / MultinomialLogRegression.py mean accuracy: 0.591203105  

**kernelSVM vs GP**  
*For GP, we used the RBF kernel with gamma value 1, considering both heuristic efficiency and the time consumed for calculation. Matern kernel produces a slightly better (better in terms of 0.002) result, but it took too much time and made Python run out of the RAM.*  

New degree of freedom: 162.66801358426738  
Test T-Score: 3.4043914446537302  
Comparable T-score: 2.606390449865822  
Significantly, kernelSVM.py is better than GP.py / kernelSVM.py mean accuracy: 0.594957282 / GP.py mean accuracy: 0.5699018470000001  

### Results 
We conclude that kernelSVM is the best method out of all the methods that we used so far. However, the CV average of 0.594957282 is still low, so we need to figure out of a better method. (Note: Use regression instead of classification)  

### Authors:
* Ryun Han