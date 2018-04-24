**This code performs neural network and deep neural network with linear regression on our wine dataset.**

### Include files
* __*neuralNetwork.py*__: performs neural network with 1000 steps
* __*DNNregressor.py*__: Deep neural network. User can specify the hidden layers or run with default layers.   

### Usage      
```
>> python neuralNetwork.py <DATASET_PATH_RED> <DATASET_PATH_WHITE>
>> python neuralNetwork.py <DATASET_PATH_RED> <DATASET_PATH_WHITE>
```
### Example Output
neuralNetwork.py
```
******************************NN RESULTS******************************
Red wine loss: 0.0029830171
Red wine average loss: 2.538738e-05
RMS error for the test set: 5

White wine loss: 0.003646405
White wine average loss: 2.881498e-05
RMS error for the test set: 5
**********************************************************************
```
DNNregressor.py
```
Would you like to specify network layers (y/n): y
Number of hidden layers: 5
Layer 1 num nodes: 2
Layer 2 num nodes: 12
Layer 3 num nodes: 12
Layer 4 num nodes: 12
Layer 5 num nodes: 4
running DNN with hidden units [2, 12, 12, 12, 4] ...

******************************DNN RESULTS******************************
Red wine loss: 8.169647e-05
Red wine average loss: 6.952891e-07
RMS error for the test set: 1

White wine loss: 9.894118e-05
White wine average loss: 7.8186275e-07
RMS error for the test set: 1
***********************************************************************
```
### Resources used
* [Scikit Learn](http://scikit-learn.org/stable/)
* "Wine Quality" dataset imported from [UCI data repository](http://archive.ics.uci.edu/ml/datasets.html)

### Analysis and Evaluation   
For neural network model training, we are not using cross validation for the following reasons:
1. In general, neural network relies on huge dataset and cross validation becomes too expensive, and
2. the efficiency of the model mainly relies on the dataset, number of epochs and the learning rate.

We ran multiple trials with different parameters:  
**Different activation functions**   

**sigmoid**   
Red wine loss: 8.161945e-05   
Red wine average loss: 6.946336e-07  
RMS error for the test set: 1  

White wine loss: 9.905614e-05
White wine average loss: 7.8277117e-07  
RMS error for the test set: 1    


**tanh**    
Red wine loss: 0.00076973083  
Red wine average loss: 6.5509007e-06  
RMS error for the test set: 3  

White wine loss: 0.00028895726  
White wine average loss: 2.2834267e-06  
RMS error for the test set: 2  


**ReLU**   
Red wine loss: 8.13844e-05  
Red wine average loss: 6.926332e-07  
RMS error for the test set: 1  

White wine loss: 9.871991e-05  
White wine average loss: 7.801142e-07  
RMS error for the test set: 1  

**Varying hidden units for DNN**  

**[4, 4, 4, 4, 4]**   
Red wine loss: 8.246084e-05  
Red wine average loss: 7.017944e-07  
RMS error for the test set: 1  

White wine loss: 9.9972545e-05  
White wine average loss: 7.9001296e-07  
RMS error for the test set: 1  


**[2, 2]**  
Red wine loss: 0.00029333698  
Red wine average loss: 2.496485e-06  
RMS error for the test set: 2  

White wine loss: 0.00010222676  
White wine average loss: 8.078264e-07  
RMS error for the test set: 1  


**[4, 12, 24, 36, 24, 12, 4]**  
Red wine loss: 8.4043844e-05  
Red wine average loss: 7.1526676e-07  
RMS error for the test set: 1  

White wine loss: 9.902936e-05  
White wine average loss: 7.825596e-07  
RMS error for the test set: 1  


**[128, 128, 128]**  
Red wine loss: 0.00035779132  
Red wine average loss: 3.0450324e-06  
RMS error for the test set: 2  

White wine loss: 0.00039499963  
White wine average loss: 3.1214051e-06  
RMS error for the test set: 2  


**[2, 2, 2, 2, 2, 2, 2, 2, 2]**  
Red wine loss: 8.174279e-05  
Red wine average loss: 6.9568335e-07  
RMS error for the test set: 1  

White wine loss: 9.882501e-05  
White wine average loss: 7.8094473e-07  
RMS error for the test set: 1  


**[128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128]**  
Red wine loss: 8.393036e-05  
Red wine average loss: 7.1430094e-07  
RMS error for the test set: 1  

White wine loss: 0.00010029494  
White wine average loss: 7.925606e-07  
RMS error for the test set: 1  


### Conclusion 
We concluded that deep neural network performs the best with sigmoid activation function. We observed that sigmoid and rectified linear unit performs approximately the same, but sometimes relu performs seriously badly with RMSE of up to 150. We found that not necessarily more layers and more nodes doesn't improve the performance. Our results suggests that about 5-7 layers with nodes around ~10 performs the best, with average loss of 7e-07.    

### Authors:
* Annie Lee
* Jaesang Ha