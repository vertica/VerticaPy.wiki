Welcome to the Vertica-ML-Python wiki!

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/vpython.png"  width="250" /></p>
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
    <li> [[vertica_ml_python.rvd]]
    <li> [[vertica_ml_python.vml]]
  </ul>
</ul>
The wiki will help you to understand what is possible to do using the <b>Vertica-ML-Python</b> library. This library allows the user to use his <b>Vertica</b> Database with <b>Python</b> without loading the data in memory. All the functions will send requests directly to the database in order to gain in efficiency. It combines <b>Vertica</b> aggregations and <b>Python</b> flexibility to create an object similar to <b>pandas.Dataframe</b> with the power of a columnar oriented analytic database: <b>Vertica</b>.
<br>
<b>Vertica-ML-Python</b> allows users to use the RVD (Resilient Vertica Dataset). This object keeps in memory all the users modifications in order to use optimized SQL queries to compute all the necessary aggregations. Thanks to this object, the table is intact and will never be modified. The purpose is to explore, preprocess and clean the object without changing the initial table.

# What contains Vertica-ML-Python?

This library contains many functions for:
<ul>
  <li> Data Exploration, Preprocessing and Cleaning: <b>vertica_ml_python.rvd</b>
  <li> Machine Learning (Regression, Classification, Clustering): <b>vertica_ml_python.vml</b>
</ul>
<br>
<b>Vertica-ML-Python</b> uses scalable Machine Learning Algorithms such as Logistic Regression, Random Forest and SVM. It allows also to evaluate the different models using techniques like cross validation. It uses only the standard <b>Python</b> libraries. To connect to the database, it can use both JDBC and ODBC connections. 
<br>
Significant examples using very well-known datasets are available.
