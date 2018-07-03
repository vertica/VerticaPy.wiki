- [Functions](#functions)
  * [accuracy](#accuracy)
  * [auc](#auc)
  * [champion_challenger_binomial](#champion_challenger_binomial)
  * [confusion_matrix](#confusion_matrix)
  * [drop_model](#drop_model)
  * [elbow](#elbow)
  * [error_rate](#error_rate)
  * [features_importance](#features_importance)
  * [lift_table](#lift_table)
  * [load_model](#load_model)
  * [logloss](#logloss)
  * [metric_rf_curve_ntree](#metric_rf_curve_ntree)
  * [metric_rf_curve_depth](#metric_rf_curve_depth)
  * [mse](#mse)
  * [reg_metrics](#reg_metrics)
  * [rsquared](#rsquared)
  * [roc](#roc)
  * [summarize_model](#summarize_model)
  * [tree](#tree)
- [Machine Learning Models](#machine-learning-models)
  * [Cross Validation](#cross-validation)
  * [Kmeans](#kmeans)
  * [Linear Regression](#linear-regression)
  * [Logistic Regression](#logistic-regression)
  * [Naive Bayes](#naive-bayes)
  * [Random Forest Classifier](#random-forest-classifier)
  * [Random Forest Regressor](#random-forest-regressor)
  * [SVM Classifier](#svm-classifier)
  * [SVM Regressor](#svm-regressor)
<br>
VML (Vertica Machine Learning) is a package containing a set of functions for Machine Learning. Each Machine Learning algorithm is an object easy to explore. The user can see the performance of each algorithm. He will be able to see which algorithm is the best for the case and he will have all he needs to try to build a better one. He can also add the prediction to the RVD in order to use all the RVD methods.

## Functions

### accuracy

```
accuracy(model, threshold=0.5, input_class=1)
```
Compute the accuracy of a model using the corresponding threshold for the input class. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model: </b> &#60;object&#62; <br>
		The model used to compute the accuracy.
	<li> <b>threshold: </b> &#60;float in [0,1]&#62;, <i>optional</i> <br>
		The model threshold.
	<li> <b>input_class: </b> &#60;str&#62;, <i>optional</i> <br>
		The input class used to compute the accuracy.
</ul>

<b>Returns</b> 

The model accuracy.  <br>

<b>Example</b> <br>

```
from vertica_ml_python import accuracy

accuracy(logit)

#Output
0.8051044083526679
```

### auc

```
accuracy(model, input_class=1)
```
Compute the auc of a model for the input class. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model: </b> &#60;object&#62; <br>
		The model used to compute the auc.
	<li> <b>input_class: </b> &#60;str&#62;, <i>optional</i> <br>
		The input class used to compute the auc.
</ul>

<b>Returns</b> 

The model auc.  <br>

<b>Example</b> <br>

```
from vertica_ml_python import auc

auc(logit)

#Output
0.8317227859778604
```

### champion_challenger_binomial

```
champion_challenger_binomial(input_relation, response_column, predictor_columns, cursor, fold_count=3, max_iterations=100, logit_optimizer='Newton', logit_regularization='None', logit_alpha=0.5, rf_ntree=20, rf_mtry=None, rf_max_depth=5, rf_sampling_size=0.632)
```
Champion Challenger for Binomial Model: Compare all the binomial models to find the best one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		The table or view to consider. 
	<li> <b>response_column: </b> &#60;list of str&#62; <br>
		The name of the column in input_relation that represents the dependent variable.
	<li> <b>predictor_columns: </b> &#60;list of str&#62; <br>
		The list of the columns in the input_relation that represent the independent variables for the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		The database cursor.
	<li> <b>fold_count: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The number of fold to compute.
	<li> <b>rf_ntree: </b> &#60;positive int&#62;, <i>optional</i> <br>
		Number of trees for the RF.
	<li> <b>rf_mtry: </b> &#60;positive int&#62;, <i>optional</i> <br>
		A positive integer number that indicates the number of features to be considered at the split of a tree node for the RF. 
	<li> <b>rf_sampling_size: </b> &#60;float in [0,1]&#62;, <i>optional</i> <br>
		A number that indicates what portion of the input data set will randomly be picked for training each tree for the RF.
	<li> <b>rf_max_depth: </b> &#60;int in [1,100]&#62;, <i>optional</i> <br>
		A positive integer number that specifies the maximum depth for growing each tree for the RF. 
	<li> <b>max_iterations: </b> &#60;positive int&#62;, <i>optional</i> <br>
		Determines the maximum number of iterations each algorithm performs before achieving the specified accuracy result.
	<li> <b>logit_regularization: </b> &#60;str&#62;, <i>optional</i> <br>
		L1 | L2 | ENet | None (default) <br>
		Determines the method of regularization for the Logit.
	<li> <b>logit_alpha: </b> &#60;positive float in [0,1]&#62;, <i>optional</i> <br>
		ENet mixture parameter that defines how much L1 versus L2 regularization to provide for the Logit. This argument will send a warning if it is used without ENet regularization.
	<li> <b>logit_optimizer: </b> &#60;str&#62;, <i>optional</i> <br>
		BFGS | CGD | Newton (default) <br>
		The optimizer method used to train the model for the Logit. If no optimizer is set and regularization is set to L1, the default optimizer switches to CGD. 
</ul>

<b>Returns</b> 

An object named column_matrix containing the champion challenger result (the information will be stored in the data_columns attribute).  <br>

&#9888; <b>This function can take a lot of time as a lot of models are computed.</b>  <br>

<b>Example</b> <br>

```
from vertica_ml_python import champion_challenger_binomial

champion_challenger_binomial('titanic_temp', 'survived',['is_Army', 'is_Dr', 'is_Rev', 'is_Mrs', 'is_Miss', 'is_Mr', 'embarked_C', 'embarked_Q', 'embarked_S', 'fare', 'age', 'pclass', 'gender', 'family_size', 'parch', 'sibsp'], cur, logit_optimizer="BFGS", fold_count=5)

#Output
                          avg_time           avg_auc      avg_accuracy        std_accuracy  
logistic_reg         11.6293556213    0.845594458396    0.808777651372    0.00978741350056  
svm_classifier       11.9837468624     0.78507960126    0.801871913584    0.00852471877201  
naive_bayes         0.167252016068     0.77853727719    0.731150127533     0.0190351874381  
rf_classifier        1.87333984375     0.84124100025     0.80580250899     0.0134801561568 
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/cc1.png"  width="550" /></p>

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/cc2.png"  width="550" /></p>

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/cc3.png"  width="550" /></p>

### confusion_matrix

```
confusion_matrix(model, threshold=0.5, input_class=1)
```
Compute the confusion matrix of a model using the corresponding threshold for the input class. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model: </b> &#60;object&#62; <br>
		The model used to compute the confusion matrix.
	<li> <b>threshold: </b> &#60;float in [0,1]&#62;, <i>optional</i> <br>
		The model threshold.
	<li> <b>input_class: </b> &#60;str&#62;, <i>optional</i> <br>
		The input class used to compute the confusion matrix.
</ul>

<b>Returns</b> 

An object named column_matrix containing the confusion matrix (the information will be stored in the data_columns attribute).  <br>

<b>Example</b> <br>

```
from vertica_ml_python import confusion_matrix

confusion_matrix(logit)

#Output
Confusion Matrix
         0      1  
0      459     72  
1      109    217 
```


### drop_model

```
drop_model(model_name, cursor)
```
Drop the corresponding model. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model_name: </b> &#60;str&#62;, <i>optional</i> <br>
		Model Name.
	<li> <b>cursor: </b> &#60;object&#62;, <i>optional</i> <br>
		The database cursor.
</ul>

&#9888; <b>Be sure before dropping a model, this action is irreversible !</b>  <br>

<b>Example</b> <br>

```
from vertica_ml_python import drop_model

drop_model("iris_kmeans",cur)

#Output
The model iris_kmeans was successfully dropped.
```

### elbow

```
elbow(input_relation, input_columns, cursor, max_num_cluster=15, max_iterations=10, epsilon=1e-4, init_method="kmeanspp")
```
Compute the Elbow curve in order to determine the optimal number of clusters. <br>

<b>Parameters</b> 

<ul>
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		The input relation.
	<li> <b>input_columns: </b> &#60;list of str&#62; <br>
		The columns used to perform the kmeans.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		The database cursor.
	<li> <b>max_num_cluster: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum number of cluster, the user wants to have.
	<li> <b>max_iterations: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum number of iterations the algorithm performs.
	<li> <b>epsilon: </b> &#60;positive float&#62;, <i>optional</i> <br>
		Determines whether the algorithm has converged. If, after an iteration, no component of any cluster center changes more than the value of epsilon, the algorithm has converged.
	<li> <b>init_method: </b> &#60;str&#62;, <i>optional</i> <br>
		random | kmeanspp (default) <br>
		The method used to find the initial cluster centers.
</ul>

<b>Returns</b> 

An object named column_matrix containing the all within cluster SS per number of clusters (the information will be stored in the data_columns attribute).  <br>

&#9888; <b>max_num_cluster models are computed. It can take a lot of time depending on the case.</b>  <br>

<b>Example</b> <br>

```
from vertica_ml_python import elbow

elbow(input_relation="Iris", input_columns=["PetalLengthCm","SepalLengthCm","PetalWidthCm","SepalWidthCm"], cursor=cur, max_num_cluster=8)

#Output
num_clusters      all_within_cluster_SS  
1                              680.8244  
2                             152.36871  
3                             78.945066  
4                             58.458695  
5                             49.748082  
6                             39.498349  
7                             35.826633 
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/elbow.png"  width="400" /></p>

### error_rate

```
error_rate(model, threshold=0.5, input_class=1)
```
Compute the error rate of a model using the corresponding threshold for the input class. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model: </b> &#60;object&#62; <br>
		The model used to compute the error rate.
	<li> <b>threshold: </b> &#60;float in [0,1]&#62;, <i>optional</i> <br>
		The model threshold.
	<li> <b>input_class: </b> &#60;str&#62;, <i>optional</i> <br>
		The input class used to compute the error rate.
</ul>

<b>Returns</b> 

An object named column_matrix containing the error rate (the information will be stored in the data_columns attribute).  <br>

<b>Example</b> <br>

```
from vertica_ml_python import error_rate

error_rate(logit)

#Output
Error Rate
                  error_rate  
0          0.135593220338983  
1          0.334355828220859  
total       0.21120186697783 
```

### features_importance

```
features_importance(model, show=True, with_intercept=False)
```
Compute the features importance of a model. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model: </b> &#60;object&#62; <br>
		The model used to compute the features importance.
	<li> <b>show: </b> &#60;bool&#62;, <i>optional</i> <br>
		Display the result using matplotlib.
	<li> <b>with_intercept: </b> &#60;bool&#62;, <i>optional</i> <br>
		Include the intercept coefficient in the computation if there is one.
</ul>

<b>Returns</b> 

An object named column_matrix containing the features importance (the information will be stored in the data_columns attribute).  <br>

<b>Example</b> <br>

```
from vertica_ml_python import features_importance

features_importance(logit)

#Output
                           Importance  
embarked         0.023673338700660726  
fare              0.04501061381123661  
family_size       0.08998333220194923  
age               0.14109667320278477  
pclass             0.2746966760328248  
sex                0.4255393660505437
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/features_importance.png"  width="550" /></p>

### lift_table

```
lift_table(model, num_bins=200, color=["dodgerblue","#444444"], show=True, input_class=1)
```
Draw the lift table of a model. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model: </b> &#60;object&#62; <br>
		The model used to compute the lift table.
	<li> <b>num_bins: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The number of bins used to draw the lift table.
	<li> <b>color: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The color of the lift table and random line.
	<li> <b>show: </b> &#60;bool&#62;, <i>optional</i> <br>
		Display the result using matplotlib.
	<li> <b>input_class: </b> &#60;str&#62;, <i>optional</i> <br>
		The input class used to draw the lift table.
</ul>

<b>Returns</b> 

An object named column_matrix containing the lift table information (the information will be stored in the data_columns attribute).  <br>

<b>Example</b> <br>

```
from vertica_ml_python import lift_table

lift_table(logit)

#Output
       decision_boundary    positive_prediction_ratio                lift  
0                    0.0                          0.0                 nan  
1                  0.005                          0.0                 nan  
2                   0.01                          0.0                 nan  
3                  0.015                          0.0                 nan  
4                   0.02                          0.0                 nan  
5                  0.025                          0.0                 nan  
6                   0.03                          0.0                 nan  
7                  0.035                          0.0                 nan  
8                   0.04          0.00116686114352392    2.62883435582822  
9                  0.045          0.00116686114352392    2.62883435582822  
10                  0.05          0.00466744457409568    2.62883435582822  
11                 0.055          0.00816802800466744    2.62883435582822  
12                  0.06            0.015169194865811    2.62883435582822  
13                 0.065           0.0256709451575263    2.62883435582822  
14                  0.07           0.0303383897316219    2.62883435582822  
15                 0.075           0.0385064177362894    2.62883435582822  
16                  0.08           0.0408401400233372    2.62883435582822  
17                 0.085            0.044340723453909    2.62883435582822  
18                  0.09           0.0513418903150525    2.62883435582822  
19                 0.095           0.0525087514585764    2.57041581458759  
20                   0.1           0.0571761960326721    2.57518467509703  
--More--
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/lift_table.png"  width="450" /></p>

### load_model

```
load_model(model_name, cursor, input_relation=None)
```
Load the ML model with the model name present in Vertica database. This function allows us to load a same model in Vertica with different tables resulting in two different python model objects  <br>

<b>Parameters</b> 

<ul>
	<li> <b>model_name: </b> &#60;str&#62; <br>
		The model name.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		The database cursor.
	<li> <b>input_relation: </b> &#60;str&#62;, <i>optional</i> <br>
		The input relation used by the model.
</ul>

<b>Returns</b> 

The corresponding ML model. <br>

<b>Example</b> <br>

```
from vertica_ml_python import load_model

rf_test=load_model("rf_titanic", cur, input_relation="test_titanic033")
```

### logloss

```
logloss(model)
```
Compute the logloss of a multinomial model. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model: </b> &#60;object&#62; <br>
		The model used to compute the logloss.
</ul>

<b>Returns</b> 

The model logloss (classification only). <br>

<b>Example</b> <br>

```
from vertica_ml_python import logloss

logloss(logit)

#Output
0.201103505898445
```

### metric_rf_curve_ntree

```
metric_rf_curve_ntree(input_relation, test_relation, response_column, predictor_columns, cursor, mode='logloss', ntree_begin=1, ntree_end=20, mtry=None, sampling_size=0.632, max_depth=5, max_breadth=32, min_leaf_size=5, min_info_gain=0.0, nbins=32, test_only=True)
```
Compute the corresponding metric RF curve in order to determine the optimal number of trees. <br>

<b>Parameters</b> 

<ul>
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		The table or view that contains the training samples. 
	<li> <b>test_relation: </b> &#60;str&#62; <br>
		The table or view where the function will compute the corresponding metric. 
	<li> <b>response_column: </b> &#60;list of str&#62; <br>
		The name of the column in input_relation that represents the dependent variable.
	<li> <b>predictor_columns: </b> &#60;list of str&#62; <br>
		The list of the columns in the input_relation that represent the independent variables for the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		The database cursor.
	<li> <b>mode: </b> &#60;str&#62;, <i>optional</i> <br>
		logloss | accuracy | error_rate | auc <br>
		The metric to be computed.
	<li> <b>ntree_begin: </b> &#60;positive int&#62;, <i>optional</i> <br>
		Number of trees to begin with.
	<li> <b>ntree_end: </b> &#60;positive int&#62;, <i>optional</i> <br>
		Number of trees to end with.
	<li> <b>mtry: </b> &#60;positive int&#62;, <i>optional</i> <br>
		A positive integer number that indicates the number of features to be considered at the split of a tree node. 
	<li> <b>sampling_size: </b> &#60;float in [0,1]&#62;, <i>optional</i> <br>
		A number that indicates what portion of the input data set will randomly be picked for training each tree.
	<li> <b>max_depth: </b> &#60;int in [1,100]&#62;, <i>optional</i> <br>
		A positive integer number that specifies the maximum depth for growing each tree. 
	<li> <b>max_breadth: </b> &#60;int in [1,1e9]&#62;, <i>optional</i> <br>
		A positive integer number that specifies the maximum number of leaf nodes a tree in the forest can have. 
	<li> <b>min_leaf_size: </b> &#60;int in [1,1e6]&#62;, <i>optional</i> <br>
		A positive integer number that specifies the minimum samples each branch must have after splitting a node. A split that causes fewer remaining samples will be discarded. 
	<li> <b>min_info_gain: </b> &#60;float in [0,1]&#62;, <i>optional</i> <br>
		A non-negative number. Any split with information gain less than this threshold will be discarded. 
	<li> <b>nbins: </b> &#60;int in [2,1000]&#62;, <i>optional</i> <br>
		A positive integer number that indicates the number of bins to use for continuous features. 
	<li> <b>test_only: </b> &#60;bool&#62;, <i>optional</i> <br>
		Plot the two curves (train and test). 
</ul>

<b>Returns</b> 

A list of two objects [mode_test, mode_train] named column_matrix containing the corresponding metric per number of trees (the information will be stored in the data_columns attribute).  <br>

&#9888; <b>ntree_end-ntree_begin+1 models are computed. It can take a lot of time depending on the case.</b>  <br>

<b>Example</b> <br>

```
from vertica_ml_python import metric_rf_curve_ntree

metric_rf_curve_ntree(input_relation='train_titanic067', test_relation='test_titanic033' response_column='survived', predictor_columns=["age","sex","family_size","embarked","pclass","name"], cursor=cur)

#Output
(ntree             logloss_test  
 1           0.3253279848340835  
 2          0.21629507754633498  
 3           0.2237076208677535  
 4          0.22451867403603498  
 5           0.2207204740572145  
--More--
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/rf_curve.png"  width="400" /></p>


```
from vertica_ml_python import metric_rf_curve_ntree

metric_rf_curve_ntree(input_relation='train_titanic067', test_relation='test_titanic033' response_column='survived', predictor_columns=["age","sex","family_size","embarked","pclass","name"], cursor=cur, test_only=False)

#Output
(ntree             logloss_test  
 1           0.2629559858572835  
 2          0.23122991569256252  
 3           0.2231809471918855  
 4            0.218823242607503  
 5           0.2202786826615065  
--More--
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/rf_curve2.png"  width="400" /></p>

### metric_rf_curve_depth

```
metric_rf_curve_depth(input_relation, test_relation, response_column, predictor_columns, cursor, mode='logloss',
					ntree=20, mtry=None, sampling_size=0.632, max_depth_begin=1, max_depth_end=12,
					max_breadth=32, min_leaf_size=5, min_info_gain=0.0, nbins=32, test_only=True)
```
Compute the corresponding metric RF curve in order to determine the optimal max depth. <br>

<b>Parameters</b> 

<ul>
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		The table or view that contains the training samples. 
	<li> <b>test_relation: </b> &#60;str&#62; <br>
		The table or view where the function will compute the corresponding metric. 
	<li> <b>response_column: </b> &#60;list of str&#62; <br>
		The name of the column in input_relation that represents the dependent variable.
	<li> <b>predictor_columns: </b> &#60;list of str&#62; <br>
		The list of the columns in the input_relation that represent the independent variables for the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		The database cursor.
	<li> <b>mode: </b> &#60;str&#62;, <i>optional</i> <br>
		logloss | accuracy | error_rate | auc <br>
		The metric to be computed.
	<li> <b>ntree: </b> &#60;positive int&#62;, <i>optional</i> <br>
		Number of trees.
	<li> <b>mtry: </b> &#60;positive int&#62;, <i>optional</i> <br>
		A positive integer number that indicates the number of features to be considered at the split of a tree node. 
	<li> <b>sampling_size: </b> &#60;float in [0,1]&#62;, <i>optional</i> <br>
		A number that indicates what portion of the input data set will randomly be picked for training each tree.
	<li> <b>max_depth_begin: </b> &#60;int in [1,100]&#62;, <i>optional</i> <br>
		A positive integer number that specifies the maximum depth for growing each tree to begin with. 
	<li> <b>max_depth_end: </b> &#60;int in [1,100]&#62;, <i>optional</i> <br>
		A positive integer number that specifies the maximum depth for growing each tree to end with. 
	<li> <b>max_breadth: </b> &#60;int in [1,1e9]&#62;, <i>optional</i> <br>
		A positive integer number that specifies the maximum number of leaf nodes a tree in the forest can have. 
	<li> <b>min_leaf_size: </b> &#60;int in [1,1e6]&#62;, <i>optional</i> <br>
		A positive integer number that specifies the minimum samples each branch must have after splitting a node. A split that causes fewer remaining samples will be discarded. 
	<li> <b>min_info_gain: </b> &#60;float in [0,1]&#62;, <i>optional</i> <br>
		A non-negative number. Any split with information gain less than this threshold will be discarded. 
	<li> <b>nbins: </b> &#60;int in [2,1000]&#62;, <i>optional</i> <br>
		A positive integer number that indicates the number of bins to use for continuous features. 
	<li> <b>test_only: </b> &#60;bool&#62;, <i>optional</i> <br>
		Plot the two curves (train and test). 
</ul>

<b>Returns</b> 

A list of two objects [mode_test, mode_train] named column_matrix containing the metric per depth (the information will be stored in the data_columns attribute).  <br>

&#9888; <b>max_depth_end-max_depth_begin+1 models are computed. It can take a lot of time depending on the case.</b>  <br>

<b>Example</b> <br>

```
from vertica_ml_python import metric_rf_curve_depth

metric_rf_curve_depth(input_relation='train_titanic067', test_relation='test_titanic033' response_column='survived', predictor_columns=["age","sex","family_size","embarked","pclass","name"], cursor=cur, test_only=False, mode='accuracy')

#Output
(max_depth       accuracy_test  
1              0.736842105263  
2              0.771929824561  
3              0.759398496241  
4              0.791979949875  
5              0.771929824561 
--More--
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/rf_curve3.png"  width="550" /></p>

### mse

```
mse(model)
```
Compute the mse of a regression model. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model: </b> &#60;object&#62; <br>
		The model used to compute the mse.
</ul>

<b>Returns</b> 

The model mse. <br>

<b>Example</b> <br>

```
from vertica_ml_python import mse

mse(my_reg)

#Output
0.00230293988121166
```

### reg_metrics

```
reg_metrics(model)
```
Compute the rsquared and mse of a regression model. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model: </b> &#60;object&#62; <br>
		The model used to compute the rsquared and mse.
</ul>

<b>Returns</b> 

An object named column_matrix containing the mse and rsquared of the model (the information will be stored in the data_columns attribute).  <br>

<b>Example</b> <br>

```
from vertica_ml_python import reg_metrics

reg_metrics(my_reg)

#Output
                            value  
mse           0.00230293988121166  
rsquared        0.266308495008143
```

### rsquared

```
rsquared(model)
```
Compute the rsquared of a regression model. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model: </b> &#60;object&#62; <br>
		The model used to compute the rsquared.
</ul>

<b>Returns</b> 

The model rsquared. <br>

<b>Example</b> <br>

```
from vertica_ml_python import rsquared

rsquared(my_reg)

#Output
0.266308495008143
```

### roc

```
roc(model, num_bins=200, color=["dodgerblue","#444444"], show=True, input_class=1)
```
Draw the roc curve of a model. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model: </b> &#60;object&#62; <br>
		The model used to compute the roc.
	<li> <b>num_bins: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The number of bins used to draw the roc.
	<li> <b>color: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The color of the roc and random line.
	<li> <b>show: </b> &#60;bool&#62;, <i>optional</i> <br>
		Display the result using matplotlib.
	<li> <b>input_class: </b> &#60;str&#62;, <i>optional</i> <br>
		The input class used to draw the roc.
</ul>

<b>Returns</b> 

A list of two objects named column_matrix containing the roc information (the information will be stored in the data_columns attribute).  <br>

<b>Example</b> <br>

```
from vertica_ml_python import roc

roc(logit)

#Output
(                                 value  
 auc                 0.8370593740251636  
 best_threshold                    0.57 ,
        threshold         false_positive          true_positive  
 0            0.0                    1.0                    1.0  
 1           0.01                    1.0                    1.0  
 2           0.02                    1.0                    1.0  
 3           0.03      0.990583804143126                    1.0  
 4           0.04      0.988700564971751                    1.0  
 5           0.05      0.981167608286252                    1.0  
 6           0.06      0.969868173258004                    1.0  
 7           0.07      0.947269303201507      0.996932515337423  
 8           0.08      0.922787193973635       0.99079754601227  
 9           0.09      0.888888888888889       0.99079754601227  
 10           0.1      0.851224105461394      0.960122699386503  
 11          0.11        0.7984934086629      0.950920245398773  
 12          0.12      0.657250470809793      0.917177914110429  
--More--
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/roc.png"  width="550" /></p>

### summarize_model

```
summarize_model(model_name, cursor)
```
Summarize the corresponding model. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model_name: </b> &#60;str&#62; <br>
		Name of the model to summarize.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		The database cursor.
</ul>

<b>Returns</b> 

The summarized information.  <br>

<b>Example</b> <br>

```
from vertica_ml_python import summarize_model

print(summarize_model("lr_titanic",cur))

#Output
coeff names: {Intercept, age, sex, family_size, embarked, fare, pclass}
coefficients: {4.494253459, -0.03180813173, -2.55322967, -0.1658014114, -0.1024176438, 0.002514827327, -0.9404607164}
std_err:      {0.5927, 0.008183, 0.1911, 0.0671, 0.1353, 0.002364, 0.1438}
z_value:      {7.583, -3.887, -13.36, -2.471, -0.7568, 1.064, -6.541}
p_value:      {3.376e-14, 0.0001014, < 1e-20, 0.01347, 0.4492, 0.2875, 6.116e-11}
Regularization method: none, lambda: 1
Number of iterations: 4, Number of skipped samples: 0, Number of processed samples: 857
Call:
logistic_reg('public.lr_titanic', 'train_titanic067', '"survived"', 'age,sex,family_size,embarked,fare,pclass'
USING PARAMETERS optimizer='newton', epsilon=1e-06, max_iterations=100, regularization='none', lambda=1, alpha=0.5)
```

### tree

```
tree(model, n=0)
```
Print the tree in the terminal using the <b>anytree</b> API. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model: </b> &#60;str&#62; <br>
		The model used to compute the tree (must be a random forest).
	<li> <b>n: </b> &#60;positive int&#62; <br>
		The tree ID.
</ul>

&#9888; <b>Be sure to have <i>anytree</i> installed in your computer and to have a folder named <i>anytree</i> where you execute the command (to draw a png of the tree, the name will be (model_name)_(input_relation)(n).png).</b> 

```
root@ubuntu:~$ pip install anytree
```

<b>Returns</b> 

An objects named column_matrix containing the tree information (the information will be stored in the data_columns attribute).  <br>

<b>Example</b> <br>

```
from vertica_ml_python import tree
from vertica_ml_python import rf_classifier

rf=rf_classifier(model_name="rf_titanic", input_relation="train_titanic067", response_column="survived", predictor_columns=["age","gender","pclass","title"], cursor=cur, max_depth=3)
print(rf.tree(n=0))

#Output
--------------------------------------------------------------------------------
Tree Id: 0
Number of Nodes: 7
Tree Depth: 3
Tree Breadth: 3
--------------------------------------------------------------------------------
+
|-- (title=Mr)
|   --- 0 (probability=0.869301)
|-- (title!=Mr)
    |-- (title=Mrs)
    |   --- 1 (probability=0.825)
    |-- (title!=Mrs)
        |-- (pclass<2.0625)
        |   --- 1 (probability=0.852941)
        |-- (pclass>=2.0625)
            --- 0 (probability=0.630952)
Tree0
NodeID      Node Depth    isLeaf    isSplitCategorical    split on   \\
1                    0         0                     1       title   \\
2                    1         1                     -           -   \\
3                    1         0                     1       title   \\
6                    2         1                     -           -   \\
7                    2         0                     0      pclass   \\
14                   3         1                     -           -   \\
15                   3         1                     -           -   \\
NodeID      threshold    leftChildID    rightChildID    prediction   \\
1                  Mr              2               3             -   \\
2                   -              -               -             0   \\
3                 Mrs              6               7             -   \\
6                   -              -               -             1   \\
7              2.0625             14              15             -   \\
14                  -              -               -             1   \\
15                  -              -               -             0   \\
NodeID      probability  
1                     -  
2              0.869301  
3                     -  
6                 0.825  
7                     -  
14             0.852941  
15             0.630952 
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/tree.png"  width="550" /></p>

## Machine Learning Models

Each machine learning model is represented by an object. This object has many methods and can sometimes call one of the ML functions described before. If it is the case, please refer directly to the function to know the parameters significations.

### Cross Validation

#### initialization

```
cross_validate(algorithm, input_relation, response_column, predictor_columns, cursor, model_name=None, fold_count=5, hyperparams=None, prediction_cutoff=0.5)
```
Performs cross validation on a learning algorithm using an input relation, and performs grid search for hyper parameters. The output is an average performance indicator of the selected algorithm. <br>

<b>Parameters</b> 

<ul>
	<li> <b>algorithm: </b> &#60;str&#62; <br>
		svm_classifier | naive_bayes | logistic_reg <br>
		The name of the training function of the algorithm. 
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		The table or view that contains the data used for training and testing.
	<li> <b>response_column: </b> &#60;str&#62; <br>
		The name of the column in the input_relation that contains the response. 
	<li> <b>predictor_columns: </b> &#60;list of str&#62; <br>
		A list of the columns in the input_relation that are passed to the algorithm as predictors.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		The database cursor.
	<li> <b>model_name: </b> &#60;str&#62;, <i>optional</i> <br>
		The name that is used to retrieve the result of the cross validation process.
	<li> <b>fold_count: </b> &#60;int&#62;, <i>optional</i> <br>
		The number of folds to split the data into.
	<li> <b>hyperparams: </b> &#60;str&#62;, <i>optional</i> <br>
		A JSON string that describes the combination of parameters for use in grid search of hyper parameters.
	<li> <b>prediction_cutoff: </b> &#60;float in [0,1]&#62;, <i>optional</i> <br>
		The cutoff threshold that is passed to the prediction stage of logistic regression. 
</ul>

<b>Example</b> <br>

```
from vml import cross_validate

cross_validate(algorithm="logistic_reg", input_relation="train_titanic067", response_column="survived", predictor_columns=["age","sex","family_size","embarked","fare","pclass"], cursor=cur)

#Output
model_type='cross_validation'
model_name='_vpython_cv_2638'
Counters:
           counter_name    counter_value  
0    accepted_row_count              881  
1    rejected_row_count                0  
2         feature_count                6  
Fold Info:
     fold_id    row_count  
0          0          160  
1          1          164  
2          2          179  
3          3          208  
4          4          170  
Details:
     fold_id    iteration_count             accuracy           error_rate  
0          0                  5              0.81875              0.18125  
1          1                  5    0.786585365853659    0.213414634146341  
2          2                  5    0.776536312849162    0.223463687150838  
3          3                  5    0.798076923076923    0.201923076923077  
4          4                  5    0.817647058823529    0.182352941176471  
Averages:
              accuracy           error_rate  
0    0.799519132120655    0.200480867879345 
The model _vpython_cv_2638 was successfully dropped.
```

#### attributes

<ul>
	<li> <b>cursor: </b>Database cursor.
	<li> <b>model_name: </b>Model name.
	<li> <b>model_type: </b>Model type (="cross_validation").
</ul>

#### methods

Cross Validation has only one method:<br>
```
cross_validate.get_model_attribute(attr_name="run_details")
```

<b>Returns</b> 

A list of two objects named column_matrix containing the roc information (the information will be stored in the data_columns attribute).  <br>

<b>Parameters</b> 

<ul>
	<li> <b>attr_name: </b> &#60;str&#62; <br>
		run_details (default) | run_average | fold_info | counters | call_string <br>
		Attribute name.
</ul>

### Kmeans

#### initialization

```
kmeans(model_name, input_relation, input_columns, num_clusters, cursor, max_iterations=10, epsilon=1e-4, init_method="kmeanspp", initial_centers=None)
```
Executes the k-means algorithm on an input table or view. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model_name: </b> &#60;str&#62; <br>
		Model name.
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		The input relation.
	<li> <b>input_columns: </b> &#60;list of str&#62; <br>
		The columns used to perform the kmeans.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		The database cursor.
	<li> <b>max_iterations: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum number of iterations the algorithm performs.
	<li> <b>epsilon: </b> &#60;positive float&#62;, <i>optional</i> <br>
		Determines whether the algorithm has converged. If, after an iteration, no component of any cluster center changes more than the value of epsilon, the algorithm has converged.
	<li> <b>init_method: </b> &#60;str&#62;, <i>optional</i> <br>
		random | kmeanspp (default) <br>
		The method used to find the initial cluster centers.
	<li> <b>initial_centers: </b> &#60;list of points&#62;, <i>optional</i> <br>
		The list of the initial cluster centers to use.
</ul>

<b>Example</b> <br>

```
from vml import kmeans

iris_kmeans=kmeans(model_name="iris_kmeans", input_relation="Iris", input_columns=["PetalLengthCm","SepalLengthCm","PetalWidthCm","SepalWidthCm"], num_clusters=3, cursor=cur, initial_centers=[(1,2,3,4),(2,3,4,5),(3,4,5,6)])

print(iris_kmeans)
iris_kmeans.cluster_SS()

#Output
model_type='kmeans'
model_name='iris_kmeans'
input_relation='Iris'
input_columns='PetalLengthCm,SepalLengthCm,PetalWidthCm,SepalWidthCm'
Clusters:
        PetalLengthCm       SepalLengthCm        PetalWidthCm   <br>
0               1.464               5.006               0.244   <br>
1    4.39354838709677    5.90161290322581    1.43387096774194   <br>
2     5.7421052631579                6.85    2.07105263157895   <br>
         SepalWidthCm  
0               3.418  
1    2.74838709677419  
2    3.07368421052632 

     Cluster SS  
0       15.2404  
1     39.820968  
2     23.879474
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/clusters_SS.png"  width="400" /></p>

#### attributes

<ul>
	<li> <b>cursor: </b>Database cursor.
	<li> <b>model_name: </b>Model name.
	<li> <b>input_relation: </b>Input Relation.
	<li> <b>input_columns: </b>Input Columns.
	<li> <b>num_clusters: </b>Number of Clusters.
	<li> <b>model_type: </b>Model type (="kmeans").
	<li> <b>model_category: </b>Model category (="clustering").
</ul>

#### methods

```
kmeans.add_to_rvd(rvd, name="kmeans_cluster"+str(np.random.randint(10000)))
# Add the prediction to the RVD
# rvd = the corresponding RVD
# name = RVC name

kmeans.converged()
# Returns if the kmeans converged

kmeans.features_importance(show=True)
# Returns the model features importance

kmeans.between_cluster_SS()
# Returns the kmeans between cluster SS

kmeans.cluster_SS(show=True, display=True)
# Returns the kmeans cluster SS
# show = print the result in the terminal
# display = display the result using matplotlib

kmeans.total_SS()
# Returns the kmeans total SS

kmeans.within_cluster_SS()
# Returns the kmeans within cluster SS
```

### Linear Regression

#### initialization

```
linear_reg(model_name, input_relation, response_column, predictor_columns, cursor, optimizer='Newton', epsilon=1e-6, max_iterations=100, regularization="None", l=0.0, alpha=0.5)
```
Executes linear regression on an input table or view. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model_name: </b> &#60;str&#62; <br>
		Model name.
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		The input relation.
	<li> <b>response_column: </b> &#60;str&#62; <br>
		The name of the column in the input_relation that represents the dependent variable, or outcome.
	<li> <b>predictor_columns: </b> &#60;list of str&#62; <br>
		A list of the columns in the input_relation that represent the independent variables for the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		The database cursor.
	<li> <b>optimizer: </b> &#60;str&#62;, <i>optional</i> <br>
		BFGS | CGD | Newton (default) <br>
		The optimizer method used to train the model. If no optimizer is set and regularization is set to L1, the default optimizer switches to CGD. 
	<li> <b>epsilon: </b> &#60;positive float&#62;, <i>optional</i> <br>
		Determines whether the algorithm has reached the specified accuracy result.
	<li> <b>max_iterations: </b> &#60;positive int&#62;, <i>optional</i> <br>
		Determines the maximum number of iterations the algorithm performs before achieving the specified accuracy result.
	<li> <b>regularization: </b> &#60;str&#62;, <i>optional</i> <br>
		L1 | L2 | ENet | None (default) <br>
		Determines the method of regularization.
	<li> <b>l: </b> &#60;positive float&#62;, <i>optional</i> <br>
		The regularization parameter value. The value must be zero or positive.
	<li> <b>alpha: </b> &#60;positive float in [0,1]&#62;, <i>optional</i> <br>
		ENet mixture parameter that defines how much L1 versus L2 regularization to provide. This argument will send a warning if it is used without ENet regularization.
</ul>

<b>Example</b> <br>

```
from vertica_ml_python import linear_reg

basketball=linear_reg(model_name="linear_reg_basketball", input_relation="basketball",  response_column="percent_succesful_field_goals", predictor_columns=["weight_pounds"], cursor=cur)
print(basketball)
basketball.plot()

#Output
model_type='linear_reg'
model_name='linear_reg_basketball'
input_relation='basketball'
response_column='percent_succesful_field_goals'
predictor_columns='weight_pounds'
regularization: none
lambda: 0.0
rejected_row_count: 0
accepted_row_count: 54
Parameters:
                            coefficient               std_error             t_value   <br>
Intercept             0.246705484199406       0.047062130975949    5.24212310584671   <br>
weight_pounds      0.000964261478009015    0.000221951360156074    4.34447203806707   <br>
                                p_value  
Intercept          2.93605818609063e-06  
weight_pounds      6.49503578237179e-05 
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/linear_reg.png"  width="550" /></p>

#### attributes

<ul>
	<li> <b>cursor: </b>Database cursor.
	<li> <b>model_name: </b>Model name.
	<li> <b>input_relation: </b>Input Relation.
	<li> <b>response_column: </b>Response Column.
	<li> <b>predictor_columns: </b>Predictor Columns.
	<li> <b>model_type: </b>Model type (="linear_reg").
	<li> <b>model_category: </b>Model category (="regression").
</ul>

#### methods

```
linear_reg.add_to_rvd(rvd, name="linear_reg_pred"+str(np.random.randint(10000)))
# Add the prediction to the RVD
# rvd = the corresponding RVD
# name = RVC name

linear_reg.details()
# Returns the model details.

linear_reg.features_importance(show=True)
# Returns the model features importance.

linear_reg.metrics()
# Returns the model metrics.

linear_reg.mse()
# Returns the model mse.

linear_reg.parameter_value(parameter_name="*", show=True)
# Returns the parameter value
# parameter_name = regularization | lambda | rejected_row_count | accepted_row_count | *
# show = Print the parameter in the Terminal

linear_reg.plot(color=None, projection=None, max_nb_points=1000)
# Plot the linear regression using matplotlib
# color = [points_color, plan_color]
# projection = project the plan in a smaller space
# max_nb_points = maximum number of points in the graph

linear_reg.rsquared()
# Returns the model rsquared.
```

### Logistic Regression

#### initialization

```
logistic_reg(model_name, input_relation, response_column, predictor_columns, cursor, optimizer='Newton', epsilon=1e-6, max_iterations=100, regularization='None', l=1, alpha=0.5)
```
Executes logistic regression on an input table or view. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model_name: </b> &#60;str&#62; <br>
		Model name.
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		The input relation.
	<li> <b>response_column: </b> &#60;str&#62; <br>
		The name of the column in the input_relation that represents the dependent variable, or outcome.
	<li> <b>predictor_columns: </b> &#60;list of str&#62; <br>
		A list of the columns in the input_relation that represent the independent variables for the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		The database cursor.
	<li> <b>optimizer: </b> &#60;str&#62;, <i>optional</i> <br>
		BFGS | CGD | Newton (default) <br>
		The optimizer method used to train the model. If no optimizer is set and regularization is set to L1, the default optimizer switches to CGD. 
	<li> <b>epsilon: </b> &#60;positive float&#62;, <i>optional</i> <br>
		Determines whether the algorithm has reached the specified accuracy result.
	<li> <b>max_iterations: </b> &#60;positive int&#62;, <i>optional</i> <br>
		Determines the maximum number of iterations the algorithm performs before achieving the specified accuracy result.
	<li> <b>regularization: </b> &#60;str&#62;, <i>optional</i> <br>
		L1 | L2 | ENet | None (default) <br>
		Determines the method of regularization.
	<li> <b>l: </b> &#60;positive float&#62;, <i>optional</i> <br>
		The regularization parameter value. The value must be zero or positive.
	<li> <b>alpha: </b> &#60;positive float in [0,1]&#62;, <i>optional</i> <br>
		ENet mixture parameter that defines how much L1 versus L2 regularization to provide. This argument will send a warning if it is used without ENet regularization.
</ul>

<b>Example</b> <br>

```
from vertica_ml_python import logistic_reg

logit=logistic_reg(model_name="lr_titanic", input_relation="train_titanic067", response_column="survived", predictor_columns=["age","sex","family_size","embarked","fare","pclass"], cursor=cur)
print(logit)

#Output
model_type='logistic_reg'
model_name='lr_titanic'
input_relation='train_titanic067'
response_column='survived'
predictor_columns='age,sex,family_size,embarked,fare,pclass'
regularization: none
lambda: 1.0
rejected_row_count: 0
accepted_row_count: 881
Parameters:
                         coefficient              std_error              t_value   \\
Intercept           5.26886364572958      0.620218968589887     8.49516688873403   \\
age              -0.0414010724097224    0.00796877387136067    -5.19541313106092   \\
sex                -2.40595338730162      0.188879068874741    -12.7380625160598   \\
family_size       -0.181861830912543     0.0672217913391124    -2.70539994977385   \\
embarked          -0.260251676377847      0.135648823577091    -1.91856935810389   \\
fare             0.00249310752912507    0.00272746881552252    0.914073706337666   \\
pclass             -1.08507579965827      0.151212578985253    -7.17583025790531   \\
                              p_value  
Intercept        1.97648714752969e-17  
age              2.04265703445367e-07  
sex              3.63305310975195e-37  
family_size       0.00682221957084204  
embarked           0.0550388566073697  
fare                 0.36067811758821  
pclass           7.18696796176092e-13 
```

#### attributes

<ul>
	<li> <b>cursor: </b>Database cursor.
	<li> <b>model_name: </b>Model name.
	<li> <b>input_relation: </b>Input Relation.
	<li> <b>response_column: </b>Response Column.
	<li> <b>predictor_columns: </b>Predictor Columns.
	<li> <b>model_type: </b>Model type (="logistic_reg").
	<li> <b>model_category: </b>Model category (="binomial").
</ul>

#### methods

```
logistic_reg.accuracy(threshold=0.5)
# Returns the model accuracy

logistic_reg.add_to_rvd(rvd, name="logistic_reg_pred"+str(np.random.randint(10000)), prediction_type='response', cutoff=0.5)
# Add the prediction to the RVD
# rvd = the corresponding RVD
# name = RVC name
# prediction_type = response (default) | probability
# cutoff = logistic regression cut-off

logistic_reg.auc()
# Returns the model auc

logistic_reg.confusion_matrix(threshold=0.5)
# Returns the model confusion matrix

logistic_reg.details()
# Returns the model details.

logistic_reg.error_rate(threshold=0.5)
# Returns the model error rate.

logistic_reg.features_importance(show=True)
# Returns the model features importance.

logistic_reg.lift_table(num_bins=100, color=["dodgerblue","#444444"], show=True, input_class=1)
# Draw model lift table.

logistic_reg.logloss()
# Returns the model logloss.

logistic_reg.parameter_value(parameter_name="*", show=True)
# Returns the parameter value
# parameter_name = regularization | lambda | rejected_row_count | accepted_row_count | *
# show = Print the parameter in the Terminal

logistic_reg.plot(marker=["o","^"], color=None, projection=None, max_nb_points=None)
# Plot the logistic regression regression using matplotlib
# marker = [0_marker, 1_marker]
# color = [0_color, 1_color, logit_color]
# projection = project the plan in a smaller space
# max_nb_points = maximum number of points in the graph

logistic_reg.roc(num_bins=100, color=["dodgerblue","#444444"], show=True)
# Draw model roc.
```

### Naive Bayes

#### initialization

```
naive_bayes(model_name, input_relation, response_column, predictor_columns, cursor, alpha=1.0)
```
Executes the Naive Bayes algorithm on an input table or view. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model_name: </b> &#60;str&#62; <br>
		Model name.
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		The input relation.
	<li> <b>response_column: </b> &#60;str&#62; <br>
		The name of the column in the input_relation that represents the dependent variable, or outcome.
	<li> <b>predictor_columns: </b> &#60;list of str&#62; <br>
		A list of the columns in the input_relation that represent the independent variables for the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		The database cursor.
	<li> <b>alpha: </b> &#60;float&#62;, <i>optional</i> <br>
		The parameter used to control Laplace smoothing. Specifies use of Laplace smoothing if the event model is categorical, multinomial, or Bernoulli.
</ul>

<b>Example</b> <br>

```
from vertica_ml_python import naive_bayes

nb=naive_bayes(model_name="nb_titanic",input_relation="train_titanic067",response_column="survived",
                   predictor_columns=["age","sex","family_size","embarked","pclass"],cursor=cur)
print(nb)

#Output
model_type='naive_bayes'
model_name='nb_titanic'
input_relation='train_titanic067'
response_column='survived'
predictor_columns='age,sex,family_size,embarked,pclass'
alpha: 1.0
rejected_row_count: 0
accepted_row_count: 881
Probabilities:
class                  value  
0          0.625425652667423  
1          0.374574347332577 
```

#### attributes

<ul>
	<li> <b>cursor: </b>Database cursor.
	<li> <b>model_name: </b>Model name.
	<li> <b>input_relation: </b>Input Relation.
	<li> <b>response_column: </b>Response Column.
	<li> <b>predictor_columns: </b>Predictor Columns.
	<li> <b>model_type: </b>Model type (="naive_bayes").
	<li> <b>model_category: </b>Model category (="binomial"/"multinomial").
</ul>

#### methods

```
naive_bayes.accuracy(threshold=0.5, input_class=None)
# Returns the model accuracy

naive_bayes.add_to_rvd(rvd, name="naive_bayes_pred"+str(np.random.randint(10000)), prediction_type='response', input_class=None)
# Add the prediction to the RVD
# rvd = the corresponding RVD
# name = RVC name
# prediction_type = response (default) | probability
# input_class = The class used when prediction_type="probability"

naive_bayes.auc(input_class=None)
# Returns the model auc

naive_bayes.confusion_matrix(threshold=0.5, input_class=None)
# Returns the model confusion matrix

naive_bayes.details()
# Returns the model details.

naive_bayes.error_rate(threshold=0.5, input_class=None)
# Returns the model error rate.

naive_bayes.lift_table(num_bins=100, color=["dodgerblue","#444444"], show=True, input_class=None)
# Draw the model lift table.

naive_bayes.logloss()
# Returns the model logloss.

naive_bayes.parameter_value(parameter_name="*", show=True)
# Returns the parameter value
# parameter_name = alpha | rejected_row_count | accepted_row_count | *
# show = Print the parameter in the Terminal

naive_bayes.roc(num_bins=100, color=["dodgerblue","#444444"], show=True, input_class=None)
# Draw the model roc.
```

### Random Forest Classifier

#### initialization

```
rf_classifier(model_name, input_relation, response_column, predictor_columns, cursor, ntree=20, mtry=None, sampling_size=0.632, max_depth=5, max_breadth=32, min_leaf_size=1, min_info_gain=0.0, nbins=32)
```
Trains a random forest model for classification on an input table or view. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model_name: </b> &#60;str&#62; <br>
		The model name. 
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		The table or view that contains the training samples. 
	<li> <b>response_column: </b> &#60;list of str&#62; <br>
		The name of the column in input_relation that represents the dependent variable.
	<li> <b>predictor_columns: </b> &#60;list of str&#62; <br>
		The list of the columns in the input_relation that represent the independent variables for the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		The database cursor.
	<li> <b>ntree: </b> &#60;positive int&#62;, <i>optional</i> <br>
		Number of trees.
	<li> <b>mtry: </b> &#60;positive int&#62;, <i>optional</i> <br>
		A positive integer number that indicates the number of features to be considered at the split of a tree node. 
	<li> <b>sampling_size: </b> &#60;float in [0,1]&#62;, <i>optional</i> <br>
		A number that indicates what portion of the input data set will randomly be picked for training each tree.
	<li> <b>max_depth: </b> &#60;int in [1,100]&#62;, <i>optional</i> <br>
		A positive integer number that specifies the maximum depth for growing each tree. 
	<li> <b>max_breadth: </b> &#60;int in [1,1e9]&#62;, <i>optional</i> <br>
		A positive integer number that specifies the maximum number of leaf nodes a tree in the forest can have. 
	<li> <b>min_leaf_size: </b> &#60;int in [1,1e6]&#62;, <i>optional</i> <br>
		A positive integer number that specifies the minimum samples each branch must have after splitting a node. A split that causes fewer remaining samples will be discarded. 
	<li> <b>min_info_gain: </b> &#60;float in [0,1]&#62;, <i>optional</i> <br>
		A non-negative number. Any split with information gain less than this threshold will be discarded. 
	<li> <b>nbins: </b> &#60;int in [2,1000]&#62;, <i>optional</i> <br>
		A positive integer number that indicates the number of bins to use for continuous features. 
</ul>

<b>Example</b> <br>

```
from vertica_ml_python import rf_classifier

rf=rf_classifier(model_name="rf_titanic", input_relation="train_titanic067", response_column="survived", predictor_columns=["age","sex","family_size","embarked","pclass","name"], cursor=cur)

#Output
model_type='rf_classifier'
model_name='rf_titanic'
input_relation='train_titanic067'
response_column='survived'
predictor_columns='age,sex,family_size,embarked,pclass,name'
tree_count: 20
rejected_row_count: 2
accepted_row_count: 897
column                      type  
age                        float  
sex              char or varchar  
family_size                  int  
embarked         char or varchar  
pclass                       int  
name             char or varchar 
```

#### attributes

<ul>
	<li> <b>cursor: </b>Database cursor.
	<li> <b>model_name: </b>Model name.
	<li> <b>input_relation: </b>Input Relation.
	<li> <b>response_column: </b>Response Column.
	<li> <b>predictor_columns: </b>Predictor Columns.
	<li> <b>model_type: </b>Model type (="rf_classifier").
	<li> <b>model_category: </b>Model category (="binomial"/"multinomial").
</ul>

#### methods

```
rf_classifier.accuracy(threshold=0.5, input_class=None)
# Returns the model accuracy

rf_classifier.add_to_rvd(rvd, name="rf_classifier_pred"+str(np.random.randint(10000)), prediction_type='response', input_class=None)
# Add the prediction to the RVD
# rvd = the corresponding RVD
# name = RVC name
# prediction_type = response (default) | probability
# input_class = The class used when prediction_type="probability"

rf_classifier.auc(input_class=None)
# Returns the model auc

rf_classifier.confusion_matrix(threshold=0.5, input_class=None)
# Returns the model confusion matrix

rf_classifier.details()
# Returns the model details.

rf_classifier.error_rate(threshold=0.5, input_class=None)
# Returns the model error rate.

rf_classifier.features_importance(show=True)
# /!\ Coming Soon: Returns the model features importance.

rf_classifier.lift_table(num_bins=100, color=["dodgerblue","#444444"], show=True, input_class=None)
# Draw the model lift table.

rf_classifier.logloss()
# Returns the model logloss.

rf_classifier.parameter_value(parameter_name="*", show=True)
# Returns the parameter value
# parameter_name = tree_count | rejected_row_count | accepted_row_count | *
# show = Print the parameter in the Terminal

rf_classifier.roc(num_bins=100, color=["dodgerblue","#444444"], show=True, input_class=None)
# Draw the model roc.

rf_classifier.tree(n=0)
# Print the Tree with the corresponding ID.
```

### Random Forest Regressor

#### initialization

```
rf_regressor(model_name, input_relation, response_column, predictor_columns, cursor, ntree=20, mtry=None, sampling_size=0.632, max_depth=5, max_breadth=32, min_leaf_size=1, min_info_gain=0.0, nbins=32)
```
Trains a random forest model for regression on an input table or view.  <br>

<b>Parameters</b> 

<ul>
	<li> <b>model_name: </b> &#60;str&#62; <br>
		The model name. 
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		The table or view that contains the training samples. 
	<li> <b>response_column: </b> &#60;list of str&#62; <br>
		The name of the column in input_relation that represents the dependent variable.
	<li> <b>predictor_columns: </b> &#60;list of str&#62; <br>
		The list of the columns in the input_relation that represent the independent variables for the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		The database cursor.
	<li> <b>ntree: </b> &#60;positive int&#62;, <i>optional</i> <br>
		Number of trees.
	<li> <b>mtry: </b> &#60;positive int&#62;, <i>optional</i> <br>
		A positive integer number that indicates the number of features to be considered at the split of a tree node. 
	<li> <b>sampling_size: </b> &#60;float in [0,1]&#62;, <i>optional</i> <br>
		A number that indicates what portion of the input data set will randomly be picked for training each tree.
	<li> <b>max_depth: </b> &#60;int in [1,100]&#62;, <i>optional</i> <br>
		A positive integer number that specifies the maximum depth for growing each tree. 
	<li> <b>max_breadth: </b> &#60;int in [1,1e9]&#62;, <i>optional</i> <br>
		A positive integer number that specifies the maximum number of leaf nodes a tree in the forest can have. 
	<li> <b>min_leaf_size: </b> &#60;int in [1,1e6]&#62;, <i>optional</i> <br>
		A positive integer number that specifies the minimum samples each branch must have after splitting a node. A split that causes fewer remaining samples will be discarded. 
	<li> <b>min_info_gain: </b> &#60;float in [0,1]&#62;, <i>optional</i> <br>
		A non-negative number. Any split with information gain less than this threshold will be discarded. 
	<li> <b>nbins: </b> &#60;int in [2,1000]&#62;, <i>optional</i> <br>
		A positive integer number that indicates the number of bins to use for continuous features. 
</ul>

<b>Example</b> <br>

```
from vertica_ml_python import rf_regressor

rf_basketball=rf_regressor(model_name="rf_basketball", input_relation="basketball_temp", response_column="percent_succesful_field_goals", predictor_columns=["weight_pounds"], cursor=cur)
print(rf_basketball)

#Output
model_type='rf_regressor'
model_name='rf_basketball'
input_relation='basketball_temp'
response_column='percent_succesful_field_goals'
predictor_columns='weight_pounds'
tree_count: 20
rejected_row_count: 0
accepted_row_count: 54
column              type  
weight_pounds      float 
```

#### attributes

<ul>
	<li> <b>cursor: </b>Database cursor.
	<li> <b>model_name: </b>Model name.
	<li> <b>input_relation: </b>Input Relation.
	<li> <b>response_column: </b>Response Column.
	<li> <b>predictor_columns: </b>Predictor Columns.
	<li> <b>model_type: </b>Model type (="rf_regressor").
	<li> <b>model_category: </b>Model category (="regression").
</ul>

#### methods

```
rf_regressor.add_to_rvd(rvd, name="rf_regressor_pred"+str(np.random.randint(10000)))
# Add the prediction to the RVD
# rvd = the corresponding RVD
# name = RVC name

rf_regressor.details()
# Returns the model details.

rf_regressor.features_importance(show=True)
# /!\ Coming Soon: Returns the model features importance.

rf_regressor.metrics()
# Returns the model metrics.

rf_regressor.mse()
# Returns the model mse.

rf_regressor.parameter_value(parameter_name="*", show=True)
# Returns the parameter value
# parameter_name = tree_count | rejected_row_count | accepted_row_count | *
# show = Print the parameter in the Terminal

rf_regressor.rsquared()
# Returns the model rsquared.

rf_regressor.tree(n=0)
# Print the Tree with the corresponding ID.
```

### SVM Classifier

#### initialization

```
svm_classifier(model_name, input_relation, response_column, predictor_columns, cursor, C=1.0, epsilon=1e-3, max_iterations=100)
```
Trains the SVM model on an input table or view. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model_name: </b> &#60;str&#62; <br>
		The model name. 
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		The table or view that contains the training samples. 
	<li> <b>response_column: </b> &#60;list of str&#62; <br>
		The name of the column in input_relation that represents the dependent variable.
	<li> <b>predictor_columns: </b> &#60;list of str&#62; <br>
		The list of the columns in the input_relation that represent the independent variables for the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		The database cursor.
	<li> <b>C: </b> &#60;positive float&#62;, <i>optional</i> <br>
		Sets the weight for misclassification cost. The algorithm minimizes the regularization cost and the misclassification cost.
	<li> <b>epsilon: </b> &#60;positive float&#62;, <i>optional</i> <br>
		Used to control accuracy. 
	<li> <b>max_iterations: </b> &#60;positive int&#62;, <i>optional</i> <br>
		Determines the maximum number of iterations that the algorithm performs before achieving the specified accuracy result.  
</ul>

<b>Example</b> <br>

```
from vertica_ml_python import svm_classifier

svm_iris=svm_classifier(model_name="svm_iris", input_relation="iris_temp", response_column="Species_Iris_setosa", predictor_columns=["PetalLengthCm","SepalLengthCm",], cursor=cur)
print(svm_iris)
svm_iris.plot()

#Output
model_type='svm_classifier'
model_name='svm_iris'
input_relation='iris_temp'
response_column='Species_Iris_setosa'
predictor_columns='PetalLengthCm,SepalLengthCm'
iteration_count: 6
rejected_row_count: 0
accepted_row_count: 150
Parameters:
                         coefficient  
Intercept           0.22005691793408  
petallengthcm      -1.21492250709494  
sepallengthcm      0.563205058441283 
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/svm_classifier.png"  width="550" /></p>

#### attributes

<ul>
	<li> <b>cursor: </b>Database cursor.
	<li> <b>model_name: </b>Model name.
	<li> <b>input_relation: </b>Input Relation.
	<li> <b>response_column: </b>Response Column.
	<li> <b>predictor_columns: </b>Predictor Columns.
	<li> <b>model_type: </b>Model type (="svm_classifier").
	<li> <b>model_category: </b>Model category (="binomial").
</ul>

#### methods

```
svm_classifier.accuracy(threshold=0.5)
# Returns the model accuracy

svm_classifier.add_to_rvd(rvd, name="svm_classifier_pred"+str(np.random.randint(10000)))
# Add the prediction to the RVD
# rvd = the corresponding RVD
# name = RVC name

svm_classifier.auc()
# Returns the model auc

svm_classifier.confusion_matrix()
# Returns the model confusion matrix

svm_classifier.details()
# Returns the model details.

svm_classifier.error_rate()
# Returns the model error rate.

svm_classifier.features_importance(show=True, with_intercept=False)
# Returns the model features importance.

svm_classifier.lift_table(num_bins=100, color=["dodgerblue","#444444"], show=True)
# Draw model lift table.

svm_classifier.logloss()
# Returns the model logloss.

svm_classifier.parameter_value(parameter_name="*", show=True)
# Returns the parameter value
# parameter_name = iteration_count | rejected_row_count | accepted_row_count | *
# show = Print the parameter in the Terminal

svm_classifier.plot(marker=["o","^"], color=None, projection=None, max_nb_points=None)
# Plot the logistic regression regression using matplotlib
# marker = [0_marker, 1_marker]
# color = [0_color, 1_color, logit_color]
# projection = project the plan in a smaller space
# max_nb_points = maximum number of points in the graph

svm_classifier.roc(color=["dodgerblue","#444444"], show=True)
# Draw model roc.
```

### SVM Regressor

#### initialization

```
svm_regressor(model_name, input_relation, response_column, predictor_columns, cursor, C=1.0, epsilon=1e-3, max_iterations=100)
```
Trains the SVM model on an input table or view. <br>

<b>Parameters</b> 

<ul>
	<li> <b>model_name: </b> &#60;str&#62; <br>
		The model name. 
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		The table or view that contains the training samples. 
	<li> <b>response_column: </b> &#60;list of str&#62; <br>
		The name of the column in input_relation that represents the dependent variable.
	<li> <b>predictor_columns: </b> &#60;list of str&#62; <br>
		The list of the columns in the input_relation that represent the independent variables for the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		The database cursor.
	<li> <b>C: </b> &#60;positive float&#62;, <i>optional</i> <br>
		Sets the weight for misclassification cost. The algorithm minimizes the regularization cost and the misclassification cost.
	<li> <b>epsilon: </b> &#60;positive float&#62;, <i>optional</i> <br>
		Used to control accuracy. 
	<li> <b>max_iterations: </b> &#60;positive int&#62;, <i>optional</i> <br>
		Determines the maximum number of iterations that the algorithm performs before achieving the specified accuracy result.  
</ul>

<b>Example</b> <br>

```
from vertica_ml_python import svm_regressor

svm_basketball=svm_regressor(model_name="svm_reg_basketball",input_relation="basketball", response_column="percent_succesful_field_goals", predictor_columns=["weight_pounds"], cursor=cur)
print(svm_basketball)
svm_basketball.plot()

#Output
model_type='svm_regressor'
model_name='svm_reg_basketball'
input_relation='basketball'
response_column='percent_succesful_field_goals'
predictor_columns='weight_pounds'
iteration_count: 39
rejected_row_count: 0
accepted_row_count: 54
Parameters:
                            coefficient  
Intercept          1.06783202914075e-05  
weight_pounds       0.00214424218188763 
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/svm_reg.png"  width="550" /></p>

#### attributes

<ul>
	<li> <b>cursor: </b>Database cursor.
	<li> <b>model_name: </b>Model name.
	<li> <b>input_relation: </b>Input Relation.
	<li> <b>response_column: </b>Response Column.
	<li> <b>predictor_columns: </b>Predictor Columns.
	<li> <b>model_type: </b>Model type (="svm_regressor").
	<li> <b>model_category: </b>Model category (="regression").
</ul>

#### methods

```
svm_regressor.add_to_rvd(rvd, name="svm_regressor_pred"+str(np.random.randint(10000)))
# Add the prediction to the RVD
# rvd = the corresponding RVD
# name = RVC name

svm_regressor.details()
# Returns the model details.

svm_regressor.features_importance(show=True)
# Returns the model features importance.

svm_regressor.metrics()
# Returns the model metrics.

svm_regressor.mse()
# Returns the model mse.

svm_regressor.parameter_value(parameter_name="*", show=True)
# Returns the parameter value
# parameter_name = iteration_count | rejected_row_count | accepted_row_count | *
# show = Print the parameter in the Terminal

svm_regressor.plot(color=None, projection=None, max_nb_points=1000)
# Plot the svm regression using matplotlib
# color = [points_color, plan_color]
# projection = project the plan in a smaller space
# max_nb_points = maximum number of points in the graph

svm_regressor.rsquared()
# Returns the model rsquared.
```