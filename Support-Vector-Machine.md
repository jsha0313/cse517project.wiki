### Include files
* __*kernelSVM.py*__: Kernel Support Vector Machine  

   -> This is a support vector machine that uses sigmoid kernel.


### Usage      

```
>> python kernelSVM.py <DATASET_PATH> <RUN INFILE BOOLEAN>

```

### Example Output

```
SVM Multinomial Classification Train Accuracy :: 1.0
SVM Multinomial Classification Test Accuracy :: 0.529166666667
SVM Multinomial CV-prediction Accuracy :: [ 0.44444444  0.44720497  0.42857143  0.43125     0.43125     0.4375
  0.43125     0.425       0.43037975  0.43312102]
SVM 3-class Classification Train Accuracy :: 1.0
SVM 3-class Classification Test Accuracy :: 0.854166666667
3-class CV-prediction Accuracy :: [ 0.82608696  0.83229814  0.82608696  0.825       0.825       0.825       0.825
  0.83018868  0.83018868  0.82911392]
```

### Resources used
* [Scikit Learn](http://scikit-learn.org/stable/)
* "Wine Quality" dataset imported from [UCI data repository](http://archive.ics.uci.edu/ml/datasets.html)

### Results
__About different kernels..__ 
```
Kernels		Accuracies									Mean	Variance
polynomial	50.00%	61.49%	55.28%	50.63%	48.13%	62.50%	50.00%	51.88%	52.53%	52.87%	53.53%	0.002136453
sigmoid = 20	42.59%	42.24%	42.24%	42.50%	42.50%	42.50%	42.50%	42.50%	43.04%	43.31%	42.59%	1.01319E-05
sigmoid = 5	46.30%	44.10%	42.24%	43.13%	41.25%	44.38%	41.88%	41.25%	46.84%	42.04%	43.34%	0.000364477
rbf = 128	44.44%	44.72%	42.86%	43.13%	43.13%	43.75%	43.13%	42.50%	43.04%	43.31%	43.40%	4.42743E-05
rbf = 20	46.30%	43.48%	43.48%	43.13%	43.13%	43.75%	43.13%	43.75%	44.94%	42.04%	43.71%	0.000121259
rbf = 10	46.30%	44.10%	42.24%	43.13%	41.88%	41.25%	42.50%	43.13%	46.84%	42.68%	43.40%	0.000304695
rbf = 2	48.77%	45.96%	43.48%	45.63%	40.00%	41.25%	41.88%	45.00%	48.73%	38.85%	43.95%	0.001074307
linear	50.00%	59.63%	51.55%	51.25%	53.75%	63.13%	50.63%	53.75%	58.23%	50.32%	54.22%	0.00186932
```
![Accuracy by kernel](http://ec2-52-14-54-180.us-east-2.compute.amazonaws.com/~annielee/Screen%20Shot%202018-03-28%20at%204.43.37%20PM.png)

 
### To Improve
We would like to find a way to better aggregate classes.

### Authors:
* Ryun Han
* Annie Lee