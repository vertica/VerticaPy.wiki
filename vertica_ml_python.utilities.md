- [Functions](#Functions)
  * [drop_model](#drop_model)
  * [drop_table](#drop_table)
  * [drop_text_index](#drop_text_index)
  * [drop_view](#drop_view)
  * [vHelp](#vHelp)
  * [load_model](#load_model)
  * [pandas_to_vertica](#pandas_to_vertica)
  * [read_csv](#read_csv)
  * [read_json](#read_json)
  * [read_vdf](#read_vdf)
  * [to_tablesample](#to_tablesample)
  * [vdf_from_relation](#vdf_from_relation)
  * [vertica_cursor](#vertica_cursor)
- [tablesample](#tablesample)

# vertica_ml_python.utilities

Some functions were created to simplify the process. The object tablesample stores in memory a small quantity of data which correspond most of the time to a query result. These utilities functions and objects are very important to understand all the <b>vertica-ml-python</b> API. Some other functions will help the user to build a vDataframe from the <b>vertica-ml-python</b> format (.vdf) or csv files. There is also the possibility to build the vDataframe from more complex relations using the <b>vdf_from_relation</b> function.

## Functions

### drop_model

```python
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

```python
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

```python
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

```python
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

### vHelp

```python
def vHelp()
```
Help any Vertica ML Python user to start using the library.  <br>

<b>Example</b> <br>

```python
from vertica_ml_python import vHelp
vHelp()

# Output
Welcome to the VERTICA ML PYTHON help Module.

You can learn quickly how to set up a connection, how to create a Virtual Dataframe and much more.

What do you want to know?

    [Enter 0] Do you want to know why you should use this library ?
    [Enter 1] Do you want to know how to connect to your Vertica Database using Python and to Create a Virtual Dataframe ?
    [Enter 2] Do you want to know if your Vertica Version is compatible with the API ?
    [Enter 3] You don't have data to play with and you want to load an available dataset ?
    [Enter 4] Do you want to know other modules which can make your Data Science experience more complete ?
    [Enter 5] Do you want to look at a quick example ?
    [Enter 6] Do you want to look at the different functions available ?
    [Enter 7] Do you want to get a link to the VERTICA ML PYTHON wiki ?
    [Enter 8] You want to know how to display the Virtual Dataframe SQL code generation and the time elapsed to run the query ?
    [Enter 9] You want to load your own dataset inside Vertica.
    [Enter -1] Exit
```

### load_model

```python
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

```python
def pandas_to_vertica(df, cur, name: str, schema: str = "public", insert: bool = False)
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
        <li> <b>schema: </b> &#60;str&#62; <br>
		Schema of the table.
        <li> <b>insert: </b> &#60;bool&#62; <br>
		Insert into the existing table rather than creating a new one.
</ul>

### read_csv

```python
def read_csv(path: str, 
	     cursor, 
	     schema: str = 'public', 
	     table_name: str = '', 
	     delimiter: str = ',', 
	     header: bool = True,
	     header_names: list = [],
	     null: str = '', 
	     enclosed_by: str = '"', 
	     escape: str = '\\', 
	     genSQL: bool = False,
	     parse_n_lines: int = -1,
	     insert: bool = False)
```
Read a csv file and store it in the Vertica Database. <br>

<b>Parameters</b> 

<ul>
	<li> <b>path: </b> &#60;str&#62; <br>
		Path to the csv file.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		Database Cursor.
	<li> <b>schema: </b> &#60;str&#62;, optional <br>
		Schema used to store the csv file.
	<li> <b>table_name: </b> &#60;str&#62;, optional <br>
		Table name used to store the csv file.
	<li> <b>delimiter: </b> &#60;str&#62;, optional <br>
		Delimiter used to parse the file.
        <li> <b>header: </b> &#60;bool&#62;, optional <br>
		If set to true it will parse the first line of the csv file to extract the header.
	<li> <b>header_names: </b> &#60;list&#62;, optional <br>
		List with the columns name (to use if the csv file has no header). 
	<li> <b>null:</b> &#60;str&#62;, optional <br>
		How the null elements are encoded.
	<li> <b>enclosed_by:</b> &#60;str&#62;, optional <br>
		How the text elements are enclosed.
	<li> <b>escape:</b> &#60;str&#62;, optional <br>
		How the escape is encoded.
	<li> <b>skip:</b> &#60;positive int&#62;, optional <br>
		Number of elements to skip.
	<li> <b>genSQL:</b> &#60;bool&#62;, optional <br>
		Generate the SQL used to create the table.
	<li> <b>parse_n_lines:</b> &#60;int&#62;, optional <br>
		The parser will only parse a limited number of lines to guess the types. This parameter must be used if the file volume is big.
        <li> <b>insert:</b> &#60;bool&#62;, optional <br>
		Ingest the csv file in the corresponding table.
</ul>

<b>Returns</b> 

The Virtual Dataframe of the new relation.  <br>

<b>Example</b> <br>

```python
from vertica_ml_python.vdataframe import read_csv
titanic = read_csv('titanic.csv', cur)

# Output
       cabin       sex    pclass    embarked   
0    C22 C26    female         1           S   
1    C22 C26      male         1           S   
2    C22 C26    female         1           S   
3        A36      male         1           S   
4       None      male         1           C   
...      ...       ...       ...         ...   
     parch         fare                                      name   
0        2    151.55000              Allison, Miss. Helen Loraine   
1        2    151.55000      Allison, Mr. Hudson Joshua Creighton   
2        2    151.55000  Allison, Mrs. Hudson J C (Bessie Wald...   
3        0      0.00000                    Andrews, Mr. Thomas Jr   
4        0     49.50420                   Artagaveytia, Mr. Ramon   
...    ...          ...                                       ...   
Name: titanic, Number of rows: 1234, Number of columns: 14
```

### read_json

```python
def read_json(path: str, 
	      cursor, 
	      schema: str = 'public', 
	      table_name: str = '',
	      usecols: list = [],
	      new_name: dict = {},
	      insert: bool = False)
```
Read a json file and store it in the Vertica Database. <br>

<b>Parameters</b> 

<ul>
	<li> <b>path: </b> &#60;str&#62; <br>
		Path to the json file.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		Database Cursor.
	<li> <b>schema: </b> &#60;str&#62;, optional <br>
		Schema used to store the json file.
	<li> <b>table_name: </b> &#60;str&#62;, optional <br>
		Table name used to store the json file.
	<li> <b>usecols: </b> &#60;list&#62;, optional <br>
		If this parameter is not empty, only the columns considered in the list will be ingested.
        <li> <b>new_name: </b> &#60;dict&#62;, optional <br>
		During the process, it is possible to change the name of the variables in the json file.
        <li> <b>insert:</b> &#60;bool&#62;, optional <br>
		Ingest the json file in the corresponding table.
</ul>

<b>Returns</b> 

The Virtual Dataframe of the new relation.  <br>

<b>Example</b> <br>

```python
from vertica_ml_python.vdataframe import read_json
titanic = read_json('titanic.json', cur)

# Output
       cabin       sex    pclass    embarked   
0    C22 C26    female         1           S   
1    C22 C26      male         1           S   
2    C22 C26    female         1           S   
3        A36      male         1           S   
4       None      male         1           C   
...      ...       ...       ...         ...   
     parch         fare                                      name   
0        2    151.55000              Allison, Miss. Helen Loraine   
1        2    151.55000      Allison, Mr. Hudson Joshua Creighton   
2        2    151.55000  Allison, Mrs. Hudson J C (Bessie Wald...   
3        0      0.00000                    Andrews, Mr. Thomas Jr   
4        0     49.50420                   Artagaveytia, Mr. Ramon   
...    ...          ...                                       ...   
Name: titanic, Number of rows: 1234, Number of columns: 14
```

### read_vdf

```python
def read_vdf(path: str, cursor)
```
Read a vdf file and load the corresponding vDataframe. <br>

<b>Parameters</b> 

<ul>
	<li> <b>path: </b> &#60;str&#62; <br>
		Path to the csv file.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		Database Cursor.
</ul>

<b>Returns</b> 

The Virtual Dataframe corresponding to the one described in the vdf file.  <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.to_vdf('titanic')
from vertica_ml_python.vdataframe import read_vdf
titanic = read_vdf('titanic.vdf', cur)

# Output
       cabin       sex    pclass    embarked   
0    C22 C26    female         1           S   
1    C22 C26      male         1           S   
2    C22 C26    female         1           S   
3        A36      male         1           S   
4       None      male         1           C   
...      ...       ...       ...         ...   
     parch         fare                                      name   
0        2    151.55000              Allison, Miss. Helen Loraine   
1        2    151.55000      Allison, Mr. Hudson Joshua Creighton   
2        2    151.55000  Allison, Mrs. Hudson J C (Bessie Wald...   
3        0      0.00000                    Andrews, Mr. Thomas Jr   
4        0     49.50420                   Artagaveytia, Mr. Ramon   
...    ...          ...                                       ...   
Name: titanic, Number of rows: 1234, Number of columns: 14
```

### to_tablesample

```python
def to_tablesample(query: str, cursor, name = "Sample")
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

```python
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

### vdf_from_relation

```python
def vdf_from_relation(relation: str, 
		      name: str = "VDF", 
		      cursor = None, 
		      dsn: str = "",
                      schema: str = "public")
```
Build a vDataframe using the defined relation. <br>

<b>Parameters</b> 

<ul>
	<li> <b>relation: </b> &#60;str&#62; <br>
		SQL Relation.
	<li> <b>name: </b> &#60;str&#62;, optional <br>
		Name of the new vDataframe.
	<li> <b>cursor: </b> &#60;object&#62;, optional <br>
		Database Cursor.
	<li> <b>dsn: </b> &#60;str&#62;, optional <br>
		Database DSN.
        <li> <b>schema: </b> &#60;str&#62;, optional <br>
		Schema of the relation. It will be used to compute Temporary tables.
</ul>

<b>Returns</b> 

The vDataframe of the input relation.  <br>

<b>Example</b> <br>

```python
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 2 AS x, 1 AS y) UNION ALL (SELECT 10 AS x, 4 AS y) UNION ALL (SELECT 10 AS x, 5 AS y)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

# Output
      x    y  
0     2    1  
1    10    4  
2    10    5  
Name: VDF, Number of rows: 3, Number of columns: 2
```

### vertica_cursor

```python
vertica_cursor(dsn: str)
```
Returns the Vertica cursor by parsing the DSN (this function will read the ODBCINI file).<br>

<b>Parameters</b> 

<ul>
	<li> <b>dsn: </b> &#60;str&#62; <br>
		Database DSN.
</ul>

```python
from vertica_ml_python.utilities import vertica_cursor
vertica_cursor("VerticaDSN").execute("SELECT age FROM titanic LIMIT 1").fetchall()

#Output
[[Decimal('2.000')]]
```

## tablesample

The tablesample is the transition from 'Big Data' to 'Small Data'. This object was created to have a nice way of displaying the results and to not have any dependency to any other library. It stores the aggregated result in memory and has some useful method to transform it to pandas.Dataframe or vDataframe.

### initialization

```python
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
</ul> <br> 

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/logo2.png" width="400" /></p>