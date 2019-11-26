- [Resilient Vertica Dataset](#vertica_ml_python.vdataframe)
  * [Functions](#Functions)
    + [read_csv](#read_csv)
    + [read_vdf](#read_vdf)
    + [vdf_from_relation](#vdf_from_relation)
  * [Virtual Dataframe](#Virtual-Dataframe)
    + [abs](#abs)
    + [aggregate](#aggregate-/-agg)
    + [all](#all)
    + [any](#any)
    + [append](#append)
    + [apply](#apply)
    + [applymap](#applymap)
    + [asfreq](#asfreq)
    + [astype](#astype)
    + [at_time](#at_time)
    + [avg](#avg-/-mean)
    + [bar](#bar)
    + [beta](#beta)
    + [between_time](#between_time)
    + [boxplot](#boxplot)
    + [catcol](#catcol)
    + [copy](#copy)
    + [corr](#corr)
    + [cov](#cov)
    + [count](#count)
    + [cummax](#cummax)
    + [cummin](#cummin)
    + [cumprod](#cumprod)
    + [cumsum](#cumsum)
    + [current_relation](#current_relation)
    + [datecol](#datecol)
    + [describe](#describe)
    + [drop](#drop)
    + [drop_duplicates](#drop_duplicates)
    + [dropna](#dropna)
    + [dsn_restart](#dsn_restart)
    + [dtypes](#dtypes)
    + [duplicated](#duplicated)
    + [empty](#empty)
    + [eval](#eval)
    + [expected_store_usage](#expected_store_usage)
    + [fillna](#fillna)
    + [filter](#filter)
    + [first](#first)
    + [get_columns](#get_columns)
    + [groupby](#groupby)
    + [head](#head)
    + [help](#help)
    + [hexbin](#hexbin)
    + [hist](#hist)
    + [info](#info)
    + [isin](#isin)
    + [join](#join)
    + [kurtosis](#kurtosis-/-kurt)
    + [last](#last)
    + [load](#load)
    + [mad](#mad)
    + [max](#max)
    + [median](#median)
    + [min](#min)
    + [memory_usage](#memory_usage)
    + [nlargest](#nlargest)
    + [normalize](#normalize)
    + [nsmallest](#nsmallest)
    + [numcol](#numcol)
    + [pivot_table](#pivot_table)
    + [plot](#plot)
    + [product / prod](#product-/-prod)
    + [quantile](#quantile)
    + [rank](#rank)
    + [rolling](#rolling)
    + [sample](#sample)
    + [save](#save)
    + [scatter](#scatter)
    + [scatter_matrix](#scatter_matrix)
    + [select](#select)
    + [sem](#sem)
    + [sessionize](#sessionize)
    + [set_cursor](#set_cursor)
    + [set_dsn](#set_dsn)
    + [shape](#shape)
    + [skewness](#skewness-/-skew)
    + [sort](#sort)
    + [sql_on_off](#sql_on_off)
    + [statistics](#statistics)
    + [std](#std)
    + [sum](#sum)
    + [tail](#tail)
    + [time_on_off](#time_on_off)
    + [to_csv](#to_csv)
    + [to_db](#to_db)
    + [to_pandas](#to_pandas)
    + [to_vdf](#to_vdf)
    + [var](#var)
    + [version](#version)
  * [Virtual Column](#Virtual-Column)
    + [abs](#abs-1)
    + [add](#add)
    + [add_copy](#add_copy)
    + [add_prefix](#add_prefix)
    + [add_suffix](#add_suffix)
    + [aggregate](#aggregate-/-agg)
    + [apply](#apply-1)
    + [astype](#astype-1)
    + [avg](#avg-/-mean-1)
    + [boxplot](#boxplot-1)
    + [category](#category)
    + [clip](#clip)
    + [count](#count-1)
    + [date_part](#date_part)
    + [decode](#decode)
    + [density](#density)
    + [describe](#describe-1)
    + [distinct](#distinct)
    + [divide](#divide-/-div)
    + [donut](#donut)
    + [drop](#drop-1)
    + [dropna](#dropna-1)
    + [drop_outliers](#drop_outliers)
    + [dtype](#dtype)
    + [ema](#ema)
    + [equals](#equals-/-eq)
    + [dropna](#dropna)
    + [fillna](#fillna-1)
    + [fill_outliers](#fill_outliers)
    + [ge](#ge)
    + [get_dummies](#get_dummies)
    + [gt](#gt)
    + [head](#head-1)
    + [hist](#hist-1)
    + [isdate](#isdate)
    + [isin](#isin-1)
    + [isnum](#isnum)
    + [kurtosis](#kurtosis-/-kurt-1)
    + [label_encode](#label_encode)
    + [le](#le)
    + [lt](#lt)
    + [mad](#mad-1)
    + [max](#max-1)
    + [mean_encode](#mean_encode)
    + [median](#median-1)
    + [min](#min-1)
    + [mod](#mod)
    + [mode](#mode)
    + [mul](#mul)
    + [neq](#neq)
    + [next](#next)
    + [normalize](#normalize-1)
    + [numh](#numh)
    + [nunique](#nunique)
    + [pct_change](#pct_change)
    + [pie](#pie)
    + [plot](#plot-1)
    + [pow](#pow)
    + [prev](#prev)
    + [product / prod](#product-/-prod-1)
    + [quantile](#quantile-1)
    + [rename](#rename)
    + [round](#round)
    + [sem](#sem-1)
    + [skewness](#skewness-/-skew-1)
    + [slice](#slice)
    + [std](#std-1)
    + [str_contains](#sum)
    + [str_count](#sum)
    + [str_extract](#sum)
    + [str_replace](#sum)
    + [str_slice](#sum)
    + [sub](#sub)
    + [sum](#sum-1)
    + [tail](#tail-1)
    + [to_enum](#to_enum)
    + [topk](#topk)
    + [to_timestamp](#to_timestamp)
    + [value_counts](#value_counts)
    + [var](#var-1)    

# vertica_ml_python.vdataframe

## Functions

The following functions will help the user to build a vDataframe from the <b>vertica-ml-python</b> format (.vdf) or csv files. There is also the possibility to build the vDataframe from more complex relations using the <b>vdf_from_relation</b> function.

### read_csv

```
read_csv(
			 path: str, 
			 cursor, 
			 schema: str = 'public', 
			 table_name: str = '', 
			 delimiter: str = ',', 
			 header_names: list = [],
			 dtype: dict = {}, 
			 null: str = '', 
			 enclosed_by: str = '"', 
			 escape: str = '<br>', 
			 skip: int = 1, 
			 genSQL: bool = False,
			 return_dlist: bool = False,
			 parse_n_lines: int = -1)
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
	<li> <b>header_names: </b> &#60;list&#62;, optional <br>
		List with the columns name (to use if the csv file has no header).
	<li> <b>dtype: </b> &#60;dict&#62;, optional <br>
	 	Dictionary of all the columns types (it is used if header_names is defined). It makes the loading process faster as the parser has not to identify the types. 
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
	<li> <b>return_dlist:</b> &#60;bool&#62;, optional <br>
		Return a dictionary of the columns names and their respective types. Do not store the csv file in the Database. This parameter can be useful if we want to be sure that the parser guessed the right types.
	<li> <b>parse_n_lines:</b> &#60;int&#62;, optional <br>
		The parser will only parse a limited number of lines to guess the types. This parameter must be used if the file volume is big.
</ul>

<b>Returns</b> 

The Virtual Dataframe of the new relation.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import read_csv
titanic = read_csv('titanic.csv', cur)

# Output
       cabin       sex    pclass    embarked   <br>
0    C22 C26    female         1           S   <br>
1    C22 C26      male         1           S   <br>
2    C22 C26    female         1           S   <br>
3        A36      male         1           S   <br>
4       None      male         1           C   <br>
...      ...       ...       ...         ...   <br>
     parch         fare                                      name   <br>
0        2    151.55000              Allison, Miss. Helen Loraine   <br>
1        2    151.55000      Allison, Mr. Hudson Joshua Creighton   <br>
2        2    151.55000  Allison, Mrs. Hudson J C (Bessie Wald...   <br>
3        0      0.00000                    Andrews, Mr. Thomas Jr   <br>
4        0     49.50420                   Artagaveytia, Mr. Ramon   <br>
...    ...          ...                                       ...   <br>
Name: titanic, Number of rows: 1234, Number of columns: 14
```

### read_vdf

```
read_vdf(path: str, cursor)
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

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.to_vdf('titanic')
from vertica_ml_python.vdataframe import read_vdf
titanic = read_vdf('titanic.vdf', cur)

# Output
       cabin       sex    pclass    embarked   <br>
0    C22 C26    female         1           S   <br>
1    C22 C26      male         1           S   <br>
2    C22 C26    female         1           S   <br>
3        A36      male         1           S   <br>
4       None      male         1           C   <br>
...      ...       ...       ...         ...   <br>
     parch         fare                                      name   <br>
0        2    151.55000              Allison, Miss. Helen Loraine   <br>
1        2    151.55000      Allison, Mr. Hudson Joshua Creighton   <br>
2        2    151.55000  Allison, Mrs. Hudson J C (Bessie Wald...   <br>
3        0      0.00000                    Andrews, Mr. Thomas Jr   <br>
4        0     49.50420                   Artagaveytia, Mr. Ramon   <br>
...    ...          ...                                       ...   <br>
Name: titanic, Number of rows: 1234, Number of columns: 14
```

### vdf_from_relation

```
vdf_from_relation(
				relation: str, 
				name: str = "VDF", 
				cursor = None, 
				dsn: str = "")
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
</ul>

<b>Returns</b> 

The vDataframe of the input relation.  <br>

<b>Example</b> <br>

```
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

## Virtual Dataframe

The vDataframe is a Python object which will keep in mind all the user modifications in order to use an optimised SQL query. It will send the optimised SQL query to the database which will aggregate and return the final result. vDataframe will create for each column of the relation a vColumn (Virtual Column) which will store for each column its name and its transformations. Thus, vDataframe allows to do easy data preparation and exploration without modifying the data. 

vColumn and vDataframe coexist and one can not live without the other. vColumn will use the vDataframe information and reciprocally. It is imperative to understand both structures to know how to use the entire object.

When the user imputes or filters the data, the vDataframe keeps all the transformations in memory to select for each query the needed data in the main relation. Let's try to understand thanks to an example.

```
# We create the vDataframe
titanic = vDataframe('titanic', dsn = 'VerticaDSN')

# We filter some values
titanic.filter("fare < 100")

84 elements were filtered

# We impute the column age
titanic["age"].fillna(method = "mean")

232 elements were filled

# We drop some missing values
titanic["fare"].dropna()

/!<br> Warning: Nothing was dropped

# We encode the column embarked
titanic["embarked"].label_encode()

# We print all the queries used during the next executions
titanic.sql_on_off()

# We summarize our vDataframe
titanic.describe()

```

To compute the descriptives statistics, the following query was generated by our vDataframe:

```
SELECT SUMMARIZE_NUMCOL("age", "body", "passenger class", "embarked", "parch", "fare", "sibsp", "survived") OVER ()
FROM
  (SELECT COALESCE("age", 29.6471459694989) AS "age",
          "body" AS "body",
          "passenger class" AS "passenger class",
          "ticket" AS "ticket",
          "cabin" AS "cabin",
          "sex" AS "sex",
          "home.dest" AS "home.dest",
          DECODE("embarked", 'C', 0, 'Q', 1, 'S', 2, 3) AS "embarked",
          "parch" AS "parch",
          "fare" AS "fare",
          "name" AS "name",
          "boat" AS "boat",
          "sibsp" AS "sibsp",
          "survived" AS "survived"
   FROM
     (SELECT "age" AS "age",
             "body" AS "body",
             "passenger class" AS "passenger class",
             "ticket" AS "ticket",
             "cabin" AS "cabin",
             "sex" AS "sex",
             "home.dest" AS "home.dest",
             "embarked" AS "embarked",
             "parch" AS "parch",
             "fare" AS "fare",
             "name" AS "name",
             "boat" AS "boat",
             "sibsp" AS "sibsp",
             "survived" AS "survived"
      FROM public.titanic) t1
   WHERE fare < 100) final_table
```

The vDataframe will try to keep in mind where the transformations occurred in order to use the appropriate query. In that case, when the user has done a lot of transformations, it is highly recommended to save the vDataframe in the Database in order to gain in efficiency (using the <b>to_db</b> method). We can also see all the modifications using the <b>info</b> method.

```
titanic.info()

#Output
The vDataframe was modified many times: 
 * {Fri Nov 22 18:06:10 2019} [Filter]: 84 elements were filtered using the filter 'fare < 100'
 * {Fri Nov 22 18:06:26 2019} [Fillna]: 232 missing values of the vColumn '"age"' were filled.
 * {Fri Nov 22 18:06:54 2019} [Label Encoding]: Label Encoding was applied to the vColumn '"embarked"' using the following mapping:
	C => 0	Q => 1	S => 2
```

### why Virtual Dataframe ?

As the vDataframe keeps in mind all the user actions, it can easily be recreated from scratch. Besides, if the connection to the database failed, it is easy to set a new database cursor using the <b>set_cursor</b> method or if the connection was made using a DSN the <b>dsn_restart</b> method. The Virtual Dataframe will never load data in-memory, all the aggregations are computed thanks to Vertica. The user feels like using <b>pandas</b> whereas the data is not stored in-memory but exactly where it should be (in the Database !). 

### initialization

```
class vDataframe(
			input_relation: str, # The relation used to build the vDataframe
			cursor = None, # The DB cursor
			dsn: str = "", # The DB DSN
			usecols: list = []) # Build the vDataframe using only specific columns 
```

To instantiate a new Virtual Dataframe, the user can use a database cursor and the name of a relation (table or view).
```
from vertica_ml_python import vDataframe

vdf = vDataframe(relation, cur)
```

The simplest way is to use directly a DSN (without setting a cursor).
```
vdf = vDataframe(relation, dsn = "VerticaDSN")
```
Using this method, the Virtual Dataframe will keep in mind the DSN name and in case of connection failure, the user can restart a connection using the <b>dsn_restart</b> method.

<b>Example</b> <br>

```
titanic = vDataframe("titanic", cursor)
print(titanic)

#Output
       age     boat    body    cabin    embarked        fare   <br>
0     None        1    None     None           S    26.00000   <br>
1     None       10    None     E101           Q    12.35000   <br>
2     None       10    None     None           S    16.10000   <br>
3     None       11    None     None           S    33.00000   <br>
4     None       13    None     None           Q     7.72080   <br>
5     None       13    None     None           Q     7.73330   <br>
...    ...      ...     ...      ...         ...         ...   <br>
--More--
Name: titanic, Number of rows: 1234, Number of columns: 14
```

### attributes

When the Virtual Dataframe is created, it will create as many Virtual Columns as there are columns in the input relation (<b>columns</b> attribute). It will keep in mind the cursor, the relation and the DSN if this connection method is used. It will also create 6 other attributes in order to keep in mind the user modifications. 
<ul>
	<li> <b>order_by</b>: how to sort the data
	<li> <b>where</b>: all the filters.
	<li> <b>query_on</b>: print all the queries executed by the vDataframe in the terminal.
	<li> <b>time_on</b>: print all the queries elapsed time in the terminal.
	<li> <b>history</b>: all the user modifications.
	<li> <b>saving</b>: all the user saving.
</ul>

For example, when the user wants to create a new column in the Virtual Dataframe. It will create a new Virtual Column and it will add it in the list of Virtual Columns (<b>columns</b> attribute). If the user wants to delete a column, the Virtual Dataframe will simply delete it from the list of Virtual Columns. The initial relation is then never changed !

### methods

#### abs

```
vDataframe.abs(self, columns: list = [])
```
Apply the Absolute function to the selected columns. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of Columns. If this parameter is empty, the method will be applied to all the numerical columns.
</ul>

<b>Returns</b> 

The Virtual Dataframe itself.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 1 AS x, -1 AS y) UNION ALL (SELECT -3 AS x, -4 AS y)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
      x     y  
0     1    -1  
1    -3    -4  
Name: VDF, Number of rows: 2, Number of columns: 2

vdf.abs()

#Output
     x    y  
0    1    1  
1    3    4  
Name: VDF, Number of rows: 2, Number of columns: 2
```

#### aggregate / agg

```
vDataframe.aggregate(self, func: list, columns: list = [])
```
Aggregate all the different columns. <br>

<b>Parameters</b> 

<ul>
	<li> <b>func: </b> &#60;list&#62; <br>
		List of the different aggregations. 
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of Columns. If this parameter is empty, all the columns will be aggregated. 
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the aggregations (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.agg(["sum", "min"])

#Output
                              sum     min  
"age"                     30062.0    0.33  
"body"                    19369.0     1.0  
"passenger class"          2819.0     1.0  
"parch"                     467.0     0.0  
"fare"                 41877.3576     0.0  
"sibsp"                     622.0     0.0  
"survived"                  450.0     0.0 
```

#### all

```
vDataframe.all(columns: list)
```
Aggregate the different columns by verifying if all the elements are True. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62; <br>
		List of the vDataframe Columns.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the aggregations (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT True AS x, False AS y) UNION ALL (SELECT True AS x, True AS y)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
        x        y  
0    True    False  
1    True     True 

vdf.all(['x', 'y'])

#Output
           bool_and  
"x"             1.0  
"y"             0.0 
```

#### any

```
vDataframe.any(columns: list)
```
Aggregate the different columns by verifying if at least one element is True. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62; <br>
		List of the vDataframe Columns.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the aggregations (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT True AS x, False AS y) UNION ALL (SELECT True AS x, True AS y)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
        x        y  
0    True    False  
1    True     True 

vdf.any(['x', 'y'])

#Output
           bool_or  
"x"            1.0  
"y"            1.0 
```

#### append

```
vDataframe.append(self, vdf = None, input_relation: str = "")
```
Merge the Virtual Dataframe with another one or an existing relation. <br>

<b>Parameters</b> 

<ul>
	<li> <b>vdf: </b> &#60;vDataframe&#62;, optional <br>
		The Vertica Dataframe to merge with the current one.
	<li> <b>input_relation: </b> &#60;str&#62;, optional <br>
		The input_relation to merge with the Virtual Dataframe.
</ul>

<b>Returns</b> 

The Virtual Dataframe itself.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation1 = "((SELECT 1 AS x, -1 AS y) UNION ALL (SELECT -3 AS x, -4 AS y)) z"
vdf1 = vdf_from_relation(relation1, dsn = "VerticaDSN")

#Output
      x     y  
0     1    -1  
1    -3    -4  
Name: VDF, Number of rows: 2, Number of columns: 2

relation2 = "((SELECT 9 AS x, -3 AS y) UNION ALL (SELECT -1 AS x, 2 AS y)) z"
vdf2 = vdf_from_relation(relation2, dsn = "VerticaDSN")

#Output
      x     y  
0     9    -3  
1    -1     2  
Name: VDF, Number of rows: 2, Number of columns: 2

vdf1.append(vdf = vdf2)

#Output
      x     y  
0     1    -1  
1    -3    -4  
2     9    -3  
3    -1     2  
Name: VDF, Number of rows: 4, Number of columns: 2
```

#### apply

```
vDataframe.apply(self, func: dict)
```
Apply the input functions to the vDataframe columns. <br>

<b>Parameters</b> 

<ul>
	<li> <b>func: </b> &#60;dict&#62; <br>
		Dictionary of the different columns with the functions to apply. The function's variable must be written using flower brackets '[]' (Example: EXP([]))
</ul>

<b>Returns</b> 

The Virtual Dataframe itself.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 1 AS x, 4 AS y) UNION ALL (SELECT 2 AS x, 9 AS y)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
     x    y  
0    1    4  
1    2    9  
Name: VDF, Number of rows: 2, Number of columns: 2

vdf.apply({'x': 'EXP({})', 'y': 'SQRT({})'})

#Output
                    x      y  
0    2.71828182845905    2.0  
1    7.38905609893065    3.0  
Name: VDF, Number of rows: 2, Number of columns: 2
```

#### applymap

```
vDataframe.applymap(self, func: str, numeric_only: bool = True)
```
Apply the corresponding function to all the vDataframe columns. <br>

<b>Parameters</b> 

<ul>
	<li> <b>func: </b> &#60;str&#62; <br>
		The function to apply. The function's variable must be written using flower brackets '[]' (Example: EXP([]))
	<li> <b>numeric_only: </b> &#60;bool&#62;, optional <br>
		Bool to apply the function only on the vDataframe numerical columns.
</ul>

<b>Returns</b> 

The Virtual Dataframe itself.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 1 AS x, 4 AS y) UNION ALL (SELECT 2 AS x, 9 AS y)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
     x    y  
0    1    4  
1    2    9  
Name: VDF, Number of rows: 2, Number of columns: 2

vdf.applymap('EXP({})')

#Output
                    x                   y  
0    2.71828182845905    54.5981500331442  
1    7.38905609893065    8103.08392757538  
Name: VDF, Number of rows: 2, Number of columns: 2
```

#### asfreq

```
vDataframe.asfreq(self, ts: str, rule: str, method: dict, by: list = [])
```
Slice the time series using a specific rules and a method for each column. <br>

<b>Parameters</b> 

<ul>
	<li> <b>ts: </b> &#60;str&#62; <br>
		The time series column to use.
	<li> <b>rule: </b> &#60;str&#62; <br>
		The slice rule to use (it must be an interval). 
	<li> <b>method: </b> &#60;dict&#62; <br>
		A dictionary of different columns to use and the interpolation method to use. The method can be in [bfill (Back Propagation), ffill (First Element Propagation), linear (Linear Interpolation)]
	<li> <b>by: </b> &#60;list&#62;, optional <br>
		The columns used to group the elements.
</ul>

<b>Returns</b> 

The Sliced Virtual Dataframe.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
sm.sort(["id", "time"])

#Output
                    time          val    id  
0    2014-01-01 11:00:00    0.0290000     0  
1    2014-01-01 13:45:00    0.2770000     0  
2    2014-01-02 10:45:00    0.3210000     0  
3    2014-01-02 11:15:00    0.3050000     0  
4    2014-01-02 13:45:00    0.3580000     0  
...                  ...          ...   ...  
Name: smart_meters, Number of rows: 11844, Number of columns: 3

sm.asfreq(ts = "time", rule = "5 minutes", method = {"val": "linear"}, by = ["id"])

#Output
                    time    id                  val  
0    2014-01-01 11:00:00     0                0.029  
1    2014-01-01 12:00:00     0    0.119181818181818  
2    2014-01-01 13:00:00     0    0.209363636363636  
3    2014-01-01 14:00:00     0     0.27752380952381  
4    2014-01-01 15:00:00     0    0.279619047619048  
...                  ...   ...                  ...  
Name: smart_meters, Number of rows: 148189, Number of columns: 3
```

#### astype

```
vDataframe.astype(self, dtype: dict)
```
Convert the different columns to the input types. <br>

<b>Parameters</b> 

<ul>
	<li> <b>dtype: </b> &#60;dict&#62; <br>
		A dictionary of different columns and the types to use for the conversion.
</ul>

<b>Returns</b> 

The Virtual Dataframe.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT True AS x, 4 AS y) UNION ALL (SELECT False AS x, 9 AS y)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
         x    y  
0     True    4  
1    False    9  
Name: VDF, Number of rows: 2, Number of columns: 2

vdf.astype({"x": "int"})

#Output
     x    y  
0    1    4  
1    0    9  
Name: VDF, Number of rows: 2, Number of columns: 2
```

#### at_time

```
vDataframe.at_time(self, ts: str, time: str)
```
Filter the elements of the vDataframe by considering only the events happening at the exact time. <br>

<b>Parameters</b> 

<ul>
	<li> <b>ts: </b> &#60;str&#62; <br>
		The time series column to use.
	<li> <b>time: </b> &#60;str&#62; <br>
		The time to consider.
</ul>

<b>Returns</b> 

The Virtual Dataframe itself.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)

#Output
                    time          val    id  
0    2014-01-01 01:15:00    0.0370000     2  
1    2014-01-01 02:30:00    0.0800000     5  
2    2014-01-01 03:00:00    0.0810000     1  
3    2014-01-01 05:00:00    1.4890000     3  
4    2014-01-01 06:00:00    0.0720000     5  
...                  ...          ...   ...  
Name: smart_meters, Number of rows: 11844, Number of columns: 3

sm.at_time(ts = "time", time = "12:00")

#Output
                    time          val    id  
0    2014-01-04 12:00:00    0.0760000     2  
1    2014-01-09 12:00:00    0.1610000     6  
2    2014-01-15 12:00:00    0.0490000     9  
3    2014-01-19 12:00:00    0.0200000     4  
4    2014-01-21 12:00:00    0.1440000     7  
...                  ...          ...   ...  
Name: smart_meters, Number of rows: 140, Number of columns: 3
```

#### avg / mean

```
vDataframe.avg(columns: list = [])
```
Aggregate the different columns by computing the average of each one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe Columns. If this parameter is empty, all the numerical columns of the vDataframe will be aggregated.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the avg (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.avg()

#Output
                              avg  
"age"            30.1524573721163  
"body"            164.14406779661  
"survived"      0.364667747163695  
"pclass"         2.28444084278768  
"parch"         0.378444084278768  
"fare"           33.9637936739659  
"sibsp"         0.504051863857374
```

#### bar

```
Dataframe.bar(
			self,
			columns: list,
			method: str = "density",
			of: str = "",
			max_cardinality: tuple = (6, 6),
			h: tuple = (None, None),
			limit_distinct_elements: int = 200,
			hist_type: str = "auto")
```
Draw the corresponding variables Bar Chart. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62; <br>
		List of the vDataframe Columns.
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		count | density | avg | min | max | sum <br>
		count (default): count is used as aggregation <br>
		density: density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed
	<li> <b>of: </b> &#60;str&#62;, optional <br>
		The column used to compute the aggregation. This parameter is used only if "method" in [avg | min |max | sum]
	<li> <b>max_cardinality: </b> &#60;tuple&#62;, optional <br>
		The maximum cardinality of each column. Under this number the column is automatically considered as categorical.
	<li> <b>h: </b> &#60;tuple&#62;, optional <br>
		The interval size of each column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically.
	<li> <b>limit_distinct_elements: </b> &#60;int&#62;, optional <br>
		The maximum number of distinct elements. The other categories will be ignored.
	<li> <b>hist_type: </b> &#60;positive int&#62;, optional <br>
		The Bar Chart type. It can be in [fully_stacked | stacked | auto]
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.bar(columns = ["age", "pclass"], method = "avg", of = "survived")
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/bar2D.png" width="400" /></p>

```
titanic.bar(columns = ["age", "pclass"], method = "density", hist_type = "fully_stacked")
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/fully_stacked_bar.png" width="400"/></p>

#### beta

```
vDataframe.beta(columns: list = [])
```
Compute the beta matrix of the corresponding vDataframe columns. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe columns. If this parameter is empty, the method will consider all the numerical columns.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the matrix (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.beta(columns = ["age", "fare", "pclass"])

#Output
                            "age"                "fare"               "pclass"  
"age"                          1     0.696124885853721     -0.0234150242013145  
"fare"        1.4365238484091967                     1    -0.00898230868463811  
"pclass"      -42.70762188423708    -111.3299525889417                       1
```

#### between_time

```
vDataframe.between_time(self, ts: str, start_time: str, end_time: str)
```
Filter the elements of the vDataframe by considering only the events happening at the time range. <br>

<b>Parameters</b> 

<ul>
	<li> <b>ts: </b> &#60;str&#62; <br>
		The time series column to use.
	<li> <b>start_time: </b> &#60;str&#62; <br>
		The start time.
	<li> <b>end_time: </b> &#60;str&#62; <br>
		The end time.
</ul>

<b>Returns</b> 

The Virtual Dataframe itself.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)

#Output
                    time          val    id  
0    2014-01-01 01:15:00    0.0370000     2  
1    2014-01-01 02:30:00    0.0800000     5  
2    2014-01-01 03:00:00    0.0810000     1  
3    2014-01-01 05:00:00    1.4890000     3  
4    2014-01-01 06:00:00    0.0720000     5  
...                  ...          ...   ...  
Name: smart_meters, Number of rows: 11844, Number of columns: 3

sm.between_time(ts = "time", start_time = "12:00", end_time = "14:00")

#Output
                    time          val    id  
0    2014-01-01 13:00:00    0.6220000     4  
1    2014-01-01 13:45:00    0.2770000     0  
2    2014-01-02 12:30:00    0.3970000     5  
3    2014-01-02 13:45:00    0.3580000     0  
4    2014-01-03 12:15:00    0.1030000     8  
...                  ...          ...   ...  
Name: smart_meters, Number of rows: 1151, Number of columns: 3
```

#### boxplot

```
vDataframe.boxplot(self, columns: list = [])
```
Draw the Boxplot of the different vDataframe columns. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe columns. If this parameter is empty, the method will consider all the numerical columns.
</ul>

<b>Returns</b> 

The Virtual Dataframe itself.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_iris
iris = load_iris(cur)
iris.boxplot(columns = ["PetalLengthCm", "PetalWidthCm", "SepalLengthCm"])
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/boxplot.png" width="400" /></p>

#### catcol

```
vDataframe.catcol(self, max_cardinality: int = 12)
```
Returns all the different vDataframe categorical columns. <br>

<b>Parameters</b> 

<ul>
	<li> <b>max_cardinality: </b> &#60;int&#62;, optional <br>
		The maximum cardinality of each column. Under this number the column is automatically considered as categorical.
</ul>

<b>Returns</b> 

List of all the categorical columns.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.catcol()

#Output
['"survived"', '"sex"', '"pclass"', '"embarked"', '"parch"', '"sibsp"']
```

#### copy

```
vDataframe.copy(self)
```
Return a copy of the vDataframe. <br>

<b>Returns</b> 

The copy of the vDataframe.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic2 = titanic.copy() # titanic2 is now a copy of titanic
```

#### corr

```
vDataframe.corr(
				self, 
				columns: list = [], 
				method: str = "pearson",
				cmap: str = "",
				round_nb: int = 3,
				show: bool = True)
```
Compute the correlation matrix of the vDataframe. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe columns. If this parameter is empty, the method will consider all the numerical columns.
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		The method must be in pearson (Pearson Coefficient) | kendall (Kendall Coefficient) | spearman (Spearman Coefficient) | biserial (Biserial Point) | cramer (Cramer'sV)
	<li> <b>cmap: </b> &#60;str&#62;, optional <br>
		Color Maps.
	<li> <b>round_nb: </b> &#60;int&#62;, optional <br>
		Integer used to round the numerical values.
	<li> <b>show: </b> &#60;bool&#62;, optional <br>
		Display the result using matplotlib.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the matrix (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.corr()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/corr.png" width="400" /></p>

#### cov

```
vDataframe.cov(self, columns: list = [])
```
Compute the covariance matrix of the vDataframe. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe columns. If this parameter is empty, the method will consider all the numerical columns.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the matrix (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.cov(columns = ["survived", "age", "fare"])

#Output
                        "survived"                 "age"              "fare"  
"survived"       0.231685181342251    -0.297583583247234    6.69214075159394  
"age"           -0.297583583247234      208.169014723609    145.057125218791  
"fare"            6.69214075159394      145.057125218791    2769.36114247479 
```

#### count

```
vDataframe.count(self, columns: list = [], percent: bool = True)
```
Aggregate the different columns by computing the count (number of non-NULL element) of each one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe Columns. If this parameter is empty, the method will consider all the numerical columns.
	<li> <b>percent: </b> &#60;list&#62;, optional <br>
		If true, compute the percent of non-NULL value of each column.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the counts (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.count()

#Output
                  count    percent  
"age"             997.0     80.794  
"body"            118.0      9.562  
"survived"       1234.0      100.0  
"ticket"         1234.0      100.0  
"home.dest"       706.0     57.212  
"cabin"           286.0     23.177  
"sex"            1234.0      100.0  
"pclass"         1234.0      100.0  
"embarked"       1232.0     99.838  
"parch"          1234.0      100.0  
"fare"           1233.0     99.919  
"name"           1234.0      100.0  
"boat"            439.0     35.575  
"sibsp"          1234.0      100.0
```

#### cummax

```
vDataframe.cummax(
			   self, 
			   name: str, 
			   column: str, 
			   by: list = [], 
			   order_by: list = [])
```
Add a new column to the vDataframe which is the cumulative max of another one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the new feature.
	<li> <b>column: </b> &#60;str&#62; <br>
		The column used to compute the cumulative max.
	<li> <b>by: </b> &#60;list&#62;, optional <br>
		The columns used to group the vDataframe elements.
	<li> <b>order_by: </b> &#60;list&#62;, optional <br>
		The columns used to order the vDataframe elements. If it is empty, the vDataframe will be ordered by the input column.
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
sm.cummax(name = "val_cummax", column = "val", by = ["id"], order_by = ["time"])

#Output
                     time          val    id    val_cummax  
0     2014-01-01 11:00:00    0.0290000     0     0.0290000  
1     2014-01-01 13:45:00    0.2770000     0     0.2770000  
2     2014-01-02 10:45:00    0.3210000     0     0.3210000  
3     2014-01-02 11:15:00    0.3050000     0     0.3210000  
4     2014-01-02 13:45:00    0.3580000     0     0.3580000  
5     2014-01-02 15:30:00    0.1150000     0     0.3580000  
6     2014-01-03 08:30:00    0.0710000     0     0.3580000  
7     2014-01-04 23:45:00    0.3230000     0     0.3580000  
8     2014-01-06 01:15:00    0.0850000     0     0.3580000  
9     2014-01-06 21:45:00    0.7130000     0     0.7130000  
...                   ...          ...   ...           ...  
Name: smart_meters, Number of rows: 11844, Number of columns: 4
```

#### cummin

```
vDataframe.cummin(
			   self, 
			   name: str, 
			   column: str, 
			   by: list = [], 
			   order_by: list = [])
```
Add a new column to the vDataframe which is the cumulative min of another one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the new feature.
	<li> <b>column: </b> &#60;str&#62; <br>
		The column used to compute the cumulative min.
	<li> <b>by: </b> &#60;list&#62;, optional <br>
		The columns used to group the vDataframe elements.
	<li> <b>order_by: </b> &#60;list&#62;, optional <br>
		The columns used to order the vDataframe elements. If it is empty, the vDataframe will be ordered by the input column.
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
sm.cummin(name = "val_cummin", column = "val", by = ["id"], order_by = ["time"])

#Output
                     time          val    id    val_cummin  
0     2014-01-01 11:00:00    0.0290000     0     0.0290000  
1     2014-01-01 13:45:00    0.2770000     0     0.0290000  
2     2014-01-02 10:45:00    0.3210000     0     0.0290000  
3     2014-01-02 11:15:00    0.3050000     0     0.0290000  
4     2014-01-02 13:45:00    0.3580000     0     0.0290000  
5     2014-01-02 15:30:00    0.1150000     0     0.0290000  
6     2014-01-03 08:30:00    0.0710000     0     0.0290000  
7     2014-01-04 23:45:00    0.3230000     0     0.0290000  
8     2014-01-06 01:15:00    0.0850000     0     0.0290000  
9     2014-01-06 21:45:00    0.7130000     0     0.0290000  
...                   ...          ...   ...           ...  
Name: smart_meters, Number of rows: 11844, Number of columns: 4
```

#### cumprod

```
vDataframe.cumprod(
			   self, 
			   name: str, 
			   column: str, 
			   by: list = [], 
			   order_by: list = [])
```
Add a new column to the vDataframe which is the cumulative product of another one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the new feature.
	<li> <b>column: </b> &#60;str&#62; <br>
		The column used to compute the cumulative product.
	<li> <b>by: </b> &#60;list&#62;, optional <br>
		The columns used to group the vDataframe elements.
	<li> <b>order_by: </b> &#60;list&#62;, optional <br>
		The columns used to order the vDataframe elements. If it is empty, the vDataframe will be ordered by the input column.
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
sm.cumprod(name = "val_cumprod", column = "val", by = ["id"], order_by = ["time"])

#Output
                     time          val    id             val_cumprod  
0     2014-01-01 11:00:00    0.0290000     0                   0.029  
1     2014-01-01 13:45:00    0.2770000     0                0.008033  
2     2014-01-02 10:45:00    0.3210000     0             0.002578593  
3     2014-01-02 11:15:00    0.3050000     0          0.000786470865  
4     2014-01-02 13:45:00    0.3580000     0        0.00028155656967  
5     2014-01-02 15:30:00    0.1150000     0      3.237900551205e-05  
6     2014-01-03 08:30:00    0.0710000     0    2.29890939135555e-06  
7     2014-01-04 23:45:00    0.3230000     0    7.42547733407843e-07  
8     2014-01-06 01:15:00    0.0850000     0    6.31165573396666e-08  
9     2014-01-06 21:45:00    0.7130000     0    4.50021053831823e-08  
...                   ...          ...   ...                     ...  
Name: smart_meters, Number of rows: 11844, Number of columns: 4
```

#### cumsum

```
vDataframe.cumsum(
			   self, 
			   name: str, 
			   column: str, 
			   by: list = [], 
			   order_by: list = [])
```
Add a new column to the vDataframe which is the cumulative sum of another one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the new feature.
	<li> <b>column: </b> &#60;str&#62; <br>
		The column used to compute the cumulative sum.
	<li> <b>by: </b> &#60;list&#62;, optional <br>
		The columns used to group the vDataframe elements.
	<li> <b>order_by: </b> &#60;list&#62;, optional <br>
		The columns used to order the vDataframe elements. If it is empty, the vDataframe will be ordered by the input column.
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
sm.cumsum(name = "val_cumsum", column = "val", by = ["id"], order_by = ["time"])

#Output
                     time          val    id    val_cumsum  
0     2014-01-01 11:00:00    0.0290000     0     0.0290000  
1     2014-01-01 13:45:00    0.2770000     0     0.3060000  
2     2014-01-02 10:45:00    0.3210000     0     0.6270000  
3     2014-01-02 11:15:00    0.3050000     0     0.9320000  
4     2014-01-02 13:45:00    0.3580000     0     1.2900000  
5     2014-01-02 15:30:00    0.1150000     0     1.4050000  
6     2014-01-03 08:30:00    0.0710000     0     1.4760000  
7     2014-01-04 23:45:00    0.3230000     0     1.7990000  
8     2014-01-06 01:15:00    0.0850000     0     1.8840000  
9     2014-01-06 21:45:00    0.7130000     0     2.5970000  
...                   ...          ...   ...           ...  
Name: smart_meters, Number of rows: 11844, Number of columns: 4
```

#### current_relation

```
vDataframe.current_relation(self)
``` 

<b>Returns</b> 

Returns the vDataframe current relation.

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].fillna()
titanic.current_relation()

#Output
(SELECT COALESCE("age", 30.1524573721163) AS "age", "body" AS "body", "survived" AS "survived", "ticket" AS "ticket", "home.dest" AS "home.dest", "cabin" AS "cabin", "sex" AS "sex", "pclass" AS "pclass", "embarked" AS "embarked", "parch" AS "parch", "fare" AS "fare", "name" AS "name", "boat" AS "boat", "sibsp" AS "sibsp" FROM (SELECT "age" AS "age", "body" AS "body", "survived" AS "survived", "ticket" AS "ticket", "home.dest" AS "home.dest", "cabin" AS "cabin", "sex" AS "sex", "pclass" AS "pclass", "embarked" AS "embarked", "parch" AS "parch", "fare" AS "fare", "name" AS "name", "boat" AS "boat", "sibsp" AS "sibsp" FROM public.titanic) t1) final_table
```

#### datecol

```
vDataframe.datecol(self)
```
Returns all the timestamps columns. <br>

<b>Returns</b> 

List of all the timestamps columns.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
sm.datecol()

#Output
['"time"']
```

#### describe

```
vDataframe.describe(
				 self, 
				 method: str = "numerical", 
				 columns: list = [], 
				 unique: bool = True)
```
Summarise the dataset with mathematical information. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		numerical | categorical <br>
		numerical (default): This mode is used to have only numerical information. Other types are ignored. <br>
		categorical: This mode is available for any type. 
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		The columns used to compute the mathematical information. If this parameter is empty, the method will consider all the vDataframe columns when the method is 'categorical' otherwise it will only consider the numerical columns.
	<li> <b>unique: </b> &#60;bool&#62;, optional <br>
		Include the cardinality of each element in the computation
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the mathematical information (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)

#numerical
titanic.describe()

#Output
              count                 mean                  std   <br>
age             997     30.1524573721163     14.4353046299159   <br>
body            118      164.14406779661     96.5760207557808   <br>
fare           1233      33.963793673966     52.6460729831293   <br>
parch          1234    0.378444084278768    0.868604707790393   <br>
pclass         1234     2.28444084278768    0.842485636190292   <br>
sibsp          1234    0.504051863857374     1.04111727241629   <br>
survived       1234    0.364667747163696    0.481532018641288   <br>
               min       25%        50%        75%   <br>
age           0.33      21.0       28.0       39.0   <br>
body           1.0     79.25      160.5      257.5   <br>
fare           0.0    7.8958    14.4542    31.3875   <br>
parch          0.0       0.0        0.0        0.0   <br>
pclass         1.0       1.0        3.0        3.0   <br>
sibsp          0.0       0.0        0.0        1.0   <br>
survived       0.0       0.0        0.0        1.0   <br>

#categorical
titanic.describe(method = "categorical")

#Output
                         dtype    unique    count   <br>
"age"             numeric(6,3)        96      997   <br>
"body"                     int       118      118   <br>
"survived"                 int         2     1234   <br>
"ticket"           varchar(36)       887     1234   <br>
"home.dest"       varchar(100)       359      706   <br>
"cabin"            varchar(30)       182      286   <br>
"sex"              varchar(20)         2     1234   <br>
"pclass"                   int         3     1234   <br>
"embarked"         varchar(20)         3     1232   <br>
"parch"                    int         8     1234   <br>
"fare"           numeric(10,5)       277     1233   <br>
"name"            varchar(164)      1232     1234   <br>
"boat"            varchar(100)        26      439   <br>
"sibsp"                    int         7     1234   <br>
                                  top    top_percent  
"age"                          24.000          4.413  
"body"                              1          0.847  
"survived"                          0         63.533  
"ticket"                     CA. 2343           0.81  
"home.dest"              New York, NY          8.782  
"cabin"                   C23 C25 C27          2.098  
"sex"                            male         65.964  
"pclass"                            3         53.728  
"embarked"                          S          70.86  
"parch"                             0         76.904  
"fare"                        8.05000          4.704  
"name"           Connolly, Miss. Kate          0.162  
"boat"                             13          8.428  
"sibsp"                             0         67.747
```

#### drop

```
vDataframe.drop(self, columns: list = [])
```
Drop the selected columns from the vDataframe. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe columns. 
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT True AS x, 4 AS y) UNION ALL (SELECT False AS x, 9 AS y)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
         x    y  
0     True    4  
1    False    9  
Name: VDF, Number of rows: 2, Number of columns: 2

vdf.drop(["x"])

#Output
     y  
0    4  
1    9  
Name: y, Number of rows: 2, dtype: int
```

#### drop_duplicates

```
vDataframe.drop_duplicates(self, columns: list = [])
```
Drop the vDataframe duplicates (the duplicates are defined according to specific columns of the vDataframe).  <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe columns. 
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 1 AS x, 4 AS y) UNION ALL (SELECT 1 AS x, 4 AS y) UNION ALL (SELECT 1 AS x, 5 AS y)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
     x    y  
0    1    4  
1    1    4  
2    1    5  
Name: VDF, Number of rows: 3, Number of columns: 2

vdf.drop_duplicates()

#Output
     x    y  
0    1    4  
1    1    5  
Name: VDF, Number of rows: 2, Number of columns: 2
```

#### dropna

```
vDataframe.dropna(self, columns: list = [])
```
Drop the vDataframe missing values.  <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe columns to consider. If this parameter is empty, it will filter all the rows having at least one missing element.
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 1 AS x, NULL AS y) UNION ALL (SELECT 1 AS x, 4 AS y) UNION ALL (SELECT 1 AS x, 5 AS y)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
     x       y  
0    1    None  
1    1       4  
2    1       5  
Name: VDF, Number of rows: 3, Number of columns: 2

vdf.dropna()

#Output
     x    y  
0    1    4  
1    1    5  
Name: VDF, Number of rows: 2, Number of columns: 2
```

#### dsn_restart

```
vDataframe.dsn_restart(self)
```
Set a new vDataframe cursor connection using the stored DSN. This method is useful if the connection to the Vertica DB failed. <br>

#### dtypes

```
vDataframe.dtypes(self)
```
Returns all the vDataframe columns types.  <br>

<b>Returns</b> 

The <b>tablesample</b> type containing the columns types (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.dtypes()

#Output
                         dtype  
"age"             numeric(6,3)  
"body"                     int  
"survived"                 int  
"ticket"           varchar(36)  
"home.dest"       varchar(100)  
"cabin"            varchar(30)  
"sex"              varchar(20)  
"pclass"                   int  
"embarked"         varchar(20)  
"parch"                    int  
"fare"           numeric(10,5)  
"name"            varchar(164)  
"boat"            varchar(100)  
"sibsp"                    int
```

#### duplicated

```
vDataframe.duplicated(self, columns: list = [], count: bool = False)
```
Find all the vDataframe duplicates (the duplicates are defined according to specific columns of the vDataframe).  <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe columns. 
	<li> <b>count: </b> &#60;bool&#62;, optional <br>
		If True, the function will return the number of duplicates.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the duplicates (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 1 AS x, 4 AS y) UNION ALL (SELECT 1 AS x, 4 AS y) UNION ALL (SELECT 1 AS x, 5 AS y)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
     x    y  
0    1    4  
1    1    4  
2    1    5  
Name: VDF, Number of rows: 3, Number of columns: 2

vdf.duplicated()

#Output
     x    y    occurrence  
0    1    4             2  
Name: Duplicated Rows, Number of rows: 1, Number of columns: 3
```

#### empty

```
vDataframe.empty(self)
```
Returns True if the vDataframe is empty. <br>

#### eval

```
vDataframe.eval(self, name: str, expr: str)
```
Evaluate an expression and create a new column if the expression is correct.  <br>

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the new column
	<li> <b>expr: </b> &#60;str&#62; <br>
		The expression used to create the new column
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 2 AS x, 4 AS y) UNION ALL (SELECT 3 AS x, 4 AS y) UNION ALL (SELECT 10 AS x, 5 AS y)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")


#Output
      x    y  
0     2    4  
1     3    4  
2    10    5  
Name: VDF, Number of rows: 3, Number of columns: 2

vdf.eval("z", "x * y")

#Output
      x    y     z  
0     2    4     8  
1     3    4    12  
2    10    5    50  
Name: VDF, Number of rows: 3, Number of columns: 3
```

#### expected_store_usage

```
vDataframe.expected_store_usage(self, unit = 'b')
```
Expected data volume if the final relation is stored in the Database.  <br>

<b>Parameters</b> 

<ul>
	<li> <b>unit: </b> &#60;str&#62;, optional <br>
		Storage Unit, can be in [b | kb | mb | gb | tb]
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the expected store usage of each column (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.expected_store_usage(unit = 'kb')

#Output
                 expected_size (kb)    max_size (kb)             type  
"age"                  0.0087890625     8.7626953125     numeric(6,3)  
"body"                  0.306640625            7.375              int  
"survived"              1.205078125           77.125              int  
"ticket"               8.2001953125       43.3828125      varchar(36)  
"home.dest"            13.130859375       68.9453125     varchar(100)  
"cabin"                   1.0390625       8.37890625      varchar(30)  
"sex"                      5.640625       24.1015625      varchar(20)  
"pclass"                1.205078125           77.125              int  
"embarked"                 1.203125          24.0625      varchar(20)  
"parch"                 1.205078125           77.125              int  
"fare"                 0.0146484375    18.0615234375    numeric(10,5)  
"name"                31.9521484375      197.6328125     varchar(164)  
"boat"                 0.6318359375      42.87109375     varchar(100)  
"sibsp"                 1.205078125           77.125              int  
separator               16.87109375      16.87109375                   
header                   0.11328125       0.11328125                   
rawsize               83.9326171875     769.05859375                  
```

#### fillna

```
vDataframe.fillna(
			   self,
			   val: dict = {},
			   method: dict = {},
			   numeric_only: bool = False)
```
Fill the missing values using the input methods. If the parameters val and method are empty, all the missing values will be filled automatically (using the average of the column for the numerical columns and the mode for the categorical ones) <br>

<b>Parameters</b> 

<ul>
	<li> <b>val: </b> &#60;dict&#62;, optional <br>
		Dictionary of columns with the constant value used to fill their missing values.
	<li> <b>method: </b> &#60;dict&#62;, optional <br>
		Dictionary of columns with the method used to fill their missing values. The method can be in [avg | median | mode]. For more flexibility, use the method <b>fillna</b> of the vColumn. 
	<li> <b>numeric_only: </b> &#60;bool&#62;, optional <br>
		If true, only the numerical columns will be filled
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 2 AS x, NULL AS y) UNION ALL (SELECT NULL AS x, 4 AS y) UNION ALL (SELECT 10 AS x, 5 AS y)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")


#Output
        x       y  
0       2    None  
1    None       4  
2      10       5  
Name: VDF, Number of rows: 3, Number of columns: 2

vdf.fillna()

#Output
        x      y  
0     2.0    4.5  
1     6.0    4.0  
2    10.0    5.0  
Name: VDF, Number of rows: 3, Number of columns: 2
```

#### filter

```
vDataframe.filter(self, expr: str = "", conditions: list = [])
```
Filter the elements of the vDataframe using an expression or multiple conditions. <br>

<b>Parameters</b> 

<ul>
	<li> <b>val: </b> &#60;expr&#62;, optional <br>
		The expression used to filter the data.
	<li> <b>conditions: </b> &#60;list&#62;, optional <br>
		A list of conditions used to filter the data. 
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 2 AS x, 1 AS y) UNION ALL (SELECT 10 AS x, 4 AS y) UNION ALL (SELECT 10 AS x, 5 AS y)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
      x    y  
0     2    1  
1    10    4  
2    10    5  
Name: VDF, Number of rows: 3, Number of columns: 2

vdf.filter(expr = "x = 10")

#Output
      x    y  
0    10    4  
1    10    5  
Name: VDF, Number of rows: 2, Number of columns: 2
```

#### first

```
vDataframe.first(self, ts: str, offset: str)
```
Keep only the first events of the specific time series. <br>

<b>Parameters</b> 

<ul>
	<li> <b>ts: </b> &#60;str&#62; <br>
		The time series column.
	<li> <b>offset: </b> &#60;list&#62;, optional <br>
		The offset time interval used to filter the data. 
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
# We only keep the first day of the dataset
sm.first(ts = "time", offset = "1 day")

#Output
                    time          val    id  
0    2014-01-01 01:15:00    0.0370000     2  
1    2014-01-01 02:30:00    0.0800000     5  
2    2014-01-01 03:00:00    0.0810000     1  
3    2014-01-01 05:00:00    1.4890000     3  
4    2014-01-01 06:00:00    0.0720000     5  
...                  ...          ...   ...  
Name: smart_meters, Number of rows: 20, Number of columns: 3
```

#### get_columns

```
vDataframe.get_columns(self)
```
Returns the vDataframe columns. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
sm.get_columns()

#Output
['"time"', '"val"', '"id"']
```

#### groupby

```
vDataframe.groupby(self, columns: list, expr: list = [])
```
Group the different categories of the input columns and compute the different aggregations. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62; <br>
		List of the columns to group with.
	<li> <b>expr: </b> &#60;list&#62;, optional <br>
		List of the different aggregations to apply. 
</ul>

<b>Returns</b> 

A new vDataframe corresponding to the group-by result. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.groupby(columns = ["pclass"], expr = ["AVG(survived)", "COUNT(*)"])

#Output
     pclass                  AVG    COUNT  
0         1    0.612179487179487      312  
1         2    0.416988416988417      259  
2         3    0.227752639517345      663  
Name: titanic, Number of rows: 3, Number of columns: 3
```

#### head

```
vDataframe.head(self, limit: int = 5)
```
Returns the vDataframe first elements. <br>

<b>Parameters</b> 

<ul>
	<li> <b>limit: </b> &#60;int&#62; <br>
		The number of elements to return.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the head of the vDataframe (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
sm.head(limit = 10)

#Output
                     time          val    id  
0     2014-01-01 01:15:00    0.0370000     2  
1     2014-01-01 02:30:00    0.0800000     5  
2     2014-01-01 03:00:00    0.0810000     1  
3     2014-01-01 05:00:00    1.4890000     3  
4     2014-01-01 06:00:00    0.0720000     5  
5     2014-01-01 07:15:00    2.3060000     9  
6     2014-01-01 07:45:00    0.1020000     4  
7     2014-01-01 10:45:00    0.0970000     8  
8     2014-01-01 11:00:00    0.0290000     0  
9     2014-01-01 11:00:00    0.5060000     6  
...                   ...          ...   ...  
Name: smart_meters, Number of rows: 11844, Number of columns: 3
```

#### help

```
vDataframe.help(self)
```
Prints information about the vDataframe. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.help()

#Output

#############################
#                           #
# Vertica Virtual Dataframe #
#                           #
#############################

The vDataframe is a Python object which will keep in mind all the user modifications in order to use an optimised SQL query. It will send the query to the database which will use its aggregations to compute fast results. It is created using a view or a table stored in the user database and a database cursor. It will create for each column of the table a vColumn (Vertica Virtual Column) which will store for each column its name, its imputations and allows to do easy modifications and explorations.

vColumn and vDataframe coexist and one can not live without the other. vColumn will use the vDataframe information and reciprocally. It is imperative to understand both structures to know how to use the entire object.

When the user imputes or filters the data, the vDataframe gets in memory all the transformations to select for each query the needed data in the input relation.

As the vDataframe will try to keep in mind where the transformations occurred in order to use the appropriate query, it is highly recommended to save the vDataframe when the user has done a lot of transformations in order to gain in efficiency (using the save method). We can also see all the modifications using the history method.

If you find any difficulties using vertica_ml_python, please contact me: badr.ouali@microfocus.com / I'll be glad to help.

For more information about the different methods or the entire vDataframe structure, please see the entire documentation
```


#### hexbin

```
vDataframe.hexbin(
		       self,
		       columns: list,
		       method: str = "count",
		       of: str = "",
		       cmap: str = '',
		       gridsize: int = 10,
		       color: str = "white")
```
Draw the corresponding Hexbin plot. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62; <br>
		The two columns used to draw the hexbin (first will be on the x-axis and the second in the y-axis)
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		count | density | avg | min | max | sum <br>
		count (default): count is used as aggregation <br>
		density: density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed
	<li> <b>of: </b> &#60;str&#62;, optional <br>
		The column used to compute the aggregation. This variable is used only if "method" in [avg | min |max | sum]
	<li> <b>cmap: </b> &#60;str&#62;, optional <br>
		Color Maps.
	<li> <b>gridsize: </b> &#60;int&#62;, optional <br>
		Grid Size.
	<li> <b>color: </b> &#60;str&#62;, optional <br>
		Hexbin outline color.
</ul>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.hexbin(columns = ["age", "parch"], method = "avg", of = "survived")
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/hexbin.png" width="400" /></p>

#### hist

```
Dataframe.hist(
			self,
			columns: list,
			method: str = "density",
			of: str = "",
			max_cardinality: tuple = (6, 6),
			h: tuple = (None, None),
			limit_distinct_elements: int = 200,
			hist_type: str = "auto")
```
Draw the corresponding variables Histogram. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62; <br>
		List of the vDataframe columns.
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		count | density | avg | min | max | sum <br>
		count (default): count is used as aggregation <br>
		density: density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed
	<li> <b>of: </b> &#60;str&#62;, optional <br>
		The column used to compute the aggregation. This parameter is used only if "method" in [avg | min |max | sum]
	<li> <b>max_cardinality: </b> &#60;tuple&#62;, optional <br>
		The maximum cardinality of each column. Under this number the column is automatically considered as categorical.
	<li> <b>h: </b> &#60;tuple&#62;, optional <br>
		The interval size of each column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically.
	<li> <b>limit_distinct_elements: </b> &#60;int&#62;, optional <br>
		The maximum number of distinct elements. The other categories will be ignored.
	<li> <b>hist_type: </b> &#60;positive int&#62;, optional <br>
		The Histogram type. It can be in [multi | stacked | auto]
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.hist(columns = ["age", "pclass"], method = "avg", of = "survived")
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/hist2D.png" width="400" /></p>

```
titanic.hist(columns = ["age", "fare"], hist_type = "multi")
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/multiple_hist.png" width="400" /></p>

#### info

```
Dataframe.info(self)
```
Summarise all the modifications made to the vDataframe. <br>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["sex"].label_encode()
titanic["age"].fillna()
titanic.info()

#Output
The vDataframe was modified many times: 
 * {Sat Nov 23 05:33:55 2019} [Label Encoding]: Label Encoding was applied to the vColumn '"sex"' using the following mapping:
	female => 0	male => 1
 * {Sat Nov 23 05:33:55 2019} [Fillna]: 237 missing values of the vColumn '"age"' were filled.
```

#### isin

```
vDataframe.isin(self, val: dict)
```
Verify if the elements are in the vDataframe. <br>

<b>Parameters</b> 

<ul>
	<li> <b>val: </b> &#60;dict&#62; <br>
		Dictionary of the different columns and the values to check.
</ul>

<b>Returns</b> 

A list of booleans, result of the values checking. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
#We check if there are a 15 years old and a 50 years old passengers in first class 
titanic.isin({"age": [15, 50], "pclass": [1, 1]})

#Output
[True, True]
```

#### join

```
vDataframe.join(
			 self, 
			 input_relation: str = "", 
			 vdf = None, 
			 on: dict = {},
			 how: str = 'natural')
```
Join the vDataframe with another one or another relation. <br>

<b>Parameters</b> 

<ul>
	<li> <b>input_relation: </b> &#60;str&#62;, optional <br>
		The relation to join with the vDataframe.
	<li> <b>vdf: </b> &#60;object&#62;, optional <br>
		The vDataframe to join with the current vDataframe.
	<li> <b>on: </b> &#60;dict&#62;, optional <br>
		Dictionary of the elements which are the main keys of the joins. 
	<li> <b>how: </b> &#60;str&#62;, optional <br>
		The join methods, it must be in [cross | natural | inner | left | right | self]
</ul>

<b>Returns</b> 

The vDataframe of the join. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 0 AS id, 'Fouad' AS name) UNION ALL (SELECT 1 AS id, 'Colin' AS name) UNION ALL (SELECT 2 AS id, 'Badr' AS name)) z"
vdf1 = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
     id     name  
0     0    Fouad  
1     1    Colin  
2     2     Badr  
Name: VDF, Number of rows: 3, Number of columns: 2

relation = "((SELECT 0 AS id, 'Apple' AS fav_fruit) UNION ALL (SELECT 1 AS id, 'Blueberries' AS fav_fruit) UNION ALL (SELECT 2 AS id, 'Mango' AS fav_fruit)) z"
vdf2 = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
     id      fav_fruit  
0     0          Apple  
1     1    Blueberries  
2     2         Mango  
Name: VDF, Number of rows: 3, Number of columns: 2

vdf1.join(vdf = vdf2)

#Output
     id     name      fav_fruit  
0     0    Fouad          Apple  
1     1    Colin    Blueberries  
2     2     Badr         Mango  
Name: VDF, Number of rows: 3, Number of columns: 3
```

#### kurtosis / kurt

```
vDataframe.kurtosis(self, columns: list = [])
```
Aggregate the different columns by computing the unbiased kurtosis using Fisher?s definition (kurtosis of normal = 0.0). <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe Columns. If this parameter is empty, the method will consider all the numerical columns.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the kurtosis (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.kurt()

#Output
                         kurtosis  
"age"            0.15689691331997  
"body"          -1.23864914040606  
"survived"      -1.68576262213743  
"pclass"        -1.34962169484619  
"parch"          22.6438022640172  
"fare"           26.2543152552867  
"sibsp"          19.2138853382802
```

#### last

```
vDataframe.last(self, ts: str, offset: str)
```
Keep only the last events of the specific time series. <br>

<b>Parameters</b> 

<ul>
	<li> <b>ts: </b> &#60;str&#62; <br>
		The time series column.
	<li> <b>offset: </b> &#60;str&#62; <br>
		The offset time interval used to filter the data. 
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
sm.last(ts = "time", offset = "1 day")

#Output
                    time          val    id  
0    2015-09-10 05:00:00    0.0930000     1  
1    2015-09-10 05:30:00    0.1410000     1  
2    2015-09-10 06:45:00    0.6030000     2  
3    2015-09-10 07:15:00    0.8480000     3  
4    2015-09-10 07:30:00    0.0570000     6  
...                  ...          ...   ...  
Name: smart_meters, Number of rows: 20, Number of columns: 3

# We only keep the last day of the dataset
```

#### load

```
vDataframe.load(self, offset: int = -1)
```
Load the vDataframe corresponding to the selected saving. <br>

<b>Parameters</b> 

<ul>
	<li> <b>offset: </b> &#60;list&#62;, optional <br>
		The saving position (-1 for the last one) 
</ul>

<b>Returns</b> 

Create a new vDataframe which is based on the selected saving. <br>

<b>Examples</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.save()
titanic["sex"]

#Output
        sex  
0    female  
1      male  
2    female  
3      male  
4      male  
...     ...  
Name: sex, Number of rows: 1234, dtype: varchar(20)

titanic["sex"].label_encode()
titanic["sex"]

#Output
     sex  
0      0  
1      1  
2      0  
3      1  
4      1  
...  ...  
Name: sex, Number of rows: 1234, dtype: int

titanic = titanic.load()
titanic["sex"]

#Output
        sex  
0    female  
1      male  
2    female  
3      male  
4      male  
...     ...  
Name: sex, Number of rows: 1234, dtype: varchar(20)
```

#### mad

```
vDataframe.mad(self, columns: list = [])
```
Aggregate the different columns by computing the mean absolute deviation of each one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe columns. If this parameter is empty, the method will consider all the numerical columns.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the mad (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.mad()

#Output
                                mad  
"age"            11.254785419447906  
"body"            82.97457627118644  
"survived"      0.46337036268450094  
"pclass"         0.7689071656916803  
"parch"          0.5820801231451393  
"fare"           30.625865942462237  
"sibsp"          0.6829616826333305
```

#### max

```
vDataframe.max(self, columns: list = [])
```
Aggregate the different columns by computing the max of each one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe columns. If this parameter is empty, the method will consider all the numerical columns.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the max (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.max()

#Output
                     max  
"age"               80.0  
"body"             328.0  
"survived"           1.0  
"pclass"             3.0  
"parch"              9.0  
"fare"          512.3292  
"sibsp"              8.0
```

#### median

```
vDataframe.median(self, columns: list = [])
```
Aggregate the different columns by computing the median of each one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe columns. If this parameter is empty, the method will consider all the numerical columns.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the medians (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.median()

#Output
                 median  
"age"              28.0  
"body"            160.5  
"survived"          0.0  
"pclass"            3.0  
"parch"             0.0  
"fare"          14.4542  
"sibsp"             0.0
```

#### memory_usage

```
vDataframe.memory_usage(self)
```
Memory usage of the object in byte (it will never exceed some kb).  <br>

<b>Returns</b> 

The <b>tablesample</b> type containing the memory usage of each column (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.memory_usage(unit = 'kb')

#Output
                 value  
object             687  
"age"              182  
"body"             183  
"survived"         187  
"ticket"           185  
"home.dest"        188  
"cabin"            184  
"sex"              182  
"pclass"           185  
"embarked"         187  
"parch"            184  
"fare"             183  
"name"             183  
"boat"             183  
"sibsp"            184  
total             3267                   
```
#### min

```
vDataframe.min(self, columns: list = [])
```
Aggregate the different columns by computing the min of each one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe columns. If this parameter is empty, the method will consider all the numerical columns.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the min (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.min()

#Output
                 min  
"age"           0.33  
"body"           1.0  
"survived"       0.0  
"pclass"         1.0  
"parch"          0.0  
"fare"           0.0  
"sibsp"          0.0
```

#### nlargest

```
vDataframe.nlargest(self, column: str, n: int = 10)
```
Returns the n largest elements of the vDataframe sorting by a specific column. <br>

<b>Parameters</b> 

<ul>
	<li> <b>column: </b> &#60;str&#62; <br>
		The column used to sort the data.
	<li> <b>n: </b> &#60;int&#62;, optional <br>
		The number of elements to consider.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the vDataframe n largest elements (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.nlargest(column = "fare")

#Output
        age    body    survived      ticket                    
0    36.000    None           1    PC 17755
1    58.000    None           1    PC 17755 
2    35.000    None           1    PC 17755 
           cabin       sex    pclass    embarked    parch         fare   <br>
0    B51 B53 B55      male         1           C        1    512.32920   <br>
1    B51 B53 B55    female         1           C        1    512.32920   <br>
2           B101      male         1           C        0    512.32920   <br>
                                       name    boat    sibsp  
0        Cardeza, Mr. Thomas Drake Martinez       3        0  
1  Cardeza, Mrs. James Warburton Martine...       3        0  
2                    Lesurer, Mr. Gustave J       3        0  
Name: nlargest, Number of rows: 3, Number of columns: 14
```

#### normalize

```
vDataframe.normalize(self, method = "zscore")
```
Normalize all the numerical columns of the vDataframe using the corresponding method. Use the <b>normalize</b> method of each column for more flexibility. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		The method to be used: [zscore | robust_zscore | minmax]
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.normalize()
titanic["fare"]

#Output
                                fare  
0     2.2335228377568673306163744003  
1     2.2335228377568673306163744003  
2     2.2335228377568673306163744003  
3    -0.6451344183800711827483251581  
4     0.2951864297839290254556257484  
...                              ...  
Name: fare, Number of rows: 1234, dtype: float
```

#### nsmallest

```
vDataframe.nsmallest(self, column: str, n: int = 10)
```
Returns the n smallest elements of the vDataframe sorting by a specific column. <br>

<b>Parameters</b> 

<ul>
	<li> <b>column: </b> &#60;str&#62; <br>
		The column used to sort the data.
	<li> <b>n: </b> &#60;int&#62;, optional <br>
		The number of elements to consider.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the vDataframe n smallest elements (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.nsmallest(column = "fare")

#Output
        age    body    survived    ticket    
0    39.000    None           0    112050    
1      None    None           0    112051 
2      None    None           0    112058   
     cabin     sex    pclass    embarked    parch       fare   <br>
0      A36    male         1           S        0    0.00000   <br>
1     None    male         1           S        0    0.00000   <br>
2     B102    male         1           S        0    0.00000   <br>
                                      name    boat    sibsp  
0                   Andrews, Mr. Thomas Jr    None        0  
1    Chisholm, Mr. Roderick Robert Crispin    None        0  
2                         Fry, Mr. Richard    None        0  
Name: nsmallest, Number of rows: 3, Number of columns: 14
```

#### numcol

```
vDataframe.numcol(self)
```
Returns the vDataframe numerical columns. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.numcol()

#Output
['"age"', '"body"', '"survived"', '"pclass"', '"parch"', '"fare"', '"sibsp"']
```

#### pivot_table

```
vDataframe.pivot_table(
					self,
					columns: list,
					method: str = "count",
					of: str = "",
					h: tuple = (None, None),
					max_cardinality: tuple = (20, 20),
					show: bool = True,
					cmap: str = '',
					limit_distinct_elements: int = 1000,
					with_numbers: bool = True)
```
Draw the corresponding pivot table. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62; <br>
		The two columns used to build the pivot table.
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		count | density | avg | min | max | sum <br>
		count (default): count is used as aggregation <br>
		density: density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed.
	<li> <b>of: </b> &#60;str&#62;, optional <br>
		The column used to compute the aggregation. This variable is used only if "method" in [avg | min |max | sum]
	<li> <b>max_cardinality: </b> &#60;tuple&#62;, optional <br>
		The maximum cardinality of each column. Under this number the column is automatically considered as categorical.
	<li> <b>h: </b> &#60;tuple&#62;, optional <br>
		The interval size of each column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically. If the column is a date, h represents the interval size in seconds.
	<li> <b>cmap: </b> &#60;str&#62;, optional <br>
		Color Maps
	<li> <b>limit_distinct_elements: </b> &#60;int&#62;, optional <br>
		The maximum number of distinct elements. The other categories will be ignored.
	<li> <b>show: </b> &#60;bool&#62;, optional <br>
		Draw the pivot table using matplotlib.
	<li> <b>with_numbers: </b> &#60;bool&#62;, optional <br>
		If False, draw the pivot table without displaying the numbers.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the pivot table (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method. <br>

<b>Example</b> <br>

```
titanic.pivot_table(columns = ["fare", "survived"])

#Output
     "fare"/"survived"      0      1  
0               [0;47]    698    294  
1              [47;94]     61     97  
2             [94;141]      6     24  
3            [141;188]      6     10  
4            [188;235]      8     10  
5            [235;282]      4     11  
6            [470;517]             4  
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/pivot_table.png" width="400" /></p>

#### plot

```
vDataframe.plot(
		     self, 
		     ts: str,
		     columns: list = [], 
		     start_date: str = "",
		     end_date: str = "")
```
Plot the time series selected columns. <br>

<b>Parameters</b> 

<ul>
	<li> <b>ts: </b> &#60;str&#62; <br>
		The time series used to plot the different elements.
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		The columns to plot. If empty, all the numerical columns will be plotted.
	<li> <b>start_date: </b> &#60;str&#62;, optional <br>
		Start Date.
	<li> <b>end_date: </b> &#60;str&#62;, optional <br>
		End Date.
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
# Slicing and interpolating the time series
sm = sm.asfreq(ts = "time", rule = "30 minutes", method = {"val": "linear"}, by = ["id"])
# Building the features corresponding to the consumption of 3 different homes
sm.eval("id0", "DECODE(id, 0, val, NULL)")
sm.eval("id1", "DECODE(id, 1, val, NULL)")
sm.eval("id2", "DECODE(id, 2, val, NULL)")
# Drawing the time series
sm.plot(ts = "time", columns = ["id0", "id1", "id2"], start_date = "2014-02-01 00:00:00", end_date = "2014-03-01 00:00:00")
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/plot.png" width="400" /></p>

#### product / prod

```
vDataframe.product(self, columns: list = [])
```
Aggregate the different columns by computing the product of each one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe Columns. If this parameter is empty, the method will consider all the numerical columns.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the products (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.prod()

#Output
                                 prod  
"age"                             inf  
"body"          5.04839415885224e+245  
"survived"                        0.0  
"pclass"                          inf  
"parch"                           0.0  
"fare"                            0.0  
"sibsp"                           0.0
```

#### quantile

```
vDataframe.quantile(self, q: list, columns: list = [])
```
Aggregate the different columns by computing the different selected quantiles of each one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>q: </b> &#60;list&#62; <br>
		List of the different quantiles (each element must be in [0,1]).
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe Columns. If this parameter is empty, the method will consider all the numerical columns.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the quantiles (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.quantile(q = [0.1, 0.5, 0.9])

#Output
                 10.0%      50.0%    90.0%  
"age"             14.5       28.0     50.0  
"body"            37.7      160.5    297.3  
"survived"         0.0        0.0      1.0  
"pclass"           1.0        3.0      3.0  
"parch"            0.0        0.0      1.0  
"fare"          7.5892    14.4542    79.13  
"sibsp"            0.0        0.0      1.0
```

#### rank

```
vDataframe.rank(self, order_by: list, method: str = "first", by: list = [], name = "")
```
Compute the rank of the selected column. This method will add the new feature to the vDataframe. <br>

<b>Parameters</b> 

<ul>
	<li> <b>order_by: </b> &#60;list&#62; <br>
		The columns used to order the vDataframe elements. 
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		Method used to compute the Rank, it must be in [first | dense | percent]  
	<li> <b>by: </b> &#60;list&#62;, optional <br>
		The columns used to group the vDataframe elements. <br>
	<li> <b>name: </b> &#60;str&#62;, optional <br>
		Name of the new feature.
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
sm.rank(order_by = ["time"], by = ["id"])

#Output
                    time          val    id    first_rank_time_by_id  
0    2014-01-01 11:00:00    0.0290000     0                        1  
1    2014-01-01 13:45:00    0.2770000     0                        2  
2    2014-01-02 10:45:00    0.3210000     0                        3  
3    2014-01-02 11:15:00    0.3050000     0                        4  
4    2014-01-02 13:45:00    0.3580000     0                        5  
...                  ...          ...   ...                      ...  
Name: smart_meters, Number of rows: 11844, Number of columns: 4
```

#### rolling

```
vDataframe.rolling(
				self, 
				name: str,
				aggr: str, 
				column: str, 
				preceding, 
				following, 
				expr: str = "",
				by: list = [], 
				order_by: list = [], 
				method: str = "rows")
```
Compute a Moving Window. The method will add the new feature to the vDataframe. <br>

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the new feature.
	<li> <b>aggr: </b> &#60;str&#62; <br>
		Aggregation used to compute the Moving Window.
	<li> <b>column: </b> &#60;str&#62; <br>
		The column used to compute the aggregation.
	<li> <b>preceding: </b> &#60;str&#62;, <br>
		Rule for the preceding elements. It can be an integer if the method is set to 'rows' otherwise an interval. It can also be set to 'unbounded' in order to consider all the elements before the event.
	<li> <b>following: </b> &#60;str&#62;, <br>
		Rule for the following elements. It can be an integer if the method is set to 'rows' otherwise an interval. It can also be set to 'unbounded' in order to consider all the elements after the event.
	<li> <b>expr: </b> &#60;str&#62;, optional <br>
		The expression to consider instead of the aggregation. It can be used if a complex Moving Window is needed.
	<li> <b>by: </b> &#60;list&#62;, optional <br>
		The columns used to group the vDataframe elements.
	<li> <b>order_by: </b> &#60;list&#62;, optional <br>
		The columns used to order the vDataframe elements. If it is empty, the vDataframe will be ordered by the selected column.
	<li> <b>method: </b> &#60;list&#62;, optional <br>
		Method used to compute the Moving Window, it must be in [rows | range] (range is only available if the order_by column is a timestamp) <br>
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
# Computing the highest consumption per home one day preceding and one day following the current date
sm.rolling(
		   name = "highest_consumption_1p_1f", 
		   aggr = "max", column = "val", 
		   preceding = "1 days", 
		   following = "1 days", 
		   by = ["id"],
		   order_by = ["time"], 
		   method = "range")

#Output
                     time          val    id    val_cummax  
                    time          val    id    highest_consumption_1p_1f  
0    2014-01-01 11:00:00    0.0290000     0                    0.3210000  
1    2014-01-01 13:45:00    0.2770000     0                    0.3580000  
2    2014-01-02 10:45:00    0.3210000     0                    0.3580000  
3    2014-01-02 11:15:00    0.3050000     0                    0.3580000  
4    2014-01-02 13:45:00    0.3580000     0                    0.3580000  
...                  ...          ...   ...                          ...  
Name: smart_meters, Number of rows: 11844, Number of columns: 4
```

#### sample

```
vDataframe.sample(self, x: float)
```
Returns a sample of the vDataframe relation. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A float which indicate the sample value (must be in [0,1]).
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the sample (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.sample(x = 0.005)

#Output
     cabin       sex    pclass    embarked    parch   <br>
0       C6      male         1           C        0   <br>
1     None      male         2           S        0   <br>
2     None      male         2           S        0   <br>
3       F2      male         2           S        1   <br>
4     None      male         3           Q        0   <br>
5     None    female         3           Q        0   <br>
6     None    female         3           C        1   <br>
         fare                          name    boat    sibsp  
0    75.24170          Beattie, Mr. Thomson       A        0  
1    13.00000         Greenberg, Mr. Samuel    None        0  
2    10.50000         Wheadon, Mr. Edward H    None        0  
3    26.00000    Navratil, Master. Michel M       D        1  
4     7.73330      O Connell, Mr. Patrick D    None        0  
5     7.73330            Smyth, Miss. Julia      13        0  
6    15.24580    Touma, Miss. Maria Youssef       C        1  
Name: Sample(0.005) of titanic, Number of rows: 7, Number of columns: 14
```

#### save

```
vDataframe.save(self)
```
Save the vDataframe current disposition. In case of unwanted operations, it will be possible to go back by loading a saving using the <b>load</b> method. <br>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Examples</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.save()
titanic["sex"]

#Output
        sex  
0    female  
1      male  
2    female  
3      male  
4      male  
...     ...  
Name: sex, Number of rows: 1234, dtype: varchar(20)

titanic["sex"].label_encode()
titanic["sex"]

#Output
     sex  
0      0  
1      1  
2      0  
3      1  
4      1  
...  ...  
Name: sex, Number of rows: 1234, dtype: int

titanic = titanic.load()
titanic["sex"]

#Output
        sex  
0    female  
1      male  
2    female  
3      male  
4      male  
...     ...  
Name: sex, Number of rows: 1234, dtype: varchar(20)
```

#### scatter

```
vDataframe.scatter(
				self,
			  	columns: list,
			  	cat_col: str = "",
			  	max_cardinality: int = 3,
			  	cat_priority: list = [],
			  	with_others: bool = True,
			  	max_nb_points: int = 20000)
```
Draw the scatter plot of the input columns. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;str&#62; <br>
		The two or three columns used to draw the scatter plot.
	<li> <b>catcol: </b> &#60;str&#62;, optional <br>
		The categorical column used as label.
	<li> <b>max_cardinality: </b> &#60;int&#62;, optional <br>
		The maximum cardinality of the categorical column, all the other categories are merged to create the "others" category.
	<li> <b>cat_priority: </b> &#60;list&#62;, optional <br>
		The list of the categories took into account during the computation.
	<li> <b>with_others: </b> &#60;bool&#62;, optional <br>
		Include the "others" category.
	<li> <b>max_nb_points: </b> &#60;int&#62;, optional <br>
		The maximum number of points in the scatter plot. The points are taken randomly from the table.
</ul>

<b>Examples</b> <br>

```
from vertica_ml_python.learn.datasets import load_iris
iris = load_iris(cur)
iris.scatter(columns = ["PetalLengthCm", "SepalLengthCm"], catcol = "Species")
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/scatter1.png" width="400" /></p>

```
iris.scatter(columns = ["PetalLengthCm", "SepalLengthCm", "PetalWidthCm"], catcol = "Species")
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/scatter2.png" width="400" /></p>

#### scatter_matrix

```
vDataframe.scatter(self, columns: list = [])
```
Draw the scatter matrix of the input columns. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;str&#62; <br>
		List of the vDataframe columns. If this parameter is empty, the method will consider all the numerical columns.
</ul>

<b>Examples</b> <br>

```
from vertica_ml_python.learn.datasets import load_iris
iris = load_iris(cur)
iris.scatter_matrix(columns = ["PetalLengthCm", "SepalLengthCm", "PetalWidthCm"])
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/scatter_matrix.png" width="400" /></p>

#### select

```
vDataframe.select(self, columns: list)
```
Select some of the vDataframe columns. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62; <br>
		List of the columns to select.
</ul>

<b>Returns</b> 

A new vDataframe containing only the selected columns. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.select(columns = ['pclass','age'])

#Output
        age    pclass  
0     2.000         1  
1    30.000         1  
2    25.000         1  
3    39.000         1  
4    71.000         1  
...     ...       ...  
Name: titanic, Number of rows: 1234, Number of columns: 2
```

#### sem

```
vDataframe.sem(self, columns: list = [])
```
Aggregate the different columns by computing the unbiased standard error of the mean of each element. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe columns. If this parameter is empty, the method will consider all the numerical columns.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the sem (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.sem()

#Output
                               sem  
"age"            0.457170684605937  
"body"            8.89054334053935  
"survived"      0.0137077946622731  
"pclass"         0.023983078299543  
"parch"         0.0247266111413956  
"fare"            1.49928585339507  
"sibsp"          0.029637534446613
```

#### sessionize

```
vDataframe.sessionize(
				   self,
				   ts: str,
				   by: list = [],
				   session_threshold = "30 minutes",
				   name = "session_id")
```
Create a new feature which will represent the different elements session. A session is defined as a user inactivity during a certain amount of time (called the session threshold). <br>

<b>Parameters</b> 

<ul>
	<li> <b>ts: </b> &#60;str&#62; <br>
		The vDataframe time series.
	<li> <b>by: </b> &#60;list&#62; <br>
		List of the different element used to group the vDataframe (Most of the time it is a user id).
	<li> <b>session_threshold: </b> &#60;str&#62;, optional <br>
		The session threshold. It must be a time interval.
	<li> <b>name: </b> &#60;str&#62;, optional <br>
		Name of the session.
</ul>

<b>Returns</b> 

The vDataframe itself.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT '2013-01-24 07:06:46'::timestamp AS date_time, 0 AS id) UNION ALL (SELECT '2013-01-24 07:07:10'::timestamp AS date_time, 0 AS id) UNION ALL (SELECT '2013-01-24 07:08:11'::timestamp AS date_time, 0 AS id) UNION ALL (SELECT '2013-01-24 09:01:41'::timestamp AS date_time, 0 AS id) UNION ALL (SELECT '2013-01-24 09:10:11'::timestamp AS date_time, 0 AS id)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
               date_time    id  
0    2013-01-24 07:06:46     0  
1    2013-01-24 07:07:10     0  
2    2013-01-24 07:08:11     0  
3    2013-01-24 09:01:41     0  
4    2013-01-24 09:10:11     0  
Name: VDF, Number of rows: 5, Number of columns: 2

vdf.sessionize(ts = "date_time", by = ["id"])

#Output
               date_time    id    session_id  
0    2013-01-24 07:06:46     0             0  
1    2013-01-24 07:07:10     0             0  
2    2013-01-24 07:08:11     0             0  
3    2013-01-24 09:01:41     0             1  
4    2013-01-24 09:10:11     0             1  
Name: VDF, Number of rows: 5, Number of columns: 3
```

#### set_cursor

```
vDataframe.set_cursor(self, cursor)
```
Replace the current cursor with a new one. <br>
<ul>
	<li> <b>cursor: </b> &#60;object&#62; <br>
		A Database cursor.
</ul>

<b>Returns</b> 

The vDataframe itself. 

#### set_dsn

```
vDataframe.set_dsn(self, dsn: str)
```
Replace the current DSN with a new one. <br>
<ul>
	<li> <b>dsn: </b> &#60;str&#62; <br>
		Vertica DSN.
</ul>

<b>Returns</b> 

The vDataframe itself. 

#### shape

```
vDataframe.shape(self)
```
Returns the vDataframe shape (Number of rows and columns). <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.shape()

#Output
(1234, 14)
```

#### skewness / skew

```
vDataframe.skewness(self, columns: list = [])
```
Aggregate the different columns by computing the unbiased skewness of each one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe columns. If this parameter is empty, the method will consider all the numerical columns.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the skewness (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.skew()

#Output
                          skewness  
"age"            0.408876460779437  
"body"          0.0617701251569532  
"survived"        0.56300284427369  
"pclass"        -0.576258567091907  
"parch"           3.79801928269975  
"fare"            4.30069918891405  
"sibsp"            3.7597831472411
```

#### sort

```
vDataframe.sort(self, columns: list = [])
```
Sort the vDataframe using specific columns. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		The columns used to sort the data.
</ul>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.sort(["fare"])

#Output
        fare                                     name    boat    sibsp  
0       None                       Storey, Mr. Thomas    None        0  
1    0.00000    Chisholm, Mr. Roderick Robert Crispin    None        0  
2    0.00000                   Andrews, Mr. Thomas Jr    None        0  
3    0.00000                         Fry, Mr. Richard    None        0  
4    0.00000                    Harrison, Mr. William    None        0  
...      ...                                      ...     ...      ...  
Name: titanic, Number of rows: 1234, Number of columns: 14
```

#### sql_on_off

```
vDataframe.sql_on_off(self)
```
Prints all the sql queries used by the vDataframe for the different computations. If it is already enable, it will turn it off. <br>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.sql_on_off()
titanic.max()

#Output
<i> COMPUTE AGGREGATION(S) </i>

SELECT MAX("age"),
       MAX("body"),
       MAX("survived"),
       MAX("pclass"),
       MAX("parch"),
       MAX("fare"),
       MAX("sibsp")
FROM
  (SELECT "age" AS "age",
          "body" AS "body",
          "survived" AS "survived",
          "ticket" AS "ticket",
          "home.dest" AS "home.dest",
          "cabin" AS "cabin",
          "sex" AS "sex",
          "pclass" AS "pclass",
          "embarked" AS "embarked",
          "parch" AS "parch",
          "fare" AS "fare",
          "name" AS "name",
          "boat" AS "boat",
          "sibsp" AS "sibsp"
   FROM public.titanic) final_table
--------------------------------------------------------------------------------
```

#### statistics

```
vDataframe.statistics(self, columns: list = [], skew_kurt_only: bool = False)
```
Summarise the vDataframe with statistical information. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		The columns used to compute the mathematical information. If this parameter is empty, the method will consider all the vDataframe numerical columns.
	<li> <b>skew_kurt_only: </b> &#60;bool&#62;, optional <br>
		Only compute the skewness and kurtosis.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the statistical information (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.statistics(columns = ["age", "fare", "pclass"])

#Output
                          "age"              "fare"              "pclass"  
count                     997.0              1233.0                1234.0  
avg            30.1524573721163    33.9637936739659      2.28444084278768  
stddev         14.4353046299159    52.6460729831293     0.842485636190292  
min                        0.33                 0.0                   1.0  
10%                        14.5              7.5892                   1.0  
25%                        21.0              7.8958                   1.0  
median                     28.0             14.4542                   3.0  
75%                        39.0             31.3875                   3.0  
90%                        50.0               79.13                   3.0  
max                        80.0            512.3292                   3.0  
skewness      0.408876460779437    4.30069918891405    -0.576258567091907  
kurtosis       0.15689691331997    26.2543152552867     -1.34962169484619
```

#### std

```
vDataframe.std(self, columns: list = [])
```
Aggregate the different columns by computing the standard deviation of each one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe Columns. If this parameter is empty, the method will consider all the numerical columns.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the std (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.std()

#Output
                           stddev  
"age"            14.4353046299159  
"body"           96.5760207557808  
"survived"      0.481532018641288  
"pclass"        0.842485636190292  
"parch"         0.868604707790392  
"fare"           52.6460729831293  
"sibsp"          1.04111727241629
```

#### sum

```
vDataframe.sum(self, columns: list = [])
```
Aggregate the different columns by computing the sum of each one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe columns. If this parameter is empty, the method will consider all the numerical columns.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the sums (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.sum()

#Output
                       sum  
"age"              30062.0  
"body"             19369.0  
"survived"           450.0  
"pclass"            2819.0  
"parch"              467.0  
"fare"          41877.3576  
"sibsp"              622.0 
```

#### tail

```
vDataframe.tail(self, limit: int = 5, offset: int = 0)
```
Returns a part of the vDataframe. The tail is not necessary the end of the object. <br>

<b>Parameters</b> 

<ul>
	<li> <b>limit: </b> &#60;int&#62;, optional <br>
		The number of elements to return.
	<li> <b>offset: </b> &#60;int&#62;, optional <br>
		The number of elements to skip.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the tail of the vDataframe (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
sm.tail(limit = 10, offset = 1000)

#Output
                     time          val    id  
1000  2014-02-22 16:00:00    0.1250000     9  
1001  2014-02-22 16:30:00    0.8130000     5  
1002  2014-02-22 18:00:00    0.3360000     3  
1003  2014-02-22 19:30:00    0.3020000     5  
1004  2014-02-22 20:00:00    0.6970000     0  
1005  2014-02-22 21:45:00    0.2960000     8  
1006  2014-02-22 21:45:00    0.3090000     9  
1007  2014-02-22 22:00:00    0.3390000     4  
1008  2014-02-22 22:30:00    0.3500000     1  
1009  2014-02-22 23:15:00    0.5830000     8  
...                   ...          ...   ...  
Name: smart_meters, Number of rows: 11844, Number of columns: 3
```

#### time_on_off

```
vDataframe.time_on_off(self)
```
Prints all the vDataframe queries elapsed time. If it is already enable, it will turn it off. <br>

<b>Returns</b> 

The vDataframe itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.time_on_off()
titanic.max()

#Output
Elapsed Time: 0.009672880172729492
--------------------------------------------------------------------------------
```

#### to_csv

```
vDataframe.to_csv(
			   self, 
			   name: str,
			   path: str = '', 
			   sep: str = ',',
			   na_rep: str = '',
			   quotechar: str = '"',
			   usecols: list = [],
			   header: bool = True,
			   new_header: list = [],
			   order_by: list = [],
			   nb_row_per_work: int = 0)
```
Create a csv file from the vDataframe relation. <br>

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		File Name.
	<li> <b>path: </b> &#60;str&#62;, optional <br>
		File Path.
	<li> <b>sep: </b> &#60;str&#62;, optional <br>
		Elements separator.
	<li> <b>na_rep: </b> &#60;str&#62;, optional <br>
		How to represent missing values.
	<li> <b>quotechar: </b> &#60;str&#62;, optional <br>
		How to enclose the varchar.
	<li> <b>usecols: </b> &#60;list&#62;, optional <br>
		Columns to use to write the csv file. If it is empty, all the vDataframe columns will be used.
	<li> <b>header: </b> &#60;bool&#62;, optional <br>
		Write the header.
	<li> <b>new_header: </b> &#60;list&#62;, optional <br>
		Replace the default header by a new one.
	<li> <b>order_by: </b> &#60;list&#62;, optional <br>
		Order the elements using specific columns before writing.
	<li> <b>nb_row_per_work: </b> &#60;int&#62;, optional <br>
		Number of rows to be read during each process of the loop. This parameter can lead to a partially wrong csv files if the data are not sorted correctly. Leave it to 0 to read the entire file on one time.
</ul>

<b>Returns</b> 

The vDataframe itself. 

#### to_db

```
vDataframe.to_db(
			  self
			  name: str,
			  usecols: list = [],
			  relation_type: str = "view")
```
Save the vDataframe relation in the Database. The vDataframe will be then recreated from scratch using the new relation. <br>

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the new relation.
	<li> <b>usecols: </b> &#60;list&#62;, optional <br>
		List of the vDataframe columns to use.
	<li> <b>relation_type: </b> &#60;str&#62;, optional <br>
		The relation type. This parameter can be a 'view' or a 'table'.
</ul>

<b>Returns</b> 

The vDataframe itself. 

#### to_pandas

```
vDataframe.to_pandas(self)
```
Convert the vDataframe to a pandas.DataFrame. Be careful, if the volume is huge it can break down the system. <br>

<b>Returns</b> 

The pandas.Dataframe of the vDataframe. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.to_pandas()

#Output
      age   body  survived    ticket                        home.dest  \
0   2.000    NaN         0    113781  Montreal, PQ / Chesterville, ON   
1  30.000  135.0         0    113781  Montreal, PQ / Chesterville, ON   
2  25.000    NaN         0    113781  Montreal, PQ / Chesterville, ON   
3  39.000    NaN         0    112050                      Belfast, NI   
4  71.000   22.0         0  PC 17609              Montevideo, Uruguay   

     cabin     sex  pclass embarked  parch       fare  \
0  C22 C26  female       1        S      2  151.55000   
1  C22 C26    male       1        S      2  151.55000   
2  C22 C26  female       1        S      2  151.55000   
3      A36    male       1        S      0    0.00000   
4     None    male       1        C      0   49.50420   

                                              name  boat  sibsp  
0                     Allison, Miss. Helen Loraine  None      1  
1             Allison, Mr. Hudson Joshua Creighton  None      1  
2  Allison, Mrs. Hudson J C (Bessie Waldo Daniels)  None      1  
3                           Andrews, Mr. Thomas Jr  None      0  
4                          Artagaveytia, Mr. Ramon  None      0 
[1234 rows x 14 columns]
```

#### to_vdf

```
vDataframe.to_vdf(self, name: str)
```
Save the vDataframe to the vdf format. You can use <b>read_vdf</b> to read this file type and load the vDataframe. <br>

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the vdf file
</ul>

<b>Returns</b> 

The vDataframe itself. 

#### var

```
vDataframe.var(self, columns: list = [])
```
Aggregate the different columns by computing the variance of each one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list&#62;, optional <br>
		List of the vDataframe columns. If this parameter is empty, the method will consider all the numerical columns.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the var (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic.var()

#Output
                         variance  
"age"            208.378019758472  
"body"           9326.92778502101  
"survived"      0.231873084976754  
"pclass"        0.709782047186962  
"parch"         0.754474138395633  
"fare"           2771.60900054498  
"sibsp"          1.08392517492353
```

#### version

```
vDataframe.version(self)
```
Returns the Vertica DB version and useful information on the vDataframe. <br>

<b>Example</b> <br>

```
titanic.version()

#Output

#
# VERTICA-ML-PYTHON
#
# Author: Badr Ouali, Datascientist at Vertica
#
# You are currently using Vertica Analytic Database v9.2.1-0
#
# You have a perfectly adapted version for using vDataframe and Vertica ML
#
# For more information about the vDataframe you can use the help() method
(9, 2)
```













## Virtual Column

### attributes

When the vDataframe is created, it will creates as many vColumn as there are columns in the input relation. The vColumn has only 3 attributes.
<ul>
	<li> <b>parent</b>: the vColumn parent (must be a vDataframe).
	<li> <b>alias</b>: the alias of the column.
	<li> <b>transformations</b>: list of all the Virtual Column transformations.
</ul>

### methods

#### abs

```
vColumn.abs(self)
```
Apply the abs function to the column elements. <br>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].abs()

#Output
     x  
0    5  
1    1  
2    2  
3    9  
Name: x, Number of rows: 4, dtype: int
```

#### add

```
vColumn.add(self, x: float)
```
Add a float to the column elements. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A float number.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].add(x = 2)

#Output
      x  
0     7  
1     1  
2     4  
3    -7  
Name: x, Number of rows: 4, dtype: int
```

#### add_copy

```
vColumn.add_copy(self, name: str)
```
Add a column copy to the vDataframe. <br>

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Copy name.
</ul>

<b>Returns</b> 

The vColumn copy. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].add_copy(name = "y")

#Output
      x     y  
0     5     5  
1    -1    -1  
2     2     2  
3    -9    -9  
Name: VDF, Number of rows: 4, Number of columns: 2
```

#### add_prefix

```
vColumn.add_prefix(self, prefix: str)
```
Add a prefix to each of the column element. <br>

<b>Parameters</b> 

<ul>
	<li> <b>prefix: </b> &#60;str&#62; <br>
		The prefix.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].add_prefix(prefix = "elem_")

#Output
           x  
0     elem_5  
1    elem_-1  
2     elem_2  
3    elem_-9  
Name: x, Number of rows: 4, dtype: varchar(25)
```

#### add_suffix

```
vColumn.add_suffix(self, suffix: str)
```
Add a suffix to each of the column element. <br>

<b>Parameters</b> 

<ul>
	<li> <b>suffix: </b> &#60;str&#62; <br>
		The suffix.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].add_suffix(prefix = "_end")

#Output
          x  
0     5_end  
1    -1_end  
2     2_end  
3    -9_end  
Name: x, Number of rows: 4, dtype: varchar(24)
```

#### aggregate / agg

```
vDataframe.aggregate(self, func: list)
```
Aggregate the columns using the input aggregations. <br>

<b>Parameters</b> 

<ul>
	<li> <b>func: </b> &#60;list&#62; <br>
		List of the different aggregations. 
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the aggregations (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].agg(["sum", "min"])

#Output
             "age"  
sum        30062.0  
min           0.33
```

#### apply

```
vDataframe.apply(self, func: str, copy: bool = False, copy_name: str = "")
```
Apply the input function to the column. <br>

<b>Parameters</b> 

<ul>
	<li> <b>func: </b> &#60;str&#62; <br>
		The function to apply. The function's variable must be written using flower brackets '[]' (Example: EXP([]))
	<li> <b>copy: </b> &#60;bool&#62;, optional <br>
		Create a copy of the column in the vDataframe and apply the function on it.
	<li> <b>copy_name: </b> &#60;str&#62;, optional <br>
		Copy name.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 1 AS x, 4 AS y) UNION ALL (SELECT 2 AS x, 9 AS y)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
     x    y  
0    1    4  
1    2    9  
Name: VDF, Number of rows: 2, Number of columns: 2

vdf["x"].apply('EXP({})')

#Output
                    x    y  
0    2.71828182845905    4  
1    7.38905609893065    9  
Name: VDF, Number of rows: 2, Number of columns: 2
```

#### astype

```
vColumn.astype(self, dtype: str)
```
Convert the column to a new data type. <br>

<b>Parameters</b> 

<ul>
	<li> <b>dtype: </b> &#60;str&#62; <br>
		The new data type.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"].dtype()

#Output
int

vdf["x"].astype(dtype = "varchar(3)").dtype()

#Output
varchar(3)
```

#### avg / mean

```
vColumn.avg(self)
```
Returns the column average. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].avg()

#Output
30.1524573721163
```

#### bar

```
vColumn.bar(
			self,
			method: str = "density",
			of: str = "",
			max_cardinality: int = 6,
			bins: int = 0,
			h: float = 0,
			color: str = 'dodgerblue')
```
Draw the column bar chart. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		count | density | avg | min | max | sum <br>
		count: count is used as aggregation <br>
		density (default): density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed
	<li> <b>of: </b> &#60;str&#62;, optional <br>
		The column used to compute the aggregation. This variable is used only if "method" in [avg | min |max | sum]
	<li> <b>max_cardinality: </b> &#60;int&#62;, optional <br>
		The maximum cardinality of the column. Under this number the column is automatically considered as categorical.
	<li> <b>bins: </b> &#60;int&#62;, optional <br>
		The number of bins of the histogram.
	<li> <b>h: </b> &#60;float&#62;, optional <br>
		The interval size of the column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically. If the column is a date, h represents the interval size in seconds.
	<li> <b>color: </b> &#60;str&#62;, optional <br>
		The histogram color.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"].bar()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/bar.png" width="400" /></p>

#### boxplot

```
vColumn.boxplot(
				self, 
				by: str = "", 
				h: float = 0, 
				max_cardinality: int = 8, 
				cat_priority: list = [])
```
Draw the column boxplot. <br>

<b>Parameters</b> 

<ul>
	<li> <b>by: </b> &#60;str&#62;, optional <br>
		The group by column. It is uses to split the different categories to draw a multi boxplot. 
	<li> <b>max_cardinality: </b> &#60;int&#62;, optional <br>
		The maximum cardinality of the column. Under this number the column is automatically considered as categorical.
	<li> <b>h: </b> &#60;float&#62;, optional <br>
		The interval size of the column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically.
	<li> <b>cat_priority: </b> &#60;list&#62;, optional <br>
		The principal categories to show.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].boxplot()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/boxplot1.png" width="400" /></p>

```
titanic["age"].boxplot(by = "pclass")
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/boxplot2.png" width="400" /></p>

#### category

```
vColumn.category(self)
```
Returns the column category. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["name"].category()

#Output
text
```

#### clip

```
vColumn.clip(self, lower = None, upper = None)
```
Clip the data by transforming the values lesser than the lower bound to the lower bound itself and the values higher than the upper bound to the upper bound itself. The column will be transformed. <br>

<b>Parameters</b> 

<ul>
	<li> <b>lower: </b> &#60;float&#62;, optional <br>
		Lower bound.
	<li> <b>upper: </b> &#60;float&#62;, optional <br>
		Upper bound.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].clip(lower = -1, upper = 1)

#Output
      x  
0     1  
1    -1  
2     1  
3    -1  
Name: x, Number of rows: 4, dtype: int
```

#### count

```
vColumn.count(self)
```
Returns the column count (number of non-NULL elements). <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].count()

#Output
997
```

#### date_part

```
vColumn.date_part(self, field: str)
```
Extract a specific field from the column (only if the column is a timestamp). The column will be transformed. <br>

<b>Parameters</b> 

<ul>
	<li> <b>field: </b> &#60;str&#62; <br>
		The field to extract. It can be in [CENTURY | DAY | DECADE | DOQ | DOW | DOY | EPOCH | HOUR | ISODOW | ISOWEEK | ISOYEAR | MICROSECONDS | MILLENNIUM | MILLISECONDS | MINUTE | MONTH | QUARTER | SECOND | TIME ZONE | TIMEZONE_HOUR | TIMEZONE_MINUTE | WEEK | YEAR]
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)

#Output
                    time          val    id  
0    2014-01-01 01:15:00    0.0370000     2  
1    2014-01-01 02:30:00    0.0800000     5  
2    2014-01-01 03:00:00    0.0810000     1  
3    2014-01-01 05:00:00    1.4890000     3  
4    2014-01-01 06:00:00    0.0720000     5  
...                  ...          ...   ...  
Name: smart_meters, Number of rows: 11844, Number of columns: 3

sm["time"].date_part("month")

#Output
     time          val    id  
0       1    0.0370000     2  
1       1    0.0800000     5  
2       1    0.0810000     1  
3       1    1.4890000     3  
4       1    0.0720000     5  
...   ...          ...   ...  
Name: smart_meters, Number of rows: 11844, Number of columns: 3
```

#### decode

```
vColumn.decode(self, values: dict, others = None)
```
Encode the data using the input bijection. <br>

<b>Parameters</b> 

<ul>
	<li> <b>values: </b> &#60;dict&#62; <br>
		Dictionary of values representing the bijection used to encode the data.
	<li> <b>others: </b> &#60;float&#62;, optional <br>
		How to encode the values which are not in the dictionary of values.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["sex"]

#Output
        sex  
0    female  
1      male  
2    female  
3      male  
4      male  
...     ...  
Name: sex, Number of rows: 1234, dtype: varchar(20)

titanic["sex"].decode(values = {"male": 1, "female": 0})

#Output
     sex  
0      0  
1      1  
2      0  
3      1  
4      1  
...  ...  
Name: sex, Number of rows: 1234, dtype: int
```

#### density

```
vColumn.density(
				self,
				a = None,
				kernel: str = "gaussian",
				smooth: int = 200,
				color: str = 'dodgerblue')
```
Draw the column density plot. <br>

<b>Parameters</b> 

<ul>
	<li> <b>a: </b> &#60;float&#62;, optional <br>
		The kernel window. If it is not informed, an optimal one is computed.
	<li> <b>kernel: </b> &#60;str&#62;, optional <br>
		gaussian (default) | logistic | sigmoid | silverman <br>
		The Kernel used for the plot.
	<li> <b>smooth: </b> &#60;positive int&#62;, optional <br>
		The number of points used for the smoothing.
	<li> <b>color: </b> &#60;str&#62;, optional <br>
		The density plot color.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].density()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/density.png" width="400" /></p>

#### describe

```
vColumn.describe(method: str = "auto", max_cardinality: int = 6)
```
Summarise the column with mathematical information. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		auto | categorical | numerical | cat_stats <br>
		auto (default): This mode is used to detect the correct category. <br>
		numerical: This mode is used to print numerical information if it is possible. <br>
		categorical: This mode is used to only print the categorical variables information (text or <i>cardinality&le; max_cardinality</i>). <br>
		cat_stats: This mode is used to compute descriptive statistics
	<li> <b>max_cardinality: </b> &#60;bool&#62;, optional <br>
		The maximum cardinality of the column. Under this number the column is automatically considered as categorical.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the mathematical information (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Note</b> 

The mathematical information are different depending on the data type and if they are categorical.

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].describe()

#Output
                       value  
name                   "age"  
dtype           numeric(6,3)  
unique                    96  
count                  997.0  
mean        30.1524573721163  
std         14.4353046299159  
min                     0.33  
25%                     21.0  
50%                     28.0  
75%                     39.0  
max                     80.0 

titanic["pclass"].describe()

#Output
               value  
name        "pclass"  
dtype            int  
unique             3  
3                663  
1                312  
2                259 
```

#### distinct

```
vColumn.distinct(self)
```
Returns all the columns distinct elements. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["pclass"].distinct()

#Output
[1, 2, 3]
```

#### divide / div

```
vColumn.divide(self, x: float)
```
Div the column by a float. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A float number (!= 0).
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].div(x = 5)

#Output
                         x  
0     1.000000000000000000  
1    -0.200000000000000000  
2     0.400000000000000000  
3    -1.800000000000000000  
Name: x, Number of rows: 4, dtype: numeric(36,18)
```

#### donut

```
vColumn.donut(
			  self,
			  method: str = "density",
			  of: str = "",
			  max_cardinality: int = 6,
			  h: float = 0)
```
Draw the column donut chart. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		count | density | avg | min | max | sum <br>
		count: count is used as aggregation <br>
		density (default): density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed
	<li> <b>of: </b> &#60;str&#62;, optional <br>
		The column used to compute the aggregation. This variable is used only if "method" in [avg | min |max | sum]
	<li> <b>max_cardinality: </b> &#60;positive int&#62;, optional <br>
		The maximum cardinality of the column. Under this number the column is automatically considered as categorical.
	<li> <b>h: </b> &#60;float&#62;, optional <br>
		The interval size of the column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically. If the column is a date, h represents the interval size in seconds.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].donut()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/donut.png" width="400" /></p>

#### drop

```
vColumn.drop(self)
```
Drop the column from the vDataframe. <br>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x, -1 AS y) UNION ALL (SELECT -1 AS x, 10 AS y) UNION ALL (SELECT 2 AS x, 3 AS y)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
      x     y  
0     5    -1  
1    -1    10  
2     2     3  
Name: VDF, Number of rows: 3, Number of columns: 2

vdf["x"].drop()

#Output
      y  
0    -1  
1    10  
2     3  
Name: y, Number of rows: 3, dtype: int
```

#### dropna

```
vColumn.dropna(self)
```
Drop the elements having missing values. <br>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x, -1 AS y) UNION ALL (SELECT NULL AS x, 10 AS y) UNION ALL (SELECT 2 AS x, 3 AS y)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
        x     y  
0       5    -1  
1    None    10  
2       2     3  
Name: VDF, Number of rows: 3, Number of columns: 2

vdf["x"].dropna()

#Output
     x     y  
0    5    -1  
1    2     3  
Name: VDF, Number of rows: 2, Number of columns: 2
```

#### drop_outliers

```
vColumn.drop_outliers(self, alpha: float = 0.05)
```
Drop the columns outliers. <br>

<b>Parameters</b> 

<ul>
	<li> <b>alpha: </b> &#60;float&#62; <br>
		Number representing the outliers threshold. Values lesser than quantile(alpha) or greater than quantile(1-alpha) will be dropped.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x) UNION ALL (SELECT -600 AS x) UNION ALL (SELECT 100000 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
          x  
0         5  
1        -1  
2         2  
3        -9  
4      -600  
5    100000  
Name: x, Number of rows: 6, dtype: int

vdf["x"].div(x = 5)

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int
```

#### dtype

```
vColumn.dtype(self)
```
Returns the column data type. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["name"].dtype()

#Output
varchar(164)
```

#### ema

```
ema(self, ts: str, by: list = [], alpha: float = 0.5)
```
Compute the exponential moving average of the column using an input time series. <br>

<b>Parameters</b> 

<ul>
	<li> <b>ts: </b> &#60;str&#62; <br>
		The vDataframe time series.
	<li> <b>by: </b> &#60;list&#62;, optional <br>
		How to group the data.
	<li> <b>alpha: </b> &#60;float&#62;, optional <br>
		the EMA smoothing factor.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
# Computing the cum sum of each home
sm.cumsum(name = "val_cumsum", column = "val", by = ["id"], order_by = ["time"])
# Building the features corresponding to the cum consumption of the home id 0
sm.eval("id0", "DECODE(id, 0, val_cumsum, NULL)")
# Applying the EMA
sm["id0"].ema(ts = "time", by = ["id"])
# Drawing the time series
sm["id0"].plot(ts = "time")
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/plot3.png" width="400" /></p>

#### equals / eq

```
vColumn.equals(self, x)
```
Verify if each element of the column is equal to the input element. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;anytype&#62; <br>
		Float, int or varchar.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].eq(x = -1)

#Output
         x  
0    False  
1     True  
2    False  
3    False  
Name: x, Number of rows: 4, dtype: boolean
```

#### fillna

```
vDataframe.fillna(
						self, 
						val = None, 
						method: str = "auto", 
						by: list = [], 
						order_by: list = [])
```
Fill the missing values using the input method. If the parameters val and method are empty, all the missing values will be filled automatically (using the average of the column for the numerical columns and the mode for the categorical ones) <br>

<b>Parameters</b> 

<ul>
	<li> <b>val: </b> &#60;anytype&#62;, optional <br>
		Constant value used to impute the column.
	<li> <b>method: </b> &#60;dict&#62;, optional <br>
		Method used to impute the column. <br>
		auto | avg | median | mode | ffill | backfill <br>
		auto (default): average for numerical and mode for categorical. <br>
		avg: Imputation using the column average. <br>
		median: Imputation using the column median. <br>
		mode: Imputation using the column mode (most occurrent element). <br>
		ffill: Propagation of the first non-NULL element = constant interpolation (only for time series, <b>order_by</b> parameter must be defined). <br>
		bfill: Back Propagation of the next non-NULL element = constant interpolation (only for time series, <b>order_by</b> parameter must be defined). <br>
	<li> <b>by: </b> &#60;list&#62;, optional <br>
		The columns used to group the main one.
	<li> <b>order_by: </b> &#60;list&#62;, optional <br>
		The columns used to order the data (used only when method is bfill or ffill)
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT NULL AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT NULL AS x) UNION ALL (SELECT -2 AS x) UNION ALL (SELECT 12 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
        x  
0       5  
1    None  
2       2  
3    None  
4      -2  
5      12  
Name: x, Number of rows: 6, dtype: int

vdf["x"].fillna()

#Output
         x  
0     5.00  
1     4.25  
2     2.00  
3     4.25  
4    -2.00  
5    12.00  
Name: x, Number of rows: 6, dtype: float
```

#### fill_outliers

```
vDataframe.fill_outliers(self, method: str = "winsorize", alpha = 0.05)
```
Fill the outliers using the input method. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;dict&#62;, optional <br>
		Method used to fill the column outliers. <br>
		winsorize | null | mean <br>
		winsorize (default): clip the data using as lower bound quantile(alpha) and as upper bound quantile(1-alpha). <br>
		null: Replace the outliers by the NULL value. <br>
		mean: Replace the upper and lower outliers by their respective average. 
	<li> <b>alpha: </b> &#60;float&#62; <br>
		Number representing the outliers threshold. Values lesser than quantile(alpha) or greater than quantile(1-alpha) will be filled.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT 600 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -100 AS x) UNION ALL (SELECT -2 AS x) UNION ALL (SELECT 12 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
        x  
0       5  
1     600  
2       2  
3    -100  
4      -2  
5      12  
Name: x, Number of rows: 6, dtype: int

vdf["x"].fill_outliers(method = "null")

#Output
        x  
0       5  
1    None  
2       2  
3    None  
4      -2  
5      12  
Name: x, Number of rows: 6, dtype: int
```

#### ge

```
vColumn.ge(self, x: float)
```
Verify if each element of the column is greater or equal to the input element. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A numerical element.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].ge(x = 2)

#Output
         x  
0     True  
1    False  
2     True  
3    False  
Name: x, Number of rows: 4, dtype: boolean
```

#### get_dummies

```
vColumn.get_dummies(
					self, 
					prefix: str = "", 
					prefix_sep: str = "_", 
					drop_first: bool = False, 
					use_numbers_as_suffix: bool = False)
```
Compute the different columns dummies and add them to the vDataframe. <br>

<b>Parameters</b> 

<ul>
	<li> <b>prefix: </b> &#60;str&#62;, optional <br>
		Prefix of the dummies.
	<li> <b>prefix_sep: </b> &#60;str&#62;, optional <br>
		Prefix delimitor of the dummies.
	<li> <b>drop_first: </b> &#60;bool&#62;, optional <br>
		Drop the first dummy to avoid the creation of correlated features.
	<li> <b>use_numbers_as_suffix: </b> &#60;bool&#62;, optional <br>
		Use numbers as suffix instead of the different categories.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic = titanic.select(["embarked"])

#Output
     embarked  
0           S  
1           S  
2           S  
3           S  
4           C  
...       ...  
Name: embarked, Number of rows: 1234, dtype: varchar(20)

titanic["embarked"].get_dummies()

#Output
     embarked    embarked_C    embarked_Q    embarked_S  
0           S             0             0             1  
1           S             0             0             1  
2           S             0             0             1  
3           S             0             0             1  
4           C             1             0             0  
...       ...           ...           ...           ...  
Name: titanic, Number of rows: 1234, Number of columns: 4
```

#### gt

```
vColumn.gt(self, x: float)
```
Verify if each element of the column is greater to the input element. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A numerical element.
</ul>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].gt(x = 2)

#Output
         x  
0     True  
1    False  
2    False  
3    False  
Name: x, Number of rows: 4, dtype: boolean
```

#### head

```
vColumn.head(self, limit: int = 5)
```
Returns the column head. <br>

<b>Parameters</b> 

<ul>
	<li> <b>limit: </b> &#60;int&#62;, optional <br>
		The number of elements to return.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the column head (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"].head(limit = 5)

#Output
          fare  
0    151.55000  
1    151.55000  
2    151.55000  
3      0.00000  
4     49.50420  
...        ...  
Name: fare, Number of rows: 1234, dtype: numeric(10,5)
```

#### hist

```
vColumn.hist(
			self,
			method: str = "density",
			of: str = "",
			max_cardinality: int = 6,
			bins: int = 0,
			h: float = 0,
			color: str = 'dodgerblue')
```
Draw the column histogram. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		count | density | avg | min | max | sum <br>
		count: count is used as aggregation <br>
		density (default): density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed
	<li> <b>of: </b> &#60;str&#62;, optional <br>
		The column used to compute the aggregation. This variable is used only if "method" in [avg | min |max | sum]
	<li> <b>max_cardinality: </b> &#60;int&#62;, optional <br>
		The maximum cardinality of the column. Under this number the column is automatically considered as categorical.
	<li> <b>bins: </b> &#60;int&#62;, optional <br>
		The number of bins of the histogram.
	<li> <b>h: </b> &#60;float&#62;, optional <br>
		The interval size of the column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically. If the column is a date, h represents the interval size in seconds.
	<li> <b>color: </b> &#60;str&#62;, optional <br>
		The histogram color.
</ul>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].hist()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/hist.png" width="400" /></p>

#### isdate

```
vColumn.isdate(self)
```
Returns True if the column is a date. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].isdate()

#Output
False
```

#### isin

```
vDataframe.isin(self, val: list)
```
Verify if the different elements are in the column. <br>

<b>Parameters</b> 

<ul>
	<li> <b>val: </b> &#60;list&#62; <br>
		List of values to check. 
</ul>

<b>Returns</b> 

The list containing the booleans <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
# We verify if there was someone having 18 years old and someone having 52 years old
titanic["age"].isin(val = ["18", "52"])

#Output
[True, True]
```

#### isnum

```
vColumn.isnum(self)
```
Returns True if the column is numerical. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].isnum()

#Output
True
```

#### kurtosis / kurt

```
vColumn.kurtosis(self)
```
Returns the column unbiased kurtosis using Fisher?s definition. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].kurt()

#Output
0.15689691331997
```

#### label_encode

```
vColumn.label_encode(self)
```
Encode the column using a bijection from the different categories to [0, n - 1] (n being the number of elements). <br>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic = titanic.select(["embarked"])

#Output
     embarked  
0           S  
1           S  
2           S  
3           S  
4           C  
...       ...  
Name: embarked, Number of rows: 1234, dtype: varchar(20)

titanic["embarked"].label_encode()

#Output
     embarked  
0           2  
1           2  
2           2  
3           2  
4           0  
...       ...  
Name: embarked, Number of rows: 1234, dtype: int
```

#### le

```
vColumn.le(self, x: float)
```
Verify if each element of the column is lesser or equal to the input element. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A numerical element.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].le(x = 2)

#Output
         x  
0    False  
1     True  
2     True  
3     True  
Name: x, Number of rows: 4, dtype: boolean
```

#### lt

```
vColumn.lt(self, x: float)
```
Verify if each element of the column is lesser to the input element. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A numerical element.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].lt(x = 2)

#Output
         x  
0    False  
1     True  
2    False  
3     True  
Name: x, Number of rows: 4, dtype: boolean
```

#### mad

```
vColumn.mad(self)
```
Returns the mean absolute deviation of the column. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].mad()

#Output
11.254785419447906
```

#### max

```
vColumn.max(self)
```
Returns the column max. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].max()

#Output
80.0
```

#### mean_encode

```
vColumn.mean_encode(self, response_column: str)
```
Encode the column using the average of the response column for the different categories. <br>

<b>Parameters</b> 

<ul>
	<li> <b>response_column: </b> &#60;str&#62; <br>
		The response column.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic = titanic.select(["embarked", "survived"])

#Output
     survived    embarked  
0           0           S  
1           0           S  
2           0           S  
3           0           S  
4           0           C  
...       ...         ...  
Name: titanic, Number of rows: 1234, Number of columns: 2

titanic["embarked"].mean_encode(response_column = "survived")

#Output
     survived             embarked  
0           1    0.537549407114625  
1           1    0.537549407114625  
2           1    0.537549407114625  
3           1    0.537549407114625  
4           1    0.537549407114625  
...       ...                  ...  
Name: titanic, Number of rows: 1234, Number of columns: 2
```

#### median

```
vColumn.median(self)
```
Returns the column median. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].median()

#Output
28.0
```

#### min

```
vColumn.min(self)
```
Returns the column min. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].min()

#Output
0.33
```

#### mod

```
vColumn.mod(self, n: int)
```
Apply the mod(n) function to the column elements. <br>

<b>Parameters</b> 

<ul>
	<li> <b>n: </b> &#60;int&#62; <br>
		An integer.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].mod(n = 2)

#Output
      x  
0     1  
1    -1  
2     0  
3    -1  
Name: x, Number of rows: 4, dtype: int
```

#### mode

```
vColumn.mode(self, dropna: bool = True)
```
Returns the column mode (most occurrent element). <br>

<b>Parameters</b> 

<ul>
	<li> <b>dropna: </b> &#60;bool&#62;, optional <br>
		Do not consider null values as a category.
</ul>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["pclass"].mode()

#Output
3
```

#### mul

```
vColumn.mul(self, x: float)
```
Multiply all the column elements by a float. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A number.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].mul(x = 3)

#Output
       x  
0     15  
1     -3  
2      6  
3    -27  
Name: x, Number of rows: 4, dtype: int
```

#### neq

```
vColumn.neq(self, x)
```
Verify if each element of the column is not equal to the input element. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;anytype&#62; <br>
		Float, int or varchar.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].neq(x = -1)

#Output
         x  
0     True  
1    False  
2     True  
3     True  
Name: x, Number of rows: 4, dtype: boolean
```

#### next

```
vColumn.next(self, order_by: list, by: list = [])
```
Replace the element of the column by the next one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>order_by: </b> &#60;list&#62; <br>
		How to order the data.
	<li> <b>by: </b> &#60;list&#62;, optional <br>
		How to group the data.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
print(sm)
sm["val"].add_copy("next")
sm["next"].next(order_by = ["time"], by = ["id"])

#Output
                    time          val    id         next  
0    2014-01-01 11:00:00    0.0290000     0    0.2770000  
1    2014-01-01 13:45:00    0.2770000     0    0.3210000  
2    2014-01-02 10:45:00    0.3210000     0    0.3050000  
3    2014-01-02 11:15:00    0.3050000     0    0.3580000  
4    2014-01-02 13:45:00    0.3580000     0    0.1150000  
...                  ...          ...   ...          ...  
Name: smart_meters, Number of rows: 11844, Number of columns: 4
```

#### normalize

```
vColumn.normalize(self, method: str = "zscore")
```
normalize the column with a specific method. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		zscore (default) | robust_zscore | minmax <br>
		The method used for the normalization.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"].normalize()

#Output
                                fare  
0     2.2335228377568673306163744003  
1     2.2335228377568673306163744003  
2     2.2335228377568673306163744003  
3    -0.6451344183800711827483251581  
4     0.2951864297839290254556257484  
...                              ...  
Name: fare, Number of rows: 1234, dtype: float
```

#### numh

```
vColumn.numh(self, method: str = "auto")
```
Returns the interval size to convert the column to categorical using a specific method. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		auto | sturges | freedman_diaconis <br>
		auto (default): max of the interval computed by the two available method. <br>
		sturges: Use Sturges definition of the best h. <br>
		freedman_diaconis: Use Freedman Diaconis definition of the best h.
</ul>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"].numh()

#Output
47
```

#### nunique

```
vColumn.nunique(self)
```
Returns the column cardinality. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["pclass"].nunique()

#Output
3
```

#### pct_change

```
vColumn.pct_change(self, order_by: list, by: list = [])
```
Compute the ratio between the current value and the previous one. The column will be transformed. <br>

<b>Parameters</b> 

<ul>
	<li> <b>order_by: </b> &#60;list&#62; <br>
		The list of elements to order the vDataframe during the process.
	<li> <b>by: </b> &#60;list&#62;, optional <br>
		The columns used to group the main column.
</ul>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)

#Output
                    time          val    id  
0    2014-01-01 01:15:00    0.0370000     2  
1    2014-01-01 02:30:00    0.0800000     5  
2    2014-01-01 03:00:00    0.0810000     1  
3    2014-01-01 05:00:00    1.4890000     3  
4    2014-01-01 06:00:00    0.0720000     5  
...                  ...          ...   ...  
Name: smart_meters, Number of rows: 11844, Number of columns: 3

sm["val"].pct_change(order_by = ["time"], by = ["id"])

#Output
                    time                     val    id  
0    2014-01-01 11:00:00    9.551724137931034483     0  
1    2014-01-01 13:45:00    1.158844765342960289     0  
2    2014-01-02 10:45:00    0.950155763239875389     0  
3    2014-01-02 11:15:00    1.173770491803278689     0  
4    2014-01-02 13:45:00    0.321229050279329609     0  
...                  ...                     ...   ...  
Name: smart_meters, Number of rows: 11844, Number of columns: 3
```

#### pie

```
vColumn.donut(
			  self,
			  method: str = "density",
			  of: str = "",
			  max_cardinality: int = 6,
			  h: float = 0)
```
Draw the column pie chart. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		count | density | avg | min | max | sum <br>
		count: count is used as aggregation <br>
		density (default): density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed
	<li> <b>of: </b> &#60;str&#62;, optional <br>
		The column used to compute the aggregation. This variable is used only if "method" in [avg | min |max | sum]
	<li> <b>max_cardinality: </b> &#60;positive int&#62;, optional <br>
		The maximum cardinality of the column. Under this number the column is automatically considered as categorical.
	<li> <b>h: </b> &#60;float&#62;, optional <br>
		The interval size of the column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically. If the column is a date, h represents the interval size in seconds.
</ul>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["pclass"].pie()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/pie.png" width="400" /></p>

#### plot

```
vDataframe.plot(
		     self, 
		     ts: str,
		     by: str,
		     start_date: str = "",
		     end_date: str = ""
		     color: str = 'dodgerblue', 
		     area: bool = False)
```
Plot the time series of the column. <br>

<b>Parameters</b> 

<ul>
	<li> <b>ts: </b> &#60;str&#62; <br>
		The time series used to plot the different elements.
	<li> <b>by: </b> &#60;str&#62;, optional <br>
		The column to group with.
	<li> <b>start_date: </b> &#60;str&#62;, optional <br>
		Start Date.
	<li> <b>end_date: </b> &#60;str&#62;, optional <br>
		End Date.
	<li> <b>color: </b> &#60;str&#62;, optional <br>
		Plot color.
	<li> <b>area: </b> &#60;bool&#62;, optional <br>
		To plot an area plot.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
# Computing the cum sum of each home
sm.cumsum(name = "val_cumsum", column = "val", by = ["id"], order_by = ["time"])
# Building the features corresponding to the cum consumption of the home id 0
sm.eval("id0", "DECODE(id, 0, val_cumsum, NULL)")
# Drawing the time series
sm["id0"].plot(ts = "time")
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/plot2.png" width="400" /></p>

```
sm["id0"].plot(ts = "time", area = True)
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/plot4.png" width="400" /></p>

```
# Plot by grouping by id
sm.cumsum(name = "val_cumsum", column = "val", by = ["id"], order_by = ["time"]).filter("id <= 2")
sm["val_cumsum"].plot(ts = "time", by = "id")
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/plot5.png" width="400" /></p>

#### pow

```
vColumn.pow(self, x: float)
```
Apply the pow(x) function to the column elements. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A float representing the power exponent.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].pow(x = 2)

#Output
        x  
0    25.0  
1     1.0  
2     4.0  
3    81.0  
Name: x, Number of rows: 4, dtype: float
```

#### prev

```
vColumn.prev(self, order_by: list, by: list = [])
```
Replace the element of the column by the previous one. <br>

<b>Parameters</b> 

<ul>
	<li> <b>order_by: </b> &#60;list&#62; <br>
		How to order the data.
	<li> <b>by: </b> &#60;list&#62;, optional <br>
		How to group the data.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
print(sm)
sm["val"].add_copy("prev")
sm["next"].prev(order_by = ["time"], by = ["id"])

#Output
                    time          val    id         prev  
0    2014-01-01 11:00:00    0.0290000     0         None  
1    2014-01-01 13:45:00    0.2770000     0    0.0290000  
2    2014-01-02 10:45:00    0.3210000     0    0.2770000  
3    2014-01-02 11:15:00    0.3050000     0    0.3210000  
4    2014-01-02 13:45:00    0.3580000     0    0.3050000  
...                  ...          ...   ...          ...  
Name: smart_meters, Number of rows: 11844, Number of columns: 4
```

#### product / prod

```
vColumn.prod(self)
```
Returns the column product. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["survived"].prod()

#Output
0.0
```

#### quantile

```
vColumn.quantile(self, x: float)
```
Returns the column selected quantile. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A float living in [0,1] representing the quantile.
</ul>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].quantile(x = 0.1)

#Output
-6.6
```

#### rename

```
vColumn.rename(self, new_name: str)
```
Change the column alias. <br>

<b>Parameters</b> 

<ul>
	<li> <b>new_name: </b> &#60;str&#62; <br>
		New alias.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].rename(new_name = "y")

#Output
      y  
0     5  
1    -1  
2     2  
3    -9  
Name: y, Number of rows: 4, dtype: int
```

#### round

```
vColumn.round(self, n: int)
```
Round the column elements with the input integer. <br>

<b>Parameters</b> 

<ul>
	<li> <b>n: </b> &#60;int&#62; <br>
		The integer used to round the column elements.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = relation = "((SELECT 5.12132 AS x) UNION ALL (SELECT -1.213 AS x) UNION ALL (SELECT 2.12347 AS x) UNION ALL (SELECT -9.965 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
            x  
0     5.12132  
1    -1.21300  
2     2.12347  
3    -9.96500  
Name: x, Number of rows: 4, dtype: numeric(6,5)

vdf["x"].round(n = 1)

#Output
             x  
0      5.10000  
1     -1.20000  
2      2.10000  
3    -10.00000  
Name: x, Number of rows: 4, dtype: numeric(6,5)
```

#### sem

```
vColumn.sem(self)
```
Returns the column unbiased standard error of the mean. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"].std()

#Output
1.49928585339507
```

#### skewness / skew

```
vColumn.skewness(self)
```
Returns the column unbiased skewness. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].skew()

#Output
0.408876460779437
```

#### slice

```
slice(self, length: int, unit: str = "second", start: bool = True)
```
Slice the time series. <br>

<b>Parameters</b> 

<ul>
	<li> <b>length: </b> &#60;int&#62; <br>
		Slice size.
	<li> <b>unit: </b> &#60;str&#62;, optional <br>
		Slice size unit.
	<li> <b>start: </b> &#60;bool&#62;, optional <br>
		Consider the floor of the slicing or the next one.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
sm["time"]

# Output

                    time  
0    2014-01-01 01:15:00  
1    2014-01-01 02:30:00  
2    2014-01-01 03:00:00  
3    2014-01-01 05:00:00  
4    2014-01-01 06:00:00  
...                  ...  
Name: time, Number of rows: 11844, dtype: timestamp

sm["time"].slice(length = "1", unit = "hour")

# Output

                    time  
0    2014-01-01 01:00:00  
1    2014-01-01 02:00:00  
2    2014-01-01 03:00:00  
3    2014-01-01 05:00:00  
4    2014-01-01 06:00:00  
...                  ...  
Name: time, Number of rows: 11844, dtype: timestamp
```

#### std

```
vColumn.std(self)
```
Returns the column standard deviation. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"].std()

#Output
52.6460729831293
```

#### str_contains

```
vColumn.str_contains(self, pat: str)
```
Verify if a regular expression is in each of the column elements. The column will be transformed. <br>

<b>Parameters</b> 

<ul>
	<li> <b>pat: </b> &#60;str&#62; <br>
		The regular expression.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["name"]

#Output
                                       name  
0              Allison, Miss. Helen Loraine  
1      Allison, Mr. Hudson Joshua Creighton  
2  Allison, Mrs. Hudson J C (Bessie Wald...  
3                    Andrews, Mr. Thomas Jr  
4                   Artagaveytia, Mr. Ramon  
...                                     ...  
Name: name, Number of rows: 1234, dtype: varchar(164)

titanic["name"].str_contains(' ([A-Za-z]+)\.')

#Output
     name  
0    True  
1    True  
2    True  
3    True  
4    True  
...   ...  
Name: name, Number of rows: 1234, dtype: boolean
```

#### str_count

```
vColumn.str_count(self, pat: str)
```
Compute the number of times a regular expression is in each of the column elements. The column will be transformed. <br>

<b>Parameters</b> 

<ul>
	<li> <b>pat: </b> &#60;str&#62; <br>
		The regular expression.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["name"]

#Output
                                       name  
0              Allison, Miss. Helen Loraine  
1      Allison, Mr. Hudson Joshua Creighton  
2  Allison, Mrs. Hudson J C (Bessie Wald...  
3                    Andrews, Mr. Thomas Jr  
4                   Artagaveytia, Mr. Ramon  
...                                     ...  
Name: name, Number of rows: 1234, dtype: varchar(164)

titanic["name"].str_count(' ([A-Za-z]+)\.')

#Output
     name  
0       1  
1       1  
2       1  
3       1  
4       1  
...   ...  
Name: name, Number of rows: 1234, dtype: int
```

#### str_extract

```
vColumn.str_extract(self, pat: str)
```
Extract the regular expression in each of the column elements. The column will be transformed. <br>

<b>Parameters</b> 

<ul>
	<li> <b>pat: </b> &#60;str&#62; <br>
		The regular expression.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["name"]

#Output
                                       name  
0              Allison, Miss. Helen Loraine  
1      Allison, Mr. Hudson Joshua Creighton  
2  Allison, Mrs. Hudson J C (Bessie Wald...  
3                    Andrews, Mr. Thomas Jr  
4                   Artagaveytia, Mr. Ramon  
...                                     ...  
Name: name, Number of rows: 1234, dtype: varchar(164)

titanic["name"].str_extract(' ([A-Za-z]+)\.')

#Output
       name  
0     Miss.  
1       Mr.  
2      Mrs.  
3       Mr.  
4       Mr.  
...     ...  
Name: name, Number of rows: 1234, dtype: varchar(164)
```

#### str_replace

```
vColumn.str_replace(self, to_replace: str, value: str = "")
```
Replace the regular expression in each of the column elements by another value. The column will be transformed. <br>

<b>Parameters</b> 

<ul>
	<li> <b>to_replace: </b> &#60;str&#62; <br>
		The regular expression to replace.
	<li> <b>value: </b> &#60;str&#62;, optional <br>
		The new value.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["name"]

#Output
                                       name  
0              Allison, Miss. Helen Loraine  
1      Allison, Mr. Hudson Joshua Creighton  
2  Allison, Mrs. Hudson J C (Bessie Wald...  
3                    Andrews, Mr. Thomas Jr  
4                   Artagaveytia, Mr. Ramon  
...                                     ...  
Name: name, Number of rows: 1234, dtype: varchar(164)

titanic["name"].str_replace(' ([A-Za-z]+)\.')

#Output
                                       name  
0                    Allison, Helen Loraine  
1          Allison, Hudson Joshua Creighton  
2  Allison, Hudson J C (Bessie Waldo Dan...  
3                        Andrews, Thomas Jr  
4                       Artagaveytia, Ramon  
...                                     ...  
Name: name, Number of rows: 1234, dtype: varchar(672)
```

#### str_slice

```
vColumn.str_slice(self, start: int, step: int)
```
Slice the column expression. The column will be transformed. <br>

<b>Parameters</b> 

<ul>
	<li> <b>start: </b> &#60;int&#62; <br>
		Where to start on the expression.
	<li> <b>step: </b> &#60;int&#62; <br>
		The step to use (output expression length).
</ul>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["name"]

#Output
                                       name  
0              Allison, Miss. Helen Loraine  
1      Allison, Mr. Hudson Joshua Creighton  
2  Allison, Mrs. Hudson J C (Bessie Wald...  
3                    Andrews, Mr. Thomas Jr  
4                   Artagaveytia, Mr. Ramon  
...                                     ...  
Name: name, Number of rows: 1234, dtype: varchar(164)

titanic["name"].str_slice(0, 5)

#Output
     name  
0    Alli  
1    Alli  
2    Alli  
3    Andr  
4    Arta  
...   ...  
Name: name, Number of rows: 1234, dtype: varchar(20)
```

#### sub

```
vColumn.sub(self, x: float)
```
Subtract a float from the column elements. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A float number.
</ul>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT 5 AS x) UNION ALL (SELECT -1 AS x) UNION ALL (SELECT 2 AS x) UNION ALL (SELECT -9 AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")
vdf["x"]

#Output
      x  
0     5  
1    -1  
2     2  
3    -9  
Name: x, Number of rows: 4, dtype: int

vdf["x"].sub(x = 2)

#Output
       x  
0      3  
1     -3  
2      0  
3    -11  
Name: x, Number of rows: 4, dtype: int
```

#### sum

```
vColumn.sum(self)
```
Returns the column sum. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"].sum()

#Output
41877.3576
```

#### tail

```
vColumn.tail(self, limit: int = 5, offset: int = 0)
```
Returns a part of the column. The tail is not necessary the end of the object. <br>

<b>Parameters</b> 

<ul>
	<li> <b>limit: </b> &#60;int&#62;, optional <br>
		The number of elements to return.
	<li> <b>offset: </b> &#60;int&#62;, optional <br>
		The number of elements to skip.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the tail (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"].tail(limit = 4, offset = 10)

#Output
         fare  
10   35.50000  
11   26.55000  
12   30.50000  
13   50.49580  
...       ...  
Name: fare, Number of rows: 1234, dtype: numeric(10,5)
```

#### to_enum

```
vColumn.to_enum(self, h: float = 0)
```
Converts the column to categorical. <br>

<b>Returns</b> 

The vColumn itself. <br>

<b>Parameters</b> 

<ul>
	<li> <b>h: </b> &#60;float&#62;, optional <br>
		The interval size to convert used to convert the column. If this parameter is equal to 0, an optimised interval will be computed.
</ul>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"]

#Output
          fare  
0    151.55000  
1    151.55000  
2    151.55000  
3      0.00000  
4     49.50420  
...        ...  
Name: fare, Number of rows: 1234, dtype: numeric(10,5)

titanic["fare"].to_enum()

#Output
          fare  
0    [141;188]  
1    [141;188]  
2    [141;188]  
3       [0;47]  
4      [47;94]  
...        ...  
Name: fare, Number of rows: 1234, dtype: varchar
```

#### topk

```
vColumn.topk(self, k: int = -1, dropna: bool = True)
```
Returns the top k most occurrent column elements. <br>

<b>Parameters</b> 

<ul>
	<li> <b>k: </b> &#60;int&#62;, optional <br>
		Number of elements to consider. If this parameter is equal to -1, all the categories will be returned.
	<li> <b>dropna: </b> &#60;bool&#62;, optional <br>
		Do not consider null values as a category.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the column topk categories (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["pclass"].topk()

#Output
           count             percent  
3            663    53.7277147487844  
1            312    25.2836304700162  
2            259    20.9886547811994 
```

#### to_timestamp

```
vColumn.to_timestamp(self)
```
Convert the column to timestamp. <br>

<b>Returns</b> 

The vColumn itself. <br>

<b>Example</b> <br>

```
from vertica_ml_python.vdataframe import vdf_from_relation
relation = "((SELECT '2014-01-01' AS x) UNION ALL (SELECT '2014-02-09' AS x)) z"
vdf = vdf_from_relation(relation, dsn = "VerticaDSN")

#Output
              x  
0    2014-01-01  
1    2014-02-09  
Name: x, Number of rows: 2, dtype: varchar(10)

vdf["x"].to_timestamp()

#Output
                       x  
0    2014-01-01 00:00:00  
1    2014-02-09 00:00:00  
Name: x, Number of rows: 2, dtype: timestamp
```

#### value_counts

```
vColumn.value_counts(self, k: int = 30)
```
Returns the top k most occurrent column elements and their respective count. <br>

<b>Parameters</b> 

<ul>
	<li> <b>k: </b> &#60;int&#62;, optional <br>
		Number of elements to consider. If this parameter is equal to -1, all the categories will be returned.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the value counts (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["pclass"].value_counts()

#Output
               value  
name        "pclass"  
dtype            int  
unique             3  
3                663  
1                312  
2                259 
```

#### var

```
vColumn.var(self)
```
Returns the column variance. <br>

<b>Example</b> <br>

```
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"].var()

#Output
2771.60900054498
```