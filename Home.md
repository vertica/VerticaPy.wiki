Welcome to the Vertica-ML-Python wiki!

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/logo.png"  width="190" /></p>
<i>"Science knows no country, because knowledge belongs to humanity, and is the torch which illuminates the world."</i>
<br>
<b>Louis Pasteur</b>
<br>
<br>
You can find the different elements of the Library using the following links:
<br>
<br>
<ul>
  <li> [[Prerequires]]
  <li> [[Comparison between Vertica ML Python and pandas]]
  <li> [[Jupyter]]
  <li> <b>Documentation</b>
  <ul>
    <li> [[vertica_ml_python.vdataframe]]
    <li> [[vertica_ml_python.vcolumn]]
    <li> [[vertica_ml_python.learn]]
    <li> [[vertica_ml_python.utilities]]
  </ul>
</ul>
The wiki will help you to understand what is possible to do using the <b>Vertica-ML-Python</b> library. This library allows the user to use his <b>Vertica</b> Database with <b>Python</b> without loading the data in memory. All the functions will send requests directly to the database in order to gain in efficiency. It combines <b>Vertica</b> aggregations and <b>Python</b> flexibility to create an object similar to <b>pandas.Dataframe</b> with the power of a columnar oriented analytic database: <b>Vertica</b>.
<br>
<br>
<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/vertica-ml-python.png"  width="550" /></p>
<b>Vertica-ML-Python</b> allows users to use the Virtual Dataframe (vDataframe). This object keeps in memory all the users modifications in order to use optimized SQL queries to compute all the necessary aggregations. Thanks to this object, the innitial relation is intact and will never be modified. The purpose is to explore, preprocess and clean the data without changing the initial relation.

# What contains Vertica-ML-Python?

This API contains many functions for:
<ul>
  <li> Data Exploration, Preprocessing and Cleaning: <b>vertica_ml_python.vdataframe</b>
  <li> Machine Learning (Regression, Classification, Clustering): <b>vertica_ml_python.learn</b>
</ul>
<br>
<b>Vertica-ML-Python</b> uses scalable Machine Learning Algorithms such as Logistic Regression, Random Forest and SVM. It allows also to evaluate the different models using techniques like cross validation. 
<br>
Significant examples using very well-known datasets are available.
<br><br>
<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/logo2.png" width="400" /></p>
