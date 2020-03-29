- [vertica_ml_python.learn.cluster](#vertica_ml_pythonlearncluster)
  * [DBSCAN](#DBSCAN)
  * [KMeans](#KMeans)
- [vertica_ml_python.learn.datasets](#vertica_ml_pythonlearndatasets)
  * [load_amazon](#load_amazon)
  * [load_iris](#load_iris)
  * [load_smart_meters](#load_smart_meters)
  * [load_titanic](#load_titanic)
  * [load_winequality](#load_winequality)
- [vertica_ml_python.learn.decomposition](#vertica_ml_pythonlearndecomposition)
  * [PCA](#PCA)
  * [SVD](#SVD)
- [vertica_ml_python.learn.ensemble](#vertica_ml_pythonlearnensemble)
  * [RandomForestClassifier](#RandomForestClassifier)
  * [RandomForestRegressor](#RandomForestRegressor)
- [vertica_ml_python.learn.linear_model](#vertica_ml_pythonlearnlinear_model)
  * [LinearRegression](#LinearRegression)
  * [ElasticNet](#ElasticNet)
  * [Lasso](#Lasso)
  * [LogisticRegression](#LogisticRegression)
  * [Ridge](#Ridge)
- [vertica_ml_python.learn.metrics](#vertica_ml_pythonlearnmetrics)
  * Regression:
  * [explained_variance](#explained_variance)
  * [max_error](#max_error)
  * [median_absolute_error](#median_absolute_error)
  * [mean_absolute_error](#mean_absolute_error)
  * [mean_squared_error](#mean_squared_error)
  * [mean_squared_log_error](#mean_squared_log_error)
  * [regression_report](#regression_report)
  * [r2_score](#r2_score)
  * Classification:
  * [accuracy_score](#accuracy_score)
  * [auc](#auc)
  * [classification_report](#classification_report)
  * [confusion_matrix](#confusion_matrix)
  * [critical_success_index](#critical_success_index)
  * [f1_score](#f1_score)
  * [informedness](#informedness)
  * [log_loss](#log_loss)
  * [markedness](#markedness)
  * [matthews_corrcoef](#matthews_corrcoef)
  * [multilabel_confusion_matrix](#multilabel_confusion_matrix)
  * [negative_predictive_score](#negative_predictive_score)
  * [prc_auc](#prc_auc)
  * [precision_score](#precision_score)
  * [recall_score](#recall_score)
  * [specificity_score](#specificity_score)
- [vertica_ml_python.learn.model_selection](#vertica_ml_pythonlearnmodel_selection)
  * [best_k](#best_k)
  * [cross_validate](#cross_validate)
  * [train_test_split](#train_test_split)
- [vertica_ml_python.learn.naive_bayes](#vertica_ml_pythonlearnnaive_bayes)
  * [MultinomialNB](#MultinomialNB)
- [vertica_ml_python.learn.neighbors](#vertica_ml_pythonlearnneighbors)
  * [KNeighborsClassifier](#KNeighborsClassifier)
  * [KNeighborsRegressor](#KNeighborsRegressor)
  * [NearestCentroid](#NearestCentroid)
  * [LocalOutlierFactor](#LocalOutlierFactor)
- [vertica_ml_python.learn.plot](#vertica_ml_pythonlearnplot)
  * [elbow](#elbow)
  * [lift_chart](#lift_chart)
  * [prc_curve](#prc_curve)
  * [roc_curve](#roc_curve)
- [vertica_ml_python.learn.preprocessing](#vertica_ml_pythonlearnpreprocessing)
  * [Balance](#Balance)
  * [CountVectorizer](#CountVectorizer)
  * [Normalizer](#Normalizer)
  * [OneHotEncoder](#OneHotEncoder)
- [vertica_ml_python.learn.svm](#vertica_ml_pythonlearnsvm)
  * [LinearSVC](#LinearSVC)
  * [LinearSVR](#LinearSVR)
- [vertica_ml_python.learn.tree](#vertica_ml_pythonlearntree)
  * [DecisionTreeClassifier](#DecisionTreeClassifier)
  * [DecisionTreeRegressor](#DecisionTreeRegressor)
  * [DummyTreeClassifier](#DummyTreeClassifier)
  * [DummyTreeRegressor](#DummyTreeRegressor)

# vertica_ml_python.learn

This part of the API was built to apply Highly Distributed and Scalable Machine Learning directly on the data. Many algorithms are available and many metrics are very useful to evaluate precisely the efficiency and performance of the created models. Some models are built-in Vertica functions (Highly Distributed and Highly Scalable) and others are based on SQL code generation. In the different sections some of the algorithms methods parameters could be undefined because of the repetitiveness of the process. We will always use the following notations:
<ul>
	<li> <b>X</b> <str>: List of the predictors columns.
	<li> <b>y</b> or <b>y_true</b> <str>: Response column.
	<li> <b>y_score</b> <str>: Prediction.
	<li> <b>input_relation</b> <str>: Input relation used to train the model.
	<li> <b>test_relation</b> <str>: Relation used to test the model. If it is empty, the train relation is used as test.
	<li> <b>vdf</b> <object>: A Virtual Dataframe.
	<li> <b>method</b> <str>: The method to compute the score, it must be in [accuracy | auc | prc_auc | best_cutoff | recall | precision | log_loss | negative_predictive_value | specificity | mcc | informedness | markedness | critical_success_index] for classification and in [r2 | mae (mean absolute error) | mse (mean squared error) | msle (mean squared log error) | max (max error) | median (median absolute error) | var (explained variance)] for regression.
	<li> <b>cutoff</b> <float>: Prediction threshold in the case of binary classification. It must be in ]0,1[
	<li> <b>pos_label</b> <str or int>: Main class in the prediction (the positive class), the other classes will be seen as negative.
	<li> <b>labels</b> <list>: Labels to consider during the computation.
	<li> <b>tree_id</b> <int>: The tree ID in case of multi-tree models.
</ul>

All the objects will have all its parameters stored as attribute. For example, it is possible to change the test relation anytime by changing the <b>test_relation</b> attribute.

## vertica_ml_python.learn.cluster

### DBSCAN

Create a DBSCAN object by using the DBSCAN algorithm as defined by Martin Ester, Hans-Peter Kriegel, Jorg Sander and Xiaowei Xu. This object is using pure SQL to compute all the distances and neighbors. It is also using Python to compute the cluster propagation (non scalable phase). This model is using CROSS JOIN and may be really expensive in some cases. It will index all the elements of the table in order to be optimal (the CROSS JOIN will happen only with IDs which are integers). As DBSCAN is using the p-distance, it is highly sensible to un-normalized data. However, DBSCAN is really robust to outliers and can find non-linear clusters. It is a very powerful algorithm for outliers detection and clustering. <br>

<b>initialization</b> 

```python
class DBSCAN(name: str, 
	     cursor, 
	     eps: float = 0.5,
	     min_samples: int = 5,
	     p: int = 2)
```

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the relation created after fitting the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>eps: </b> &#60;float&#62;, optional <br>
		The radius of a neighborhood with respect to some point.
	<li> <b>min_samples: </b> &#60;int&#62;, optional <br>
		 Minimum number of points required to form a dense region.
	<li> <b>p: </b> &#60;int&#62;, optional <br>
		 The p corresponding to the one of the p-distance (distance metric used during the model computation).
</ul>

<b>Methods</b>
 
The DBSCAN object has four main methods:
 
 ```python
# Fit the model with the input columns
def fit(self, input_relation: str, X: list, key_columns: list = [], index = "") 

# Print the model information
def info(self)

# Plot the model (only possible if the number of columns <= 3)
def plot(self)

# Create a vDataframe using the final relation
def to_vdf(self)
```

The index parameter (name of the primary key column in the relation) of the 'fit' method is very important as without it an indexed copy of the main relation will be created (it could be really expensive). It is highly recommended to have a primary key column in the main table to avoid unnecessary computations.

<b>Attributes</b>

The DBSCAN object has two main attributes:

```python
self.n_cluster # Number of clusters
self.n_noise # Number of elements considered as noise by the algorithm
```

<b>Example</b> 

```python
from vertica_ml_python import vDataframe
from vertica_ml_python.learn.cluster import DBSCAN

# Building a normalized relation of the features, we will use
titanic = vDataframe("titanic", cur)
# We will use a sample of the data in order to have a beautiful plot
titanic.main_relation += " TABLESAMPLE(10)" 
titanic = titanic.select(["fare", "age"])
titanic.normalize()
titanic.to_db("titanic_normalize")

# We can build the model
model = DBSCAN("dbscan_titanic", cur)
model.fit("titanic_normalize", ["fare", "age"])

# We can see the different information relative to the model
model.info()

# Output
DBSCAN was successfully achieved by building 3 cluster(s) and by identifying 21 elements as noise.
If you are not happy with the result, do not forget to normalize the data before applying DBSCAN. As this algorithm is using the p-distance, it is really sensible to the data distribution.

# And Plot the model
model.plot()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/DBSCAN.png" width="400" /></p>

### KMeans

Create a KMEANS object by using the Vertica Highly Distributed and Scalable KMEANS directly on the data.

<b>initialization</b>

```python
class KMEANS(name: str,
	     cursor,
	     n_cluster: int = 8,
	     init = "kmeanspp",
	     max_iter: int = 300,
	     tol: float = 1e-4)
```

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the the model. The model is stored in the DB.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>n_cluster: </b> &#60;int&#62;, optional <br>
		Number of clusters.
	<li> <b>init: </b> &#60;str or list&#62;, optional <br>
		 The method used to find the initial cluster centers. The method can be in [random | kmeanspp]. <br>
		 It can be also a list with the initial cluster centers to use.
	<li> <b>max_iter: </b> &#60;int&#62;, optional <br>
		 The maximum number of iterations the algorithm performs.
	<li> <b>tol: </b> &#60;float&#62;, optional <br>
		 Determines whether the algorithm has converged. The algorithm is considered converged after no center has moved more than a distance of 'tol' from the previous iteration. 
</ul>

<b>Methods</b>
 
 The KMeans object has four main methods:
 
 ```python
# Add the cluster prediction in a vDataframe
def add_to_vdf(self, vdf, name: str = "")

# Drop the model
def drop(self)

# Fit the model with the input columns
def fit(self, input_relation: str, X: list) 

# Plot the model (only possible if the number of columns <= 3)
def plot(self)
```

<b>Attributes</b>

The KMEANS object has two main attributes:

```python
self.cluster_centers # Position of the cluster centers
self.metrics # Different metrics to evaluate the model
```

<b>Example</b> 

```python
from vertica_ml_python.learn.cluster import KMeans

# We can build the model
model = KMeans("kmeans_iris", cur, n_cluster = 3)
model.fit("iris", ["PetalLengthCm", "SepalLengthCm"])

# We can see the different metrics relative to the model
model.metrics

# Output
                                                      value  
Between-Cluster Sum of Squares                    512.23072  
Total Sum of Squares                              566.03207  
Total Within-Cluster Sum of Squares               53.801351  
Between-Cluster SS / Total SS            0.9049499969144859  
converged                                              True

# And Plot the model
model.plot()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/KMEANS.png" width="400" /></p>

## vertica_ml_python.learn.datasets

Many datasets are available to learn some Data Science basics or to test the API. These functions will store the data in the DB using the specific schema and table name.

### load_amazon

```python
load_amazon(cursor, schema: str = 'public', name = 'amazon')
```
Load and store the Amazon Dataset (Time Series and Regression).

### load_iris

```python
load_iris(cursor, schema: str = 'public', name = 'iris')
```
Load and store the Iris Dataset (Classification, Regression and Clustering).

### load_smart_meters

```python
load_smart_meters(cursor, schema: str = 'public', name = 'smart_meters')
```
Load and store the Iris Dataset Smart Meter Dataset (Time series and Clustering).

### load_titanic

```python
load_titanic(cursor, schema: str = 'public', name = 'titanic')
```

Load and store the Titanic Dataset (Classification and Regression).

### load_winequality

```python
load_winequality(cursor, schema: str = 'public', name = 'winequality')
```

Load and store the Wine Quality Dataset (Classification and Regression).

## vertica_ml_python.learn.decomposition

### PCA

Create a PCA object by using the Vertica Highly Distributed and Scalable PCA on the data.

<b>initialization</b>

```python
class PCA(name: str,
	  cursor,
	  n_components: int = 0,
          scale: bool = False, 
	  method: str = "Lapack")
```

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>n_components: </b> &#60;int&#62;, optional <br>
		 The number of components to keep in the model. If this value is not provided, all components are kept. The maximum number of components is the number of non-zero singular values returned by the internal call to SVD. This number is less than or equal to SVD (number of columns, number of rows). 
	<li> <b>scale: </b> &#60;bool&#62;, optional <br>
		 A Boolean value that specifies whether to standardize the columns during the preparation step: If true use a correlation matrix instead of a covariance matrix.
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		 The method used to calculate PCA, can be set to LAPACK. 
</ul>

<b>Methods</b>
 
 The PCA object has 3 methods:
 
 ```python
# Drop the model from the DB
def drop(self)

# Fit the model with the input columns
def fit(self, input_relation: str, X: list)

# Build a vdf from the output relation
def to_vdf(self, n_components: int = 0,  cutoff: float = 1, key_columns: list = [], inverse: bool = False)
```

<b>Attributes</b>

The PCA object has only 3 attributes:

```python
self.components # The principal components
self.explained_variance # The information about singular values found.
self.mean # The information about columns from the input relation used for creating the PCA model
```

<b>Example</b> 

```python
from vertica_ml_python.learn.decomposition import PCA

# We can build the model
model = PCA("pca_iris", cur)
model.fit("iris", ["SepalLengthCm", "SepalWidthCm", "PetalWidthCm", "PetalLengthCm"])

# We can evaluate the model
model.explained_variance

# Output
                       value    explained_variance   
1           2.05544174529956     0.924616207174268   
2          0.492182457659266    0.0530155678505349   
3          0.280221177097938    0.0171851395250067   
4          0.153892907978245    0.0051830854501896   
           accumulated_explained_variance  
1                       0.924616207174268  
2                       0.977631775024804  
3                        0.99481691454981

# We can export the model
model.to_vdf(n_components = 2)

# Output
                  col1                  col2  
0    -2.68420712510395     0.326607314764391  
1    -2.71539061563413    -0.169556847556024  
2    -2.88981953961792    -0.137345609605025  
3    -2.74643719730873    -0.311124315751989  
4    -2.72859298183131     0.333924563568457  
...                ...                   ...  
Name: pca_table_iris, Number of rows: 150, Number of columns: 2
```

### SVD

Create a SVD object by using the Vertica Highly Distributed and Scalable SVD on the data.

<b>initialization</b>

```python
class SVD(name: str,
	  cursor,
          n_components: int = 0,
	  method: str = "Lapack")
```

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>n_components: </b> &#60;int&#62;, optional <br>
		 The number of components to keep in the model. If this value is not provided, all components are kept. The maximum number of components is the number of non-zero singular values returned by the internal call to SVD. This number is less than or equal to SVD (number of columns, number of rows). 
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		 The method used to calculate SVD, can be set to LAPACK. 
</ul>

<b>Methods</b>
 
 The SVD object has 3 methods:
 
 ```python
# Drop the model from the DB
def drop(self)

# Fit the model with the input columns
def fit(self, input_relation: str, X: list)

# Build a vdf from the output relation
def to_vdf(self, n_components: int = 0,  cutoff: float = 1, key_columns: list = [], inverse: bool = False)
```

<b>Attributes</b>

The SVD object has only 2 attributes:

```python
self.singular_values # The right singular vectors.
self.explained_variance # The information about singular values found.
```

<b>Example</b> 

```python
from vertica_ml_python.learn.decomposition import SVD

# We can build the model
model = SVD("svd_iris", cur)
model.fit("iris", ["SepalLengthCm", "SepalWidthCm", "PetalWidthCm", "PetalLengthCm"])

# We can evaluate the model
model.explained_variance

# Output
                      value      explained_variance   
1          95.9506675123581       0.965429688562226   
2          17.7229532787505      0.0329379703572465   
3          3.46929666441398     0.00126213998717665   
4          1.87891236262158    0.000370201093350833   
           accumulated_explained_variance  
1                       0.965429688562226  
2                       0.998367658919472  
3                       0.999629798906649  
4                                     1.0

# We can export the model
model.to_vdf(n_components = 2)

# Output
                   col1                  col2  
0    0.0616171171531346    -0.129969428300603  
1    0.0580722976924328    -0.111371451741922  
2    0.0567633851673065    -0.118294769303341  
3    0.0566543139689709    -0.105607729117619  
4    0.0612300644170471     -0.13143114177406  
...                 ...                   ...  
Name: svd_table_iris, Number of rows: 150, Number of columns: 2
```

## vertica_ml_python.learn.ensemble

### RandomForestClassifier

Create a RandomForestClassifier object by using the Vertica Highly Distributed and Scalable Random Forest on the data.

<b>initialization</b>

```python
class RandomForestClassifier(name: str,
		             cursor,
		             n_estimators: int = 10,
		             max_features = "auto",
		             max_leaf_nodes: int = 1e9, 
		             sample: float = 0.632, 
		             max_depth: int = 5,
		             min_samples_leaf: int = 1,
		             min_info_gain: float = 0.0,
		             nbins: int = 32)
```

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the the model. The model is stored in the DB.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>n_estimators: </b> &#60;int&#62;, optional <br>
		 The number of trees in the forest, an integer between 0 and 1000, inclusive.
	<li> <b>max_features: </b> &#60;int&#62;, optional <br>
		 The number of randomly chosen features from which to pick the best feature to split on a given tree node. If this parameter is equal to "auto", it will be equal to the square root of the total number of predictors.
	<li> <b>max_leaf_nodes: </b> &#60;int&#62;, optional <br>
		 The maximum number of leaf nodes a tree in the forest can have, an integer between 1 and 1e9, inclusive.
	<li> <b>sample: </b> &#60;float&#62;, optional <br>
		The portion of the input data set that is randomly picked for training each tree, a FLOAT between 0.0 and 1.0, inclusive. 
	<li> <b>max_depth: </b> &#60;int&#62;, optional <br>
		The maximum depth for growing each tree, an integer between 1 and 100, inclusive.
	<li> <b>min_samples_leaf: </b> &#60;int&#62;, optional <br>
		The minimum number of samples each branch must have after splitting a node, an integer between 1 and 1e6, inclusive. A split that causes fewer remaining samples is discarded. 
	<li> <b>min_info_gain: </b> &#60;float&#62;, optional <br>
		The minimum threshold for including a split, a FLOAT between 0.0 and 1.0, inclusive. A split with information gain less than this threshold is discarded. 
	<li> <b>nbins: </b> &#60;int&#62;, optional <br>
		The number of bins to use for continuous features, an integer between 2 and 1000, inclusive.
</ul>

<b>Methods</b>
 
 The RandomForestClassifier object has many methods:
 
 ```python
# Add the RF prediction in a vDataframe
def add_to_vdf(self, vdf, name: str = "", cutoff: float = 0.5)

# Compute different metrics to evaluate the model
def classification_report(self, cutoff: float = 0.5, labels = [])

# Draw the confusion matrix of the model
def confusion_matrix(self, pos_label = None, cutoff: float = 0.5)

# Save a table or a view in the DB corresponding to the model predictions for all the classes
def deploy_to_DB(self, name: str, view: bool = True, cutoff = -1, all_classes: bool = False)

# Drop the model from the DB
def drop(self)

# Export the selected tree to the graphviz format
def export_graphviz(self, tree_id: int = 0)

# Compute and plot the feature importance
def features_importance(self)

# Fit the model with the input columns
def fit(self, input_relation: str, X: list, y: str, test_relation: str = "")

# Returns a tablesample of the selected tree
def get_tree(self, tree_id: int = 0)

# Draw the Lift Chart
def lift_chart(self, pos_label = None)

# Plot the selected tree
def plot_tree(self, tree_id: int = 0, pic_path: str = "")

# Draw the PRC Curve
def prc_curve(self, pos_label = None)

# Draw the ROC Curve
def roc_curve(self, pos_label = None)

# Compute the selected metric
def score(self, pos_label = None, cutoff: float = 0.5, method: str = "accuracy")
```

<b>Attributes</b>

The RandomForestClassifier object has only one attribute:

```python
self.classes # The response column classes 
```

<b>Example</b> 

```python
from vertica_ml_python.learn.ensemble import RandomForestClassifier

# We can build the model
model = RandomForestClassifier("rf_iris", cur, max_depth = 3, n_estimators = 20)
model.fit("iris", ["PetalLengthCm", "SepalLengthCm", "SepalWidthCm"], "Species")

# We can look at the model confusion matrix
model.confusion_matrix()

# Output
                     Iris-setosa    Iris-versicolor    Iris-virginica  
Iris-setosa                   50                  0                 0  
Iris-versicolor                0                 46                 4  
Iris-virginica                 0                  3                47 

# We can also plot the first tree
model.plot_tree(pic_path = "tree0.png")

# Output
[1] (petallengthcm < 1.921875 ?)
|-- [2] => Iris-setosa (probability = 1.0)
|-- [3] (petallengthcm < 4.871875 ?)
    |-- [6] (petallengthcm < 4.687500 ?)
    |   |-- [12] => Iris-versicolor (probability = 1.0)
    |   |-- [13] => Iris-versicolor (probability = 0.833333333333333)
    |-- [7] (petallengthcm < 5.056250 ?)
        |-- [14] => Iris-virginica (probability = 0.666666666666667)
        |-- [15] => Iris-virginica (probability = 1.0)
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/tree0.png" width="850" /></p>

```python
# We can also look at the Iris-virginica ROC curve
model.roc_curve(pos_label = 'Iris-virginica')
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/roc.png" width="400" /></p>

### RandomForestRegressor

Create a RandomForestRegressor object by using the Vertica Highly Distributed and Scalable Random Forest on the data.

<b>initialization</b>

```python
class RandomForestRegressor(name: str,
		            cursor,
		            n_estimators: int = 10,
		            max_features = "auto",
		            max_leaf_nodes: int = 1e9, 
		            sample: float = 0.632, 
		            max_depth: int = 5,
		            min_samples_leaf: int = 1,
		            min_info_gain: float = 0.0,
		            nbins: int = 32)
```

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the the model. The model is stored in the DB.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>n_estimators: </b> &#60;int&#62;, optional <br>
		 The number of trees in the forest, an integer between 0 and 1000, inclusive.
	<li> <b>max_features: </b> &#60;int&#62;, optional <br>
		 The number of randomly chosen features from which to pick the best feature to split on a given tree node. If this parameter is equal to "auto", it will be equal to the square root of the total number of predictors
	<li> <b>max_leaf_nodes: </b> &#60;int&#62;, optional <br>
		 The maximum number of leaf nodes a tree in the forest can have, an integer between 1 and 1e9, inclusive.
	<li> <b>sample: </b> &#60;float&#62;, optional <br>
		The portion of the input data set that is randomly picked for training each tree, a FLOAT between 0.0 and 1.0, inclusive. 
	<li> <b>max_depth: </b> &#60;int&#62;, optional <br>
		The maximum depth for growing each tree, an integer between 1 and 100, inclusive.
	<li> <b>min_samples_leaf: </b> &#60;int&#62;, optional <br>
		The minimum number of samples each branch must have after splitting a node, an integer between 1 and 1e6, inclusive. A split that causes fewer remaining samples is discarded. 
	<li> <b>min_info_gain: </b> &#60;float&#62;, optional <br>
		The minimum threshold for including a split, a FLOAT between 0.0 and 1.0, inclusive. A split with information gain less than this threshold is discarded. 
	<li> <b>nbins: </b> &#60;int&#62;, optional <br>
		The number of bins to use for continuous features, an integer between 2 and 1000, inclusive.
</ul>

<b>Methods</b>
 
 The RandomForestRegressor object has many methods:
 
 ```python
# Add the RF prediction in a vDataframe
def add_to_vdf(self, vdf, name: str = "")

# Save a table or a view in the DB corresponding to the model predictions for all the classes
def deploy_to_DB(self, name: str, view: bool = True)

# Drop the model from the DB
def drop(self)

# Export the selected tree to the graphviz format
def export_graphviz(self, tree_id: int = 0)

# Compute and plot the feature importance
def features_importance(self)

# Fit the model with the input columns
def fit(self, input_relation: str, X: list, y: str, test_relation: str = "")

# Returns a tablesample of the selected tree
def get_tree(self, tree_id: int = 0)

# Plot the selected tree
def plot_tree(self, tree_id: int = 0, pic_path: str = "")

# Evaluate the test relation by computing many different metrics
def regression_report(self)

# Compute the selected metric
def score(self, method: str = "r2")
```

<b>Example</b> 

```python
from vertica_ml_python.learn.ensemble import RandomForestRegressor

# We can build the model
model = RandomForestRegressor("rf_iris", cur, max_depth = 3, n_estimators = 20)
model.fit("iris", ["PetalLengthCm", "SepalWidthCm", "Species"], "SepalLengthCm")

# We can evaluate the model
model.regression_report()

# Output
explained_variance          0.855205647780937  
max_error                   0.995783115048306  
median_absolute_error       0.207286172097297  
mean_absolute_error          0.24878157077602  
mean_squared_error         0.0988507117473723  
r2                           0.85487081683392

# We can also get the graphviz format of the trees
model.export_graphviz()

# Output
digraph Tree{
1 [label = "petallengthcm < 4.134375 ?", color="blue"];
1 -> 2 [label = "yes", color = "black"];
1 -> 3 [label = "no", color = "black"];
2 [label = "petallengthcm < 3.396875 ?", color="blue"];
2 -> 4 [label = "yes", color = "black"];
2 -> 5 [label = "no", color = "black"];
4 [label = "petallengthcm < 1.368750 ?", color="blue"];
4 -> 8 [label = "yes", color = "black"];
4 -> 9 [label = "no", color = "black"];
8 [label = "prediction: 4.600000, variance: 0", color="red"];
9 [label = "prediction: 5.014706, variance: 0.0994896", color="red"];
5 [label = "sepalwidthcm < 2.225000 ?", color="blue"];
5 -> 10 [label = "yes", color = "black"];
5 -> 11 [label = "no", color = "black"];
10 [label = "prediction: 6.000000, variance: 0", color="red"];
11 [label = "prediction: 5.622222, variance: 0.0150617", color="red"];
3 [label = "sepalwidthcm < 3.425000 ?", color="blue"];
3 -> 6 [label = "yes", color = "black"];
3 -> 7 [label = "no", color = "black"];
6 [label = "petallengthcm < 5.609375 ?", color="blue"];
6 -> 12 [label = "yes", color = "black"];
6 -> 13 [label = "no", color = "black"];
12 [label = "prediction: 6.164706, variance: 0.225813", color="red"];
13 [label = "prediction: 7.175000, variance: 0.189375", color="red"];
7 [label = "sepalwidthcm < 3.650000 ?", color="blue"];
7 -> 14 [label = "yes", color = "black"];
7 -> 15 [label = "no", color = "black"];
14 [label = "prediction: 7.200000, variance: 0", color="red"];
15 [label = "prediction: 7.900000, variance: 7.10543e-15", color="red"];
}
```

## vertica_ml_python.learn.linear_model

### LinearRegression

Create a ElasticNet object by using the Vertica Highly Distributed and Scalable Linear Regression on the data. The Linear Regression is the ElasticNet model without regularization. The other parameters stay the same.

<b>initialization</b>

```python
def LinearRegression(name: str,
		     cursor,
		     tol: float = 1e-4, 
		     C: float = 1.0, 
		     max_iter: int = 100, 
		     solver: str = 'Newton')
```

### ElasticNet

Create a ElasticNet object by using the Vertica Highly Distributed and Scalable Linear Regression on the data.

<b>initialization</b>

```python
class ElasticNet(name: str,
		 cursor,
		 penalty: str = 'ENet', 
		 tol: float = 1e-4, 
		 C: float = 1.0, 
		 max_iter: int = 100, 
		 solver: str = 'CGD', 
		 l1_ratio: float = 0.5)
```

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>penalty: </b> &#60;str&#62;, optional <br>
		 Determines the method of regularization: [None | L1 | L2 | ENet] 
	<li> <b>tol: </b> &#60;float&#62;, optional <br>
		 Determines whether the algorithm has reached the specified accuracy result.
	<li> <b>C: </b> &#60;float&#62;, optional <br>
		 The regularization parameter value. The value must be zero or non-negative.  
	<li> <b>max_iter: </b> &#60;int&#62;, optional <br>
		  Determines the maximum number of iterations the algorithm performs before achieving the specified accuracy result.
	<li> <b>solver: </b> &#60;int&#62;, optional <br>
		 The optimizer method used to train the model: [Newton | BFGS | CGD] 
	<li> <b>l1_ratio: </b> &#60;float&#62;, optional <br>
		 ENet mixture parameter that defines how much L1 versus L2 regularization to provide. 
</ul>

<b>Methods</b>
 
 The ElasticNet object has many methods:
 
 ```python
# Add the ElasticNet prediction in a vDataframe
def add_to_vdf(self, vdf, name: str = "")

# Save a table or a view in the DB corresponding to the model predictions for all the classes
def deploy_to_DB(self, name: str, view: bool = True, cutoff = -1)

# Drop the model from the DB
def drop(self)

# Compute the importance of each feature
def features_importance(self)

# Fit the model with the input columns
def fit(self, input_relation: str, X: list, y: str, test_relation: str = "")

# Plot the SVM if it is possible (The length of X must be lesser of equal to 3)
def plot(self)

# Compute different metrics to evaluate the model
def regression_report(self)

# Compute the selected metric
def score(self, method: str = "r2")
```

<b>Attributes</b>

The ElasticNet object has only one attribute:

```python
self.coef # Informations about the model coefficients
```

<b>Example</b> 

```python
from vertica_ml_python.learn.linear_model import ElasticNet

# We can build the model
model = ElasticNet("enet_iris", cur, penalty = "None", tol = 1e-8)
model.fit("iris", ["PetalLengthCm", "SepalLengthCm"], "SepalWidthCm")

# We can evaluate the model
model.regression_report()

# Output
                                       value  
explained_variance         0.452452439026576  
max_error                  0.861565208032992  
median_absolute_error      0.203743266177453  
mean_absolute_error        0.251888470089032  
mean_squared_error         0.102254872043582  
r2                         0.452452439026074

# We can also draw the model
model.plot()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/ENET.png" width="400" /></p>

### Lasso

Create a ElasticNet object by using the Vertica Highly Distributed and Scalable Linear Regression on the data. The Lasso Regression is the ElasticNet model with the L1 regularization. The other parameters stay the same.

<b>initialization</b>

```python
def Lasso(name: str,
	  cursor,
	  tol: float = 1e-4, 
	  max_iter: int = 100, 
	  solver: str = 'CGD')
```

### LogisticRegression

Create a LogisticRegression object by using the Vertica Highly Distributed and Scalable Logistic Regression on the data.

<b>initialization</b>

```python
class LogisticRegression(name: str,
		         cursor,
		         penalty: str = 'L2', 
		         tol: float = 1e-4, 
		         C: int = 1, 
		         max_iter: int = 100, 
		         solver: str = 'CGD', 
		         l1_ratio: float = 0.5)
```

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>penalty: </b> &#60;str&#62;, optional <br>
		 Determines the method of regularization: [None | L1 | L2 | ENet] 
	<li> <b>tol: </b> &#60;float&#62;, optional <br>
		 Determines whether the algorithm has reached the specified accuracy result.
	<li> <b>C: </b> &#60;int&#62;, optional <br>
		 The regularization parameter value. The value must be zero or non-negative.  
	<li> <b>max_iter: </b> &#60;int&#62;, optional <br>
		  Determines the maximum number of iterations the algorithm performs before achieving the specified accuracy result.
	<li> <b>solver: </b> &#60;int&#62;, optional <br>
		 The optimizer method used to train the model: [Newton | BFGS | CGD] 
	<li> <b>l1_ratio: </b> &#60;float&#62;, optional <br>
		 ENet mixture parameter that defines how much L1 versus L2 regularization to provide. 
</ul>

<b>Methods</b>
 
 The LogisticRegression object has many methods:
 
 ```python
# Add the LogisticRegression prediction in a vDataframe
def add_to_vdf(self, vdf, name: str = "", cutoff: float = 0.5)

# Compute different metrics to evaluate the model
def classification_report(self, cutoff: float = 0.5)

# Draw the confusion matrix of the model
def confusion_matrix(self, cutoff: float = 0.5)

# Save a table or a view in the DB corresponding to the model predictions for all the classes
def deploy_to_DB(self, name: str, view: bool = True, cutoff = -1)

# Drop the model from the DB
def drop(self)

# Compute the importance of each feature
def features_importance(self)

# Fit the model with the input columns
def fit(self, input_relation: str, X: list, y: str, test_relation: str = "")

# Draw the Lift Chart
def lift_chart(self)

# Plot the LogisticRegression if it is possible (The length of X must be lesser of equal to 2)
def plot(self)

# Draw the PRC Curve
def prc_curve(self)

# Draw the ROC Curve
def roc_curve(self)

# Compute the selected metric
def score(self, cutoff: float = 0.5, method: str = "accuracy")
```

<b>Attributes</b>

The LogisticRegression object has only one attribute:

```python
self.coef # Informations about the model coefficients
```

<b>Example</b> 

```python
from vertica_ml_python import vDataframe
from vertica_ml_python.learn.linear_model import LogisticRegression

# We create dummies
iris = vDataframe("iris", cur)
iris["Species"].get_dummies(use_numbers_as_suffix = True)
iris.to_db("iris_dummy")

# We can build the model
model = LogisticRegression("logit_iris", cur)
model.fit("iris_dummy", ["PetalLengthCm"], "Species_0")

# We can evaluate the model
model.classification_report()

# Output
                               value  
auc                              1.0  
prc_auc           0.9800000000000001  
accuracy           0.953333333333333  
log_loss           0.187846851053108  
precision                        1.0  
recall            0.8771929824561403  
f1-score          0.9345794392523363  
mcc               0.9032106474595007  
informedness      0.8771929824561404  
markedness        0.9300000000000002  
csi               0.8771929824561403

# We can also draw the model
model.plot()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/Logit.png" width="400" /></p>

```python
# We can build a new model
model.drop()
model.fit("iris_dummy", ["PetalLengthCm", "PetalWidthCm",  "SepalLengthCm", "SepalWidthCm"], "Species_0")

# We can see the features importance
model.features_importance()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/features_importance.png" width="400" /></p>


### Ridge

Create a ElasticNet object by using the Vertica Highly Distributed and Scalable Linear Regression on the data. The Ridge Regression is the ElasticNet model with the L2 regularization. The other parameters stay the same.

<b>initialization</b>

```python
def Ridge(name: str,
	  cursor,
	  tol: float = 1e-4, 
	  max_iter: int = 100, 
	  solver: str = 'Newton')
```

## vertica_ml_python.learn.metrics

Many metrics are available to evaluate a model efficiency. These functions can be used independently of the models. For more flexibility, the input columns can also be SQL expressions.

### Regression

#### explained_variance

```python
def explained_variance(y_true: str, 
		       y_score: str, 
		       input_relation: str,
		       cursor)
```
Compute the explain variance of 2 input columns.

#### max_error

```python
def max_error(y_true: str, 
              y_score: str, 
	      input_relation: str,
	      cursor)
```
Compute the max error of 2 input columns.

#### median_absolute_error

```python
def median_absolute_error(y_true: str, 
		          y_score: str, 
		          input_relation: str,
		          cursor)
```
Compute the median absolute error of 2 input columns.

#### mean_absolute_error

```python
def mean_absolute_error(y_true: str, 
		        y_score: str, 
		        input_relation: str,
		        cursor)
```
Compute the mean absolute error of 2 input columns.

#### mean_squared_error

```python
def mean_squared_error(y_true: str, 
		       y_score: str, 
		       input_relation: str,
		       cursor)
```
Compute the mean squared error of 2 input columns.

#### mean_squared_log_error

```python
def mean_squared_log_error(y_true: str, 
		           y_score: str, 
		           input_relation: str,
		           cursor)
```
Compute the mean squared log error of 2 input columns.

#### regression_report

```python
def regression_report(y_true: str, 
		      y_score: str, 
		      input_relation: str,
		      cursor)
```
Compute different regression metrics of 2 input columns.

#### r2_score

```python
def r2_score(y_true: str, 
	     y_score: str, 
	     input_relation: str,
	     cursor)
```
Compute the r2 score of 2 input columns.

### Classification

#### accuracy_score

```python
def accuracy_score(y_true: str, 
		   y_score: str, 
		   input_relation: str,
		   cursor)
```
Compute the accuracy of 2 input columns.

#### auc

```python
auc(y_true: str, 
    y_score: str, 
    input_relation: str,
    cursor,
    pos_label = 1)
```
Compute the AUC (Area Under the ROC) of 2 input columns.

#### classification_report

```python
classification_report(y_true: str = "", 
		      y_score: str = "", 
		      input_relation: str = "",
		      cursor = None,
		      labels: list = [],
		      cutoff: float = 0.5)
```
Compute different classification metrics of 2 input columns.

#### confusion_matrix

```python
confusion_matrix(y_true: str, 
		 y_score: str, 
		 input_relation: str,
		 cursor,
		 pos_label = 1)
```
Compute the Confusion Matrix of 2 input columns.

#### critical_success_index

```python
critical_success_index(y_true: str, 
		       y_score: str, 
		       input_relation: str,
		       cursor,
		       pos_label = 1)
```
Compute the Critical Success Index of 2 input columns.

#### f1_score

```python
f1_score(y_true: str, 
	 y_score: str, 
	 input_relation: str,
	 cursor,
	 pos_label = 1)
```
Compute the F1 Score of 2 input columns.

#### informedness

```python
informedness(y_true: str, 
	     y_score: str, 
	     input_relation: str,
	     cursor,
	     pos_label = 1)
```
Compute the Informedness of 2 input columns.

#### log_loss

```python
log_loss(y_true: str, 
	 y_score: str, 
	 input_relation: str,
	 cursor,
	 pos_label = 1)
```
Compute the Log Loss of 2 input columns.

#### markedness

```python
log_loss(y_true: str, 
	 y_score: str, 
	 input_relation: str,
	 cursor,
	 pos_label = 1)
```
Compute the Markedness of 2 input columns.

#### matthews_corrcoef

```python
matthews_corrcoef(y_true: str, 
		  y_score: str, 
		  input_relation: str,
		  cursor,
		  pos_label = 1)
```
Compute the Matthews Correlation Coefficient of 2 input columns.

#### multilabel_confusion_matrix

```python
multilabel_confusion_matrix(y_true: str, 
		            y_score: str, 
		            input_relation: str,
		            cursor,
		            labels: list)
```
Compute the Confusion Matrix of 2 input columns in case of Multi Classification.

#### negative_predictive_score

```python
negative_predictive_score(y_true: str, 
		          y_score: str, 
		          input_relation: str,
		          cursor,
		          pos_label = 1)
```
Compute the Negative Predictive Score of 2 input columns.

#### prc_auc

```python
prc_auc(y_true: str, 
	y_score: str, 
	input_relation: str,
	cursor,
	pos_label = 1)
```
Compute the PRC AUC of 2 input columns.

#### precision_score

```python
precision_score(y_true: str, 
		y_score: str, 
		input_relation: str,
		cursor,
		pos_label = 1)
```
Compute the Precision Score of 2 input columns.

#### recall_score

```python
recall_score(y_true: str, 
	     y_score: str, 
	     input_relation: str,
	     cursor,
	     pos_label = 1)
```
Compute the Recall Score of 2 input columns.

#### specificity_score

```python
specificity_score(y_true: str, 
		  y_score: str, 
		  input_relation: str,
		  cursor,
		  pos_label = 1)
```
Compute the Specificity Score of 2 input columns.

## vertica_ml_python.learn.model_selection

### best_k

```python
def best_k(X: list,
	   input_relation: str,
	   cursor,
	   n_cluster = (1, 100),
	   init = "kmeanspp",
	   max_iter: int = 50,
	   tol: float = 1e-4,
	   elbow_score_stop = 0.8)
```

Find the KMeans K by using a score threshold.

<b>Parameters</b> 

<ul>
	<li> <b>X: </b> &#60;list&#62; <br>
		List of the predictor columns.
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		Relation used to train the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>n_cluster: </b> &#60;tuple&#62;, optional <br>
		Tuple representing the number of cluster to start with and to end with.
	<li> <b>init: </b> &#60;str or list&#62;, optional <br>
		 The method used to find the initial cluster centers. The method can be in [random | kmeanspp]. <br>
		 It can be also a list with the initial cluster centers to use.
	<li> <b>max_iter: </b> &#60;int&#62;, optional <br>
		 The maximum number of iterations the algorithm performs.
	<li> <b>tol: </b> &#60;float&#62;, optional <br>
		 Determines whether the algorithm has converged. The algorithm is considered converged after no center has moved more than a distance of 'tol' from the previous iteration. 
	<li> <b>elbow_score_stop: </b> &#60;float&#62;, optional <br>
		 Stop the Parameters Search when this Elbow score is reached. 
</ul>

<b>Example</b> 

```python
from vertica_ml_python.learn.model_selection import best_k

best_k(["PetalLengthCm", "PetalWidthCm", "SepalLengthCm", "SepalWidthCm"], "iris", cur)

# Output
3
```


### cross_validate

Compute the K-Fold cross validation of an estimator.

<b>initialization</b>

```python
def cross_validate(estimator, 
		   input_relation: str, 
		   X: list, 
		   y: str, 
		   cv: int = 3, 
		   pos_label = None, 
		   cutoff: float = 0.5)
```

<b>Parameters</b> 

<ul>
	<li> <b>estimator: </b> &#60;object&#62; <br>
		Estimator having a fit method and a DB cursor.
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		The relation used to test the estimator. 
	<li> <b>X: </b> &#60;list&#62; <br>
		List of the predictor columns.
	<li> <b>y: </b> &#60;str&#62; <br>
		Response Column.
	<li> <b>cv: </b> &#60;int&#62;, optional <br>
		Number of folds.
	<li> <b>pos_label: </b> &#60;anytype&#62;, optional <br>
		The main class in case of classification.
	<li> <b>cutoff: </b> &#60;float&#62;, optional <br>
		The cutoff in case of classification. It must be in ]0,1[
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing different metric to evaluate the estimator (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method. <br>


<b>Example</b> 

```python
from vertica_ml_python.learn.linear_model import LogisticRegression
from vertica_ml_python.learn.model_selection import cross_validate

# We test the estimator
model = Logistic_Regression("logit_titanic", cur)
cross_validate(model, "titanic", ["age", "pclass", "fare"], "survived")

# Output
                           auc               prc_auc   
1-fold      0.7269061583577717     0.636432596278644   
2-fold      0.6903612550943709     0.580010812173139   
3-fold      0.6922692837465568    0.5612045504938292   
avg             0.703178899066        0.592549319649   
std            0.0167957786056       0.0319658708149   
                     accuracy             log_loss   
1-fold      0.704663212435233    0.277918039898239   
2-fold      0.708433734939759    0.280386273274253   
3-fold      0.690531177829099    0.282475484333873   
avg            0.701209375068       0.280259932502   
std          0.00770593417198     0.00186271243782   
                      precision                recall   
1-fold       0.5984848484848485    0.6528925619834711   
2-fold      0.47244094488188976                 0.625   
3-fold      0.49242424242424243    0.5909090909090909   
avg              0.521116678597        0.622933884298   
std             0.0553124960506       0.0253467854264   
                      f1-score                    mcc   
1-fold      0.6897262557977386    0.37822641657012745   
2-fold      0.6642216788916055    0.31190453116529854   
3-fold      0.6503716409376787     0.3006795875598417   
avg             0.668106525209         0.330270178432   
std            0.0162996002176        0.0342184202053   
                   informedness             markedness   
1-fold      0.38385702898854723    0.37267839687194515   
2-fold      0.33369565217391317    0.29153642226882437   
3-fold      0.31404958677685957    0.28787878787878785   
avg              0.343867422646         0.317364535673   
std             0.0293923848748        0.0391412996111   
                            csi  
1-fold       0.4540229885057471  
2-fold      0.36809815950920244  
3-fold       0.3672316384180791  
avg              0.396450928811  
std             0.0407111308106
```

### train_test_split

```python
train_test_split(input_relation: str, cursor, test_size: float = 0.33, schema_writing: str = "")
```

Build a table and 2 views which can be used to evaluate a model. The table will include all the main relation information with a test column (boolean) which represents if the data belong to the test or train set. 

<b>Parameters</b> 

<ul>
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		The relation used to test the estimator. 
	<li> <b>cursor: </b> &#60;object&#62; <br>
		A DB cursor.
	<li> <b>test_size: </b> &#60;float&#62; <br>
		Proportion of the test set comparint to the training set.
        <li> <b>schema_writing: </b> &#60;str&#62; <br>
		Schema used to write the main relation.
</ul>

<b>Returns</b> 

A tuple (name of the train view, name of the test view) 

## vertica_ml_python.learn.naive_bayes

### MultinomialNB

Create a MultinomialNB object by using the Vertica Highly Distributed and Scalable Naive Bayes on the data.

<b>initialization</b>

```python
class MultinomialNB(name: str, cursor, alpha: float = 1.0)
```

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the the model. The model is stored in the DB.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>alpha: </b> &#60;float&#62;, optional <br>
		 A float that specifies use of Laplace smoothing if the event model is categorical, multinomial, or Bernoulli.
</ul>

<b>Methods</b>
 
 The MultinomialNB object has many methods:
 
 ```python
# Add the MultinomialNB prediction in a vDataframe
def add_to_vdf(self, vdf, name: str = "", cutoff: float = 0.5)

# Compute different metrics to evaluate the model
def classification_report(self, cutoff: float = 0.5, labels = [])

# Draw the confusion matrix of the model
def confusion_matrix(self, pos_label = None, cutoff: float = 0.5)

# Save a table or a view in the DB corresponding to the model predictions for all the classes
def deploy_to_DB(self, name: str, view: bool = True, cutoff = -1, all_classes: bool = False)

# Drop the model from the DB
def drop(self)

# Fit the model with the input columns
def fit(self, input_relation: str, X: list, y: str, test_relation: str = "")

# Draw the Lift Chart
def lift_chart(self, pos_label = None)

# Draw the PRC Curve
def prc_curve(self, pos_label = None)

# Draw the ROC Curve
def roc_curve(self, pos_label = None)

# Compute the selected metric
def score(self, pos_label = None, cutoff: float = 0.5, method: str = "accuracy")
```

<b>Attributes</b>

The MultinomialNB object has only one attribute:

```python
self.classes # The response column classes 
```

<b>Example</b> 

```python
from vertica_ml_python.learn.naive_bayes import MultinomialNB

# We can build the model
model = MultinomialNB("nb_titanic", cur)
model.fit("titanic", ["age", "pclass", "fare"], "survived")

# We can evaluate the model efficiency
model.classification_report()

# Output
                                value  
auc                0.6682737629726706  
prc_auc            0.5326937341539878  
accuracy             0.53484602917342  
log_loss            0.586771724006015  
precision         0.20460358056265984  
recall             0.7619047619047619  
f1-score           0.7020729308518686  
mcc               0.25963840041342523  
informedness      0.41285874619207963  
markedness        0.16328126651307318  
csi               0.19230769230769232

# We can also plot the PRC curve
model.prc_curve()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/PRC.png" width="400" /></p>

## vertica_ml_python.learn.neighbors

### KNeighborsClassifier

Create a KNeighborsClassifier object by using the K Nearest Neighbors Algorithm. This object is using pure SQL to compute all the distances and final score. It is using CROSS JOIN and may be really expensive in some cases. As KNeighborsClassifier is using the p-distance, it is highly sensible to un-normalized data.  

<b>initialization</b>

```python
class KNeighborsClassifier(name: str, 
	                   cursor, 
	                   n_neighbors: int = 20,
	                   p: int = 2)
```

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the relation created after fitting the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>n_neighbors: </b> &#60;int&#62;, optional <br>
		 Number of neighbors.
	<li> <b>p: </b> &#60;int&#62;, optional <br>
		 The p corresponding to the one of the p-distance (distance metric used during the model computation).
</ul>

<b>Methods</b>
 
The KNeighborsClassifier object has many methods:
 
 ```python
# Compute different metrics to evaluate the model
def classification_report(self, cutoff: float = 0.5, labels = [])

# Draw the confusion matrix of the model
def confusion_matrix(self, pos_label = None, cutoff: float = 0.5)

# Save a table or a view in the DB corresponding to the model predictions for all the classes
def deploy_to_DB(self, name: str, view: bool = True, cutoff = -1, all_classes: bool = False)

# Fit the model with the input columns
def fit(self, input_relation: str, X: list, y: str, test_relation: str = "")

# Draw the Lift Chart
def lift_chart(self, pos_label = None)

# Draw the PRC Curve
def prc_curve(self, pos_label = None)

# Draw the ROC Curve
def roc_curve(self, pos_label = None)

# Compute the selected metric
def score(self, pos_label = None, cutoff: float = 0.5, method: str = "accuracy")
```

<b>Example</b> 

```python
from vertica_ml_python.learn.neighbors import KNeighborsClassifier

# We can build the model
model = KNeighborsClassifier(cur)
model.fit("iris", ["SepalLengthCm", "SepalWidthCm"], "Species")

# We can evaluate the model
model.classification_report()

# Output
                           Iris-setosa        Iris-versicolor   
auc                               0.99     0.7909756097560976   
prc_auc           0.019615384615384597     0.6462689689983612   
accuracy             0.980769230769231      0.725274725274725   
log_loss            0.0171690390452333      0.233867972918641   
precision                         0.98                   0.86   
recall                             1.0     0.7049180327868853   
f1-score                           0.8      0.734496843668771   
mcc                 0.8082903768654761    0.44556218017702653   
informedness        0.6666666666666665    0.47158469945355197   
markedness                        0.98     0.4209756097560975   
csi                               0.98     0.6323529411764706   
                      Iris-virginica  
auc                          0.79725  
prc_auc           0.6555011655011654  
accuracy           0.733333333333333  
log_loss           0.230656742114622  
precision                       0.66  
recall                         0.825  
f1-score          0.7333333333333334  
mcc                            0.485  
informedness      0.4849999999999999  
markedness        0.4849999999999999  
csi               0.5789473684210527
```


### KNeighborsRegressor

Create a KNeighborsRegressor object by using the K Nearest Neighbors Algorithm. This object is using pure SQL to compute all the distances and final score. It is using CROSS JOIN and may be really expensive in some cases. As KNeighborsRegressor is using the p-distance, it is highly sensible to un-normalized data.  

<b>initialization</b>

```python
class KNeighborsRegressor(name: str, 
	                  cursor, 
	                  n_neighbors: int = 20,
	                  p: int = 2)
```

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the relation created after fitting the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>n_neighbors: </b> &#60;int&#62;, optional <br>
		 Number of neighbors.
	<li> <b>p: </b> &#60;int&#62;, optional <br>
		 The p corresponding to the one of the p-distance (distance metric used during the model computation)
</ul>

<b>Methods</b>
 
The KNeighborsRegressor object has four main methods:
 
 ```python
# Save a table or a view in the DB corresponding to the model predictions for all the classes
def deploy_to_DB(self, name: str, view: bool = True)

# Fit the model with the input columns
def fit(self, input_relation: str, X: list, y: str, test_relation: str = "")

# Compute different metrics to evaluate the model
def regression_report(self)

# Compute the selected metric
def score(self, method: str = "r2")
```

<b>Example</b> 

```python
from vertica_ml_python.learn.neighbors import KNeighborsRegressor

# We can build the model
model = KNeighborsRegressor(cur)
model.fit("iris", ["SepalLengthCm"], "SepalWidthCm")

# We can evaluate the model
model.regression_report()

# Output
                                       value  
explained_variance         0.229656749700724  
max_error                               1.32  
median_absolute_error                    0.2  
mean_absolute_error        0.274933333333333  
mean_squared_error         0.145845333333333  
r2                         0.219037147569338
```

### NearestCentroid

Create a NearestCentroid object by using the K Nearest Centroid Algorithm. This object is using pure SQL to compute all the distances and final score. As KNeighborsClassifier is using the p-distance, it is highly sensible to un-normalized data.  

<b>initialization</b>

```python
class NearestCentroid(name: str, 
	              cursor, 
	              n_neighbors: int = 20,
	              p: int = 2)
```

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the relation created after fitting the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>p: </b> &#60;int&#62;, optional <br>
		 The p corresponding to the one of the p-distance (distance metric used during the model computation).
</ul>

<b>Methods</b>
 
The NearestCentroid object has many methods:
 
 ```python
# Compute different metrics to evaluate the model
def classification_report(self, cutoff: float = 0.5, labels = [])

# Draw the confusion matrix of the model
def confusion_matrix(self, pos_label = None, cutoff: float = 0.5)

# Save a table or a view in the DB corresponding to the model predictions for all the classes
def deploy_to_DB(self, name: str, view: bool = True, cutoff = -1, all_classes: bool = False)

# Fit the model with the input columns
def fit(self, input_relation: str, X: list, y: str, test_relation: str = "")

# Draw the Lift Chart
def lift_chart(self, pos_label = None)

# Draw the PRC Curve
def prc_curve(self, pos_label = None)

# Draw the ROC Curve
def roc_curve(self, pos_label = None)

# Compute the selected metric
def score(self, pos_label = None, cutoff: float = 0.5, method: str = "accuracy")
```

<b>Attributes</b>

The NearestCentroid object has two main attributes:

```python
self.centroids # Information on the different centroids
self.classes # The response column classes
```

<b>Example</b> 

```python
from vertica_ml_python.learn.neighbors import NearestCentroid

# We can build the model
model = NearestCentroid(cur)
model.fit("iris", ["SepalLengthCm", "SepalWidthCm"], "Species")

# We can evaluate the model
model.classification_report()

# Output
                           Iris-setosa         Iris-versicolor   
auc                 0.9646000000000002                  0.7232   
prc_auc              0.901881291162864      0.5053846970363146   
accuracy             0.666666666666667       0.666666666666667   
log_loss              0.22020528846944       0.265883056465362   
precision                          0.0                     0.0   
recall                               0                       0   
f1-score                           0.0                     0.0  
mcc                                  0                       0   
informedness      -0.33333333333333337    -0.33333333333333337   
markedness                         0.0                     0.0  
csi                                0.0                     0.0   
                        Iris-virginica  
auc                             0.7887  
prc_auc             0.5563484355454329  
accuracy             0.666666666666667  
log_loss             0.249463099665484  
precision                          0.0  
recall                               0  
f1-score                           0.0  
mcc                                  0  
informedness      -0.33333333333333337  
markedness                         0.0  
csi                                0.0
```

### LocalOutlierFactor

Create a LocalOutlierFactor object by using the Local Outlier Factor algorithm as defined by Markus M. Breunig, Hans-Peter Kriegel, Raymond T. Ng and Jorg Sander. This object is using pure SQL to compute all the distances and final score. It is using CROSS JOIN and may be really expensive in some cases. It will index all the elements of the table in order to be optimal (the CROSS JOIN will happen only with IDs which are integers). As LocalOutlierFactor is using the p-distance, it is highly sensible to un-normalized data.   

<b>initialization</b>

```python
class LocalOutlierFactor(name: str, 
	                 cursor, 
	                 n_neighbors: int = 20,
	                 p: int = 2)
```

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the relation created after fitting the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>n_neighbors: </b> &#60;int&#62;, optional <br>
		 Number of neighbors to consider when computing the score.
	<li> <b>p: </b> &#60;int&#62;, optional <br>
		 The p corresponding to the one of the p-distance (distance metric used during the model computation).
</ul>

<b>Methods</b>
 
The LocalOutlierFactor object has five main methods:
 
 ```python
# Fit the model with the input columns
def fit(self, input_relation: str, X: list, key_columns: list = [], index = "") 

# Print the model information
def info(self)

# Plot the model (only possible if the number of columns <= 3)
def plot(self)

# Create a vDataframe using the final relation
def to_vdf(self)
```

The index parameter (name of the primary key column in the relation) of the 'fit' method is very important as without it an indexed copy of the main relation will be created (it could be really expensive). It is highly recommended to have a primary key column in the main table to avoid unnecessary computations.

<b>Attributes</b>

The LocalOutlierFactor object has one main attribute:

```python
self.n_errors # Number of errors
```

<b>Example</b> 

```python
from vertica_ml_python import vDataframe
from vertica_ml_python.learn.neighbors import LocalOutlierFactor

# Building a normalized relation of the features, we will use
titanic = vDataframe("titanic", cur)
# We will use a sample of the data in order to have a beautiful plot
titanic.main_relation += " TABLESAMPLE(10)" 
titanic = titanic.select(["fare", "age"])
titanic.normalize()
titanic.to_db("titanic_normalize")

# We can build the model
model = LocalOutlierFactor("lof_titanic", cur)
model.fit("titanic_normalize", ["fare", "age"])

# We can see the different information relative to the model
model.info()

# Output
All the LOF scores were computed.

# And Plot the model
model.plot()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/LOF.png" width="400" /></p>

## vertica_ml_python.learn.plot

### elbow

```python
def elbow(X: list,
	  input_relation: str,
	  cursor,
	  n_cluster = (1, 15),
	  init = "kmeanspp",
	  max_iter: int = 50,
	  tol: float = 1e-4)
```

Draw the Elbow Curve. This curve is helpful to find the number of clusters of a KMeans model.

<b>Parameters</b> 

<ul>
	<li> <b>X: </b> &#60;list&#62; <br>
		List of the predictor columns.
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		Relation used to train the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>n_cluster: </b> &#60;tuple&#62;, optional <br>
		Tuple representing the number of cluster to start with and to end with.
	<li> <b>init: </b> &#60;str or list&#62;, optional <br>
		 The method used to find the initial cluster centers. The method can be in [random | kmeanspp]. <br>
		 It can be also a list with the initial cluster centers to use.
	<li> <b>max_iter: </b> &#60;int&#62;, optional <br>
		 The maximum number of iterations the algorithm performs.
	<li> <b>tol: </b> &#60;float&#62;, optional <br>
		 Determines whether the algorithm has converged. The algorithm is considered converged after no center has moved more than a distance of 'tol' from the previous iteration. 
</ul>

<b>Example</b> 

```python
from vertica_ml_python.learn.plot import elbow

# We can build the model
elbow(["PetalLengthCm", "SepalWidthCm", "SepalLengthCm"], "iris", cur)
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/elbow.png" width="400" /></p>

### lift_chart

```python
def lift_chart(y_true: str, 
	       y_score: str, 
	       input_relation: str,
	       cursor,
	       pos_label = 1, 
	       nbins: int = 1000)
```

Draw the Lift Curve. 

<b>Parameters</b> 

<ul>
	<li> <b>y_true: </b> &#60;str&#62; <br>
		Response Column.
	<li> <b>y_score: </b> &#60;str&#62; <br>
		Prediction.
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		Input Relation.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>pos_label: </b> &#60;anytype&#62;, optional <br>
		Label of the main class.
	<li> <b>nbins: </b> &#60;int&#62;, optional <br>
		Number of bins used to compute the curve (= number of points).
</ul>

### prc_curve

```python
def prc_curve(y_true: str, 
	      y_score: str, 
	      input_relation: str,
	      cursor,
	      pos_label = 1, 
	      nbins: int = 1000)
```

Draw the PRC Curve. 

<b>Parameters</b> 

<ul>
	<li> <b>y_true: </b> &#60;str&#62; <br>
		Response Column.
	<li> <b>y_score: </b> &#60;str&#62; <br>
		Prediction.
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		Input Relation.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>pos_label: </b> &#60;anytype&#62;, optional <br>
		Label of the main class.
	<li> <b>nbins: </b> &#60;int&#62;, optional <br>
		Number of bins used to compute the curve (= number of points).
</ul>

### roc_curve

```python
def roc_curve(y_true: str, 
	      y_score: str, 
	      input_relation: str,
	      cursor,
	      pos_label = 1, 
	      nbins: int = 1000)
```

Draw the ROC Curve. 

<b>Parameters</b> 

<ul>
	<li> <b>y_true: </b> &#60;str&#62; <br>
		Response Column.
	<li> <b>y_score: </b> &#60;str&#62; <br>
		Prediction.
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		Input Relation.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>pos_label: </b> &#60;anytype&#62;, optional <br>
		Label of the main class.
	<li> <b>nbins: </b> &#60;int&#62;, optional <br>
		Number of bins used to compute the curve (= number of points).
</ul>

## vertica_ml_python.learn.preprocessing

### Balance

```python
def Balance(name: str, 
	    input_relation: str, 
	    cursor, 
	    y: str, 
	    method: str, 
	    ratio = 0.5)
```

Build a view with an equal distribution of the input data based on the response column.

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Output view name.
	<li> <b>input_relation: </b> &#60;str&#62; <br>
		Input Relation.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>y: </b> &#60;str&#62; <br>
		Response column.
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		Label of the main class.
	<li> <b>ratio: </b> &#60;float&#62;, optional <br>
		hybrid_sampling | over_sampling | under_sampling <br>
		hybrid_sampling (default): Performs over-sampling and under-sampling on different classes so each class is equally represented.  <br>
		over_sampling: Over-samples on all classes, with the exception of the most majority class, towards the most majority class's cardinality.  <br>
		under_sampling: Under-samples on all classes, with the exception of the most minority class, towards the most minority class's cardinality.
</ul>

### CountVectorizer

Create a CountVectorizer object which creates the dictionary of the different text columns. During the process, it will create a text index and compute the number of occurrences.

<b>initialization</b>

```python
class CountVectorizer(name: str,
		      cursor,
		      lowercase: bool = True,
		      max_df: float = 1.0,
		      min_df: float = 0.0,
		      max_features: int = -1,
		      ignore_special: bool = True,
		      max_text_size: int = 2000)
```

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the text index.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>lowercase: </b> &#60;bool&#62;, optional <br>
		Convert all the elements to lowercase before processing.
	<li> <b>max_df: </b> &#60;float&#62;, optional <br>
		Keep the words which represent less than this float in the total dictionary distribution.
	<li> <b>min_df: </b> &#60;float&#62;, optional <br>
		Keep the words which represent more than this float in the total dictionary distribution.
	<li> <b>max_features: </b> &#60;int&#62;, optional <br>
		Keep only the top words of the dictionary 
	<li> <b>ignore_special: </b> &#60;bool&#62;, optional <br>
		Ignore all the special characters to build the dictionary.
	<li> <b>max_text_size: </b> &#60;int&#62;, optional <br>
		The maximum size of the column which is the concatenation of all the text columns during the fitting. 
</ul>

<b>Methods</b>
 
 The CountVectorizer object has 3 methods:
 
 ```python
# Drop the text index
def drop(self)

# Fit the model with the input columns
def fit(self, input_relation: str, X: list)

# Build a vdf from the output relation
def to_vdf(self)
```

<b>Attributes</b>

The CountVectorizer object has two attributes:

```python
self.stop_words # The words not added to the vocabulary because of some parameters
self.vocabulary # The final vocabulary
```

<b>Example</b> 

```python
from vertica_ml_python.learn.preprocessing import CountVectorizer

# We can build the model
model = CountVectorizer("name_voc", cur)
model.fit("titanic", ["Name"])

# We can export the dictionary
model.to_vdf()

# Output
       token                      df    cnt    rnk  
0         mr    0.148163100524828421    734      1  
1       miss    0.046023415421881308    228      2  
2        mrs    0.037343560758982640    185      3  
3    william    0.016148566814695196     80      4  
4       john    0.013726281792490916     68      5  
...      ...                     ...    ...    ...  
Name: name_voc, Number of rows: 1841, Number of columns: 4
```

### Normalizer

Create a Normalizer object which can be used to normalize the data.

<b>initialization</b>

```python
class Normalizer(name: str, cursor, method: str = "zscore")
```

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		 The normalization method to use: [minmax | zscore | robust_zscore] 
</ul>

<b>Methods</b>
 
 The Normalizer object has 3 methods:
 
 ```python
# Drop the model from the DB
def drop(self)

# Fit the model with the input columns
def fit(self, input_relation: str, X: list)

# Build a vdf from the output relation
def to_vdf(self, reverse = False)
```

<b>Attributes</b>

The Normalizer object has only one attribute:

```python
self.param # The information about columns used to normalize the data.
```

<b>Example</b> 

```python
from vertica_ml_python.learn.preprocessing import Normalizer

# We can build the model
model = Normalizer("norm_iris", cur)
model.fit("iris", ["SepalLengthCm", "SepalWidthCm"])

# We can look at the model parameters
model.param

# Output
       column_name                 avg              std_dev  
0    sepallengthcm    5.84333333333333    0.828066127977865  
1     sepalwidthcm               3.054    0.433594311362172

# We can export the model
model.to_vdf()

# Output
          SepalLengthCm         SepalWidthCm  
0    -0.897673879196763     1.02861128089724  
1     -1.13920048346495    -0.12454037930146  
2     -1.38072708773314     0.33672028477802  
3     -1.50149038986723     0.10608995273828  
4     -1.01843718133086     1.25924161293698  
...                 ...                  ...  
Name: norm_iris, Number of rows: 150, Number of columns: 2
```

### OneHotEncoder

Create a OneHotEncoder object which can be used to encode the data using dummies.

<b>initialization</b>

```python
class OneHotEncoder(name: str,
		    cursor, 
		    extra_levels: dict = {},
		    drop_first: bool = True,
		    ignore_null: bool = True)
```

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>extra_levels: </b> &#60;dict&#62;, optional <br>
		 Additional levels in each category that are not in the input relation. 
	<li> <b>drop_first: </b> &#60;bool&#62;, optional <br>
		 If true, treat the first level of the categorical variable as the reference level.
	<li> <b>ignore_null: </b> &#60;bool&#62;, optional <br>
		 If false, Null values in input columns are treated as a categorical level.
</ul>

<b>Methods</b>
 
 The OneHotEncoder object has 3 methods:
 
 ```python
# Drop the model from the DB
def drop(self)

# Fit the model with the input columns
def fit(self, input_relation: str, X: list)

# Build a vdf from the output relation
def to_vdf(self, reverse = False)
```

<b>Attributes</b>

The OneHotEncoder object has only one attribute:

```python
self.param # The information about columns used to get the data dummies.
```

<b>Example</b> 

```python
from vertica_ml_python.learn.preprocessing import OneHotEncoder

# We can build the model
model = OneHotEncoder("dummies_iris", cur)
model.fit("iris", ["Species"])

# We can look at the model parameters
model.param

# Output
     category_name     category_level    category_level_index  
0          species        Iris-setosa                       0  
1          species    Iris-versicolor                       1  
2          species     Iris-virginica                       2

# We can export the model
model.to_vdf()

# Output
         species    species_iris-versicolor    species_iris-virginica  
0    Iris-setosa                          0                         0  
1    Iris-setosa                          0                         0  
2    Iris-setosa                          0                         0  
3    Iris-setosa                          0                         0  
4    Iris-setosa                          0                         0  
...          ...                        ...                       ...  
Name: dummies_iris, Number of rows: 150, Number of columns: 3
```

## vertica_ml_python.learn.svm

### LinearSVC

Create a LinearSVC object by using the Vertica Highly Distributed and Scalable SVM on the data.

<b>initialization</b>

```python
class LinearSVC(name: str,
		cursor,
		tol: float = 1e-4, 
		C: float = 1.0, 
		fit_intercept: bool = True,
		intercept_scaling: float = 1.0,
		intercept_mode: str = "regularized",
		class_weight: list = [1, 1],
		max_iter: int = 100)
```

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the relation created after fitting the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>tol: </b> &#60;float&#62;, optional <br>
		 Used to control accuracy. 
	<li> <b>C: </b> &#60;float&#62;, optional <br>
		 The weight for misclassification cost. The algorithm minimizes the regularization cost and the misclassification cost. 
	<li> <b>fit_intercept: </b> &#60;bool&#62;, optional <br>
		 A bool to fit also the intercept.
	<li> <b>intercept_scaling: </b> &#60;float&#62;, optional <br>
		 A float value, serves as the value of a dummy feature whose coefficient Vertica uses to calculate the model intercept. Because the dummy feature is not in the training data, its values are set to a constant, by default set to 1. 
	<li> <b>intercept_mode: </b> &#60;str&#62;, optional <br>
		 A string that specifies how to treat the intercept, one of the following: [regularized | unregularized]
	<li> <b>class_weight: </b> &#60;list&#62;, optional <br>
		 Specifies how to determine weights of the two classes. It can be in [None | auto] or a list of 2 elements.
	<li> <b>max_iter: </b> &#60;int&#62;, optional <br>
		 The maximum number of iterations that the algorithm performs. 
</ul>

<b>Methods</b>
 
 The LinearSVC object has many methods:
 
 ```python
# Add the LinearSVC prediction in a vDataframe
def add_to_vdf(self, vdf, name: str = "", cutoff: float = 0.5)

# Compute different metrics to evaluate the model
def classification_report(self, cutoff: float = 0.5)

# Draw the confusion matrix of the model
def confusion_matrix(self, cutoff: float = 0.5)

# Save a table or a view in the DB corresponding to the model predictions for all the classes
def deploy_to_DB(self, name: str, view: bool = True, cutoff = -1)

# Drop the model from the DB
def drop(self)

# Compute the importance of each feature
def features_importance(self)

# Fit the model with the input columns
def fit(self, input_relation: str, X: list, y: str, test_relation: str = "")

# Draw the Lift Chart
def lift_chart(self)

# Plot the SVM if it is possible (The length of X must be lesser of equal to 3)
def plot(self)

# Draw the PRC Curve
def prc_curve(self)

# Draw the ROC Curve
def roc_curve(self)

# Compute the selected metric
def score(self, cutoff: float = 0.5, method: str = "accuracy")
```

<b>Attributes</b>

The LinearSVC object has only one attribute:

```python
self.coef # Informations about the model coefficients
```

<b>Example</b> 

```python
from vertica_ml_python import vDataframe
from vertica_ml_python.learn.svm import LinearSVC

# We create dummies
iris = vDataframe("iris", cur)
iris["Species"].get_dummies(use_numbers_as_suffix = True)
iris.to_db("iris_dummy")

# We can build the model
model = LinearSVC("svc_iris", cur)
model.fit("iris_dummy", ["PetalLengthCm", "SepalWidthCm", "SepalLengthCm"], "Species_0")

# We can draw the lift chart of the model
model.lift_chart()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/Lift.png" width="400" /></p>

```python
# We can also draw the model
model.plot()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/SVC.png" width="400" /></p>

### LinearSVR

Create a LinearSVR object by using the Highly Distributed and Scalable SVM on the data.

<b>initialization</b>

```python
class LinearSVR(name: str,
		cursor,
		tol: float = 1e-4, 
		C: float = 1.0, 
		fit_intercept: bool = True,
		intercept_scaling: float = 1.0,
		intercept_mode: str = "regularized",
		acceptable_error_margin: float = 0.1,
		max_iter: int = 100)
```

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		DB cursor.
	<li> <b>tol: </b> &#60;float&#62;, optional <br>
		 Used to control accuracy. 
	<li> <b>C: </b> &#60;float&#62;, optional <br>
		 The weight for misclassification cost. The algorithm minimizes the regularization cost and the misclassification cost. 
	<li> <b>fit_intercept: </b> &#60;bool&#62;, optional <br>
		 A bool to fit also the intercept.
	<li> <b>intercept_scaling: </b> &#60;float&#62;, optional <br>
		 A float value, serves as the value of a dummy feature whose coefficient Vertica uses to calculate the model intercept. Because the dummy feature is not in the training data, its values are set to a constant, by default set to 1. 
	<li> <b>intercept_mode: </b> &#60;str&#62;, optional <br>
		 A string that specifies how to treat the intercept, one of the following: [regularized | unregularized]
	<li> <b>acceptable_error_margin: </b> &#60;float&#62;, optional <br>
		 Defines the acceptable error margin. Any data points outside this region add a penalty to the cost function. 
	<li> <b>max_iter: </b> &#60;int&#62;, optional <br>
		 The maximum number of iterations that the algorithm performs. 
</ul>

<b>Methods</b>
 
 The LinearSVR object has many methods:
 
 ```python
# Add the LinearSVR prediction in a vDataframe
def add_to_vdf(self, vdf, name: str = "")

# Save a table or a view in the DB corresponding to the model predictions for all the classes
def deploy_to_DB(self, name: str, view: bool = True, cutoff = -1)

# Drop the model from the DB
def drop(self)

# Compute the importance of each feature
def features_importance(self)

# Fit the model with the input columns
def fit(self, input_relation: str, X: list, y: str, test_relation: str = "")

# Plot the SVM if it is possible (The length of X must be lesser of equal to 3)
def plot(self)

# Compute different metrics to evaluate the model
def regression_report(self)

# Compute the selected metric
def score(self, method: str = "r2")
```

<b>Attributes</b>

The LinearSVR object has only one attribute:

```python
self.coef # Informations about the model coefficients
```

<b>Example</b> 

```python
from vertica_ml_python.learn.svm import LinearSVR

# We can build the model
model = LinearSVR("svc_iris", cur)
model.fit("iris", ["SepalLengthCm"], "SepalWidthCm")

# We can evaluate the model
model.regression_report()

# Output
                                         value  
explained_variance         -0.0357335274222341  
max_error                      1.3548634384927  
median_absolute_error        0.287106492764341  
mean_absolute_error          0.342827242830171  
mean_squared_error           0.193424390470397  
r2                          -0.035736010600985

# We can also get the model coefficients
model.coef()

# Output
         predictor           coefficient  
0        Intercept      2.71974116342001  
1    sepallengthcm    0.0570869119451395
```

## vertica_ml_python.learn.tree

The four following algorithm have the same methods and attributes than the Random Forest models. Decision trees can be seen as Random Forest with one tree and using the entire dataset. Dummy Trees are infinite depth Decision Trees.

### DecisionTreeClassifier

```python
def DecisionTreeClassifier(name: str,
			   cursor,
			   max_features = "auto",
			   max_leaf_nodes: int = 1e9, 
			   max_depth: int = 100,
			   min_samples_leaf: int = 1,
			   min_info_gain: float = 0.0,
			   nbins: int = 32)
```
Single Decision Tree Classifier.

### DecisionTreeRegressor

```python
def DecisionTreeRegressor(name: str,
			  cursor,
			  max_features = "auto",
			  max_leaf_nodes: int = 1e9, 
			  max_depth: int = 100,
			  min_samples_leaf: int = 1,
			  min_info_gain: float = 0.0,
			  nbins: int = 32)
```python
Single Decision Tree Regressor.

### DummyTreeClassifier

```python
def DummyTreeClassifier(name: str, cursor)
```
Dummy Tree Classifier. This classifier learns by heart the training data.

### DummyTreeRegressor

```python
def DummyTreeRegressor(name: str, cursor)
```
Dummy Tree Regressor. This regressor learns by heart the training data. <br> 

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/logo2.png" width="400" /></p>