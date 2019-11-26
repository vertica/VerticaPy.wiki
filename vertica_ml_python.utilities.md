- [Functions](#Functions)
  * [drop_model](#drop_model)
  * [drop_table](#drop_table)
  * [drop_text_index](#drop_text_index)
  * [drop_view](#drop_view)
  * [load_model](#load_model)
  * [pandas_to_vertica](#pandas_to_vertica)
  * [to_tablesample](#to_tablesample)
  * [vertica_cursor](#vertica_cursor)
- [tablesample](#tablesample)

# vertica_ml_python.utilities

Some functions were created to simplify the process. The object tablesample stores in memory a small quantity of data which correspond most of the time to a query result. These utilities functions and objects are very important to understand all the <b>vertica-ml-python</b> API.

## Functions

### drop_model

```
def drop_model(name: str, cursor)
```
Drop the Vertica model. <br>

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the model.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		Database Cursor.
</ul>

### drop_table

```
def drop_table(name: str, cursor)
```
Drop the Vertica table. <br>

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the table.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		Database Cursor.
</ul>

### drop_text_index

```
def drop_text_index(name: str, cursor)
```
Drop the Vertica text index. <br>

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the text index.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		Database Cursor.
</ul>

### drop_view

```
def drop_view(name: str, cursor)
```
Drop the Vertica view. <br>

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the view.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		Database Cursor.
</ul>

### load_model

```
def load_model(name: str, cursor, test_relation: str = "")
```
Returns the model object.<br>

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Model name.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		Database Cursor.
	<li> <b>test_relation: </b> &#60;str&#62;, optional <br>
		Name of the relation used to test the model. If it is not defined, the test relation will be the same as the one used to train the model.
</ul>

### pandas_to_vertica

```
pandas_to_vertica(df, cur, name: str)
```
Store a pandas DataFrame in the Vertica DB. <br>

<b>Parameters</b> 

<ul>
	<li> <b>df: </b> &#60;object&#62; <br>
		Pandas DataFrame.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		Database Cursor.
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the table.
</ul>

### to_tablesample

```
to_tablesample(query: str, cursor, name = "Sample")
```
Returns the tablesample of the query.<br>

<b>Parameters</b> 

<ul>
	<li> <b>query: </b> &#60;str&#62; <br>
		SQL query.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		Database Cursor.
	<li> <b>name: </b> &#60;str&#62;, optional <br>
		Name of the tablesample.
</ul>

```
from vertica_ml_python.utilities import to_tablesample
to_tablesample('SELECT age, survived FROM titanic LIMIT 5', cur)

#Output
        age    survived  
0     2.000           0  
1    30.000           0  
2    25.000           0  
3    39.000           0  
4    71.000           0  
Name: Sample, Number of rows: 5, Number of columns: 2
```

### vertica_cursor

```
vertica_cursor(dsn: str)
```
Returns the Vertica cursor by parsing the DSN (this function will read the ODBCINI file).<br>

<b>Parameters</b> 

<ul>
	<li> <b>dsn: </b> &#60;str&#62; <br>
		Database DSN.
</ul>

```
from vertica_ml_python.utilities import vertica_cursor
vertica_cursor("VerticaDSN").execute("SELECT age FROM titanic LIMIT 1").fetchall()

#Output
[[Decimal('2.000')]]
```

## tablesample

The tablesample is the transition from 'Big Data' to 'Small Data'. This object was created to have a nice way of displaying the results and to not have any dependency to any other library. It stores the aggregated result in memory and has some useful method to transform it to pandas.Dataframe or vDataframe.

### initialization

```
class tablesample(values: dict = {}, # Dictionary of the stored columns 
		  dtype: dict = {}, # Dictionary of the columns types 
		  name: str = "Sample") # Object Name
```

### attributes

The tablesample has two main attributes:
<ul>
	<li> <b>values: </b> The Dictionary of the stored columns.
	<li> <b>dtype: </b> The Dictionary of the columns types.
</ul>

### methods

The tablesample has 4 main methods:
<ul>
	<li> <b>transpose(self): </b> Transpose the tablesample.
	<li> <b>to_pandas(self): </b> Convert the tablesample to a pandas.Dataframe.
	<li> <b>to_sql(self): </b> Generate the sql to build the tablesample to the DB.
	<li> <b>to_vdf(self, cursor = None, dsn: str = ""): </b> Convert the tablesample to a vDataframe.
</ul> <br> <br> <br>

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/logo2.png" width="400" /></p>