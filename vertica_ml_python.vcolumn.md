  * [Virtual Column](#Virtual-Column)
    + [abs](#abs)
    + [add](#add)
    + [add_copy](#add_copy)
    + [add_prefix](#add_prefix)
    + [add_suffix](#add_suffix)
    + [aggregate](#aggregate--agg)
    + [apply](#apply)
    + [astype](#astype)
    + [avg](#avg--mean)
    + [boxplot](#boxplot)
    + [category](#category)
    + [clip](#clip)
    + [count](#count)
    + [date_part](#date_part)
    + [decode](#decode)
    + [density](#density)
    + [describe](#describe)
    + [discretize](#discretize)
    + [distinct](#distinct)
    + [divide](#divide--div)
    + [donut](#donut)
    + [drop](#drop-1)
    + [dropna](#dropna)
    + [drop_outliers](#drop_outliers)
    + [dtype](#dtype)
    + [ema](#ema)
    + [equals](#equals--eq)
    + [dropna](#dropna)
    + [fillna](#fillna)
    + [fill_outliers](#fill_outliers)
    + [ge](#ge)
    + [get_dummies](#get_dummies)
    + [gt](#gt)
    + [head](#head)
    + [hist](#hist)
    + [isdate](#isdate)
    + [isin](#isin)
    + [isnum](#isnum)
    + [kurtosis](#kurtosis--kurt)
    + [label_encode](#label_encode)
    + [le](#le)
    + [lt](#lt)
    + [mad](#mad)
    + [mae](#mae)
    + [max](#max)
    + [mean_encode](#mean_encode)
    + [median](#median)
    + [min](#min)
    + [mod](#mod)
    + [mode](#mode)
    + [mul](#mul)
    + [neq](#neq)
    + [next](#next)
    + [nlargest](#nlargest)
    + [normalize](#normalize)
    + [nsmallest](#nsmallest)
    + [numh](#numh)
    + [nunique](#nunique)
    + [pct_change](#pct_change)
    + [pie](#pie)
    + [plot](#plot)
    + [pow](#pow)
    + [prev](#prev)
    + [product / prod](#product--prod)
    + [quantile](#quantile)
    + [rename](#rename)
    + [round](#round)
    + [sem](#sem)
    + [skewness](#skewness--skew)
    + [slice](#slice)
    + [std](#std)
    + [str_contains](#str_contains)
    + [str_count](#str_count)
    + [str_extract](#str_extract)
    + [str_replace](#str_replace)
    + [str_slice](#str_slice)
    + [sub](#sub)
    + [sum](#sum)
    + [tail](#tail)
    + [topk](#topk)
    + [to_timestamp](#to_timestamp)
    + [value_counts](#value_counts)
    + [var](#var)    

## Virtual Column

### attributes

When the vDataframe is created, it will creates as many vColumn as there are columns in the input relation. The vColumn has only 3 attributes.
<ul>
	<li> <b>parent</b>: the vColumn parent (must be a vDataframe).
	<li> <b>alias</b>: the alias of the column.
	<li> <b>transformations</b>: list of all the Virtual Column transformations.
</ul>

The vColumn will be represented by vDataframe[] as they are the Virtual Dataframe main attributes.

### methods

#### abs

```python
vDataframe[].abs(self)
```
Apply the abs function to the column elements. <br>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].add(self, x: float)
```
Add a float to the column elements. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A float number.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].add_copy(self, name: str)
```
Add a column copy to the vDataframe. <br>

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Copy name.
</ul>

<b>Returns</b> 

The vDataframe parent. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].add_prefix(self, prefix: str)
```
Add a prefix to each of the column element. <br>

<b>Parameters</b> 

<ul>
	<li> <b>prefix: </b> &#60;str&#62; <br>
		The prefix.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].add_suffix(self, suffix: str)
```
Add a suffix to each of the column element. <br>

<b>Parameters</b> 

<ul>
	<li> <b>suffix: </b> &#60;str&#62; <br>
		The suffix.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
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

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].agg(["sum", "min"])

#Output
             "age"  
sum        30062.0  
min           0.33
```

#### apply

```python
vDataframe.apply(self, func: str, copy: bool = False, copy_name: str = "")
```
Apply the input function to the column. <br>

<b>Parameters</b> 

<ul>
	<li> <b>func: </b> &#60;str&#62; <br>
		The function to apply. The function's variable must be written using flower brackets '{}' (Example: EXP({}))
	<li> <b>copy: </b> &#60;bool&#62;, optional <br>
		Create a copy of the column in the vDataframe and apply the function on it.
	<li> <b>copy_name: </b> &#60;str&#62;, optional <br>
		Copy name.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].astype(self, dtype: str)
```
Convert the column to a new data type. <br>

<b>Parameters</b> 

<ul>
	<li> <b>dtype: </b> &#60;str&#62; <br>
		The new data type.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].avg(self)
```
Returns the column average. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].avg()

#Output
30.1524573721163
```

#### bar

```python
vDataframe[].bar(self,
	    method: str = "density",
	    of: str = "",
	    max_cardinality: int = 6,
	    bins: int = 0,
	    h: float = 0,
	    color: str = '#214579')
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

The parent vDataframe. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"].bar()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/bar.png" width="400" /></p>

#### boxplot

```python
vDataframe[].boxplot(self, 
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

The parent vDataframe. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].boxplot()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/boxplot1.png" width="400" /></p>

```python
titanic["age"].boxplot(by = "pclass")
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/boxplot2.png" width="400" /></p>

#### category

```python
vDataframe[].category(self)
```
Returns the column category. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["name"].category()

#Output
text
```

#### clip

```python
vDataframe[].clip(self, lower = None, upper = None)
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

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].count(self)
```
Returns the column count (number of non-NULL elements). <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].count()

#Output
997
```

#### date_part

```python
vDataframe[].date_part(self, field: str)
```
Extract a specific field from the column (only if the column is a timestamp). The column will be transformed. <br>

<b>Parameters</b> 

<ul>
	<li> <b>field: </b> &#60;str&#62; <br>
		The field to extract. It can be in [CENTURY | DAY | DECADE | DOQ | DOW | DOY | EPOCH | HOUR | ISODOW | ISOWEEK | ISOYEAR | MICROSECONDS | MILLENNIUM | MILLISECONDS | MINUTE | MONTH | QUARTER | SECOND | TIME ZONE | TIMEZONE_HOUR | TIMEZONE_MINUTE | WEEK | YEAR]
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].decode(self, values: dict, others = None)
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

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].density(self,
		a = None,
	        kernel: str = "gaussian",
		smooth: int = 200,
		color: str = '#214579')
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

The parent vDataframe. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].density()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/density.png" width="400" /></p>

#### describe

```python
vDataframe[].describe(method: str = "auto", max_cardinality: int = 6, numcol: str = "")
```
Summarise the column with mathematical information. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		auto | categorical | numerical | cat_stats <br>
		auto (default): This mode is used to detect the correct category. <br>
		numerical: This mode is used to print numerical information if it is possible. <br>
		categorical: This mode is used to only print the categorical variables information (text or <i>cardinality&le; max_cardinality</i>). <br>
		cat_stats: This mode is used to compute descriptive statistics of the 'numcol'
	<li> <b>max_cardinality: </b> &#60;bool&#62;, optional <br>
		The maximum cardinality of the column. Under this number the column is automatically considered as categorical.
        <li> <b>numcol: </b> &#60;str&#62;, optional <br>
		Column to use to compute the descriptive statistics (only used when mode is 'cat_stats')
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the mathematical information (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method.  <br>

<b>Note</b> 

The mathematical information are different depending on the data type and if they are categorical.

<b>Example</b> <br>

```python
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

#### discretize

```python
vDataframe[].discretize(self, h: float = 0)
```
Discretize the Virtual Column. <br>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		auto | same_width | same_freq | topk | smart <br>
                auto (default): Use method same_width for numerical, cast the other types to varchar <br>
		same_width: Compute regular width bins (only for numerical) <br>
		same_freq: Compute bins with the same number of elements (only for numerical) <br>
		topk: Keep the topk most frequent categories and merge the other into one unique category <br>
		smart: Use the Random Forest on a response column to find the most relevant interval to use for the discretization
	<li> <b>h: </b> &#60;float&#62;, optional <br>
		The interval size to convert used to convert the column. If this parameter is equal to 0, an optimised interval will be computed.
	<li> <b>bins: </b> &#60;int&#62;, optional <br>
		Number of bins used for the discretization (must be > 1)
	<li> <b>k: </b> &#60;int&#62;, optional <br>
		The number of elements to keep when using the 'topk' method
	<li> <b>new_category: </b> &#60;str&#62;, optional <br>
		The name of the remaining category when using the 'topk' method
	<li> <b>response: </b> &#60;str&#62;, optional <br>
		Response Column when using the 'smart' method
	<li> <b>temp_information: </b> &#60;tuple&#62;, optional <br>
		Tuple containing a view name and a model name used to store the Virtual Dataframe in a temporary view and the temporary RF model used to find the splitting values. These elements will be dropped at the end of the computation.
	<li> <b>min_bin_size: </b> &#60;int&#62;, optional <br>
		Minimum Number of elements in the bin when sing the 'smart' method
</ul>

<b>Example</b> <br>

```python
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

titanic["fare"].discretize()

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

#### distinct

```python
vDataframe[].distinct(self)
```
Returns all the columns distinct elements. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["pclass"].distinct()

#Output
[1, 2, 3]
```

#### divide / div

```python
vDataframe[].divide(self, x: float)
```
Div the column by a float. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A float number (!= 0).
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].donut(self,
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

The parent vDataframe. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].donut()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/donut.png" width="400" /></p>

#### drop

```python
vDataframe[].drop(self)
```
Drop the column from the vDataframe. <br>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].dropna(self)
```
Drop the elements having missing values. <br>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].drop_outliers(self, 
                           alpha: float = 0.05, 
                           use_threshold: bool = True, 
		           threshold: float = 4.0)
```
Drop the columns outliers. <br>

<b>Parameters</b> 

<ul>
	<li> <b>alpha: </b> &#60;float&#62; <br>
		Number representing the outliers threshold. Values lesser than quantile(alpha) or greater than quantile(1-alpha) will be dropped.
        <li> <b>use_threshold: </b> &#60;bool&#62;, optional <br>
		Use the threshold instead of the 'alpha' parameter.
	<li> <b>threshold: </b> &#60;float&#62;, optional <br>
		Use the Gaussian distribution to define the outliers. After normalizing the data, if the record is greater than the threshold it will be considered as an outlier.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].dtype(self)
```
Returns the column data type. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["name"].dtype()

#Output
varchar(164)
```

#### ema

```python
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

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].equals(self, x)
```
Verify if each element of the column is equal to the input element. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;anytype&#62; <br>
		Float, int or varchar.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe.fillna(self, 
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

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe.fill_outliers(self, 
                         method: str = "winsorize", 
                         alpha: float = 0.05,
                         use_threshold: bool = True, 
                         threshold: float = 4.0)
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
       <li> <b>use_threshold: </b> &#60;bool&#62;, optional <br>
		Use the threshold instead of the 'alpha' parameter.
	<li> <b>threshold: </b> &#60;float&#62;, optional <br>
		Use the Gaussian distribution to define the outliers. After normalizing the data, if the record is greater than the threshold it will be considered as an outlier.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].ge(self, x: float)
```
Verify if each element of the column is greater or equal to the input element. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A numerical element.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].get_dummies(self, 
		    prefix: str = "", 
		    prefix_sep: str = "_", 
		    drop_first: bool = True, 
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

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].gt(self, x: float)
```
Verify if each element of the column is greater to the input element. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A numerical element.
</ul>

<b>Example</b> <br>

```python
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

```python
vDataframe[].head(self, limit: int = 5)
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

```python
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

```python
vDataframe[].hist(self,
		  method: str = "density",
		  of: str = "",
		  max_cardinality: int = 6,
		  bins: int = 0,
		  h: float = 0,
		  color: str = '#214579')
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

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].hist()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/hist.png" width="400" /></p>

#### isdate

```python
vDataframe[].isdate(self)
```
Returns True if the column is a date. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].isdate()

#Output
False
```

#### isin

```python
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

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
# We verify if there was someone having 18 years old and someone having 52 years old
titanic["age"].isin(val = ["18", "52"])

#Output
[True, True]
```

#### isnum

```python
vDataframe[].isnum(self)
```
Returns True if the column is numerical. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].isnum()

#Output
True
```

#### kurtosis / kurt

```python
vDataframe[].kurtosis(self)
```
Returns the column unbiased kurtosis using Fisher?s definition. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].kurt()

#Output
0.15689691331997
```

#### label_encode

```python
vDataframe[].label_encode(self)
```
Encode the column using a bijection from the different categories to [0, n - 1] (n being the number of elements). <br>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].le(self, x: float)
```
Verify if each element of the column is lesser or equal to the input element. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A numerical element.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].lt(self, x: float)
```
Verify if each element of the column is lesser to the input element. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A numerical element.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].mad(self)
```
Returns the median absolute deviation of the column. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].mad()

#Output
8.0
```

#### mae

```python
vDataframe[].mae(self)
```
Returns the mean absolute error (deviation) of the column. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].mae()

#Output
11.254785419447906
```

#### max

```python
vDataframe[].max(self)
```
Returns the column max. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].max()

#Output
80.0
```

#### mean_encode

```python
vDataframe[].mean_encode(self, response_column: str)
```
Encode the column using the average of the response column for the different categories. <br>

<b>Parameters</b> 

<ul>
	<li> <b>response_column: </b> &#60;str&#62; <br>
		The response column.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].median(self)
```
Returns the column median. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].median()

#Output
28.0
```

#### min

```python
vDataframe[].min(self)
```
Returns the column min. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].min()

#Output
0.33
```

#### mod

```python
vDataframe[].mod(self, n: int)
```
Apply the mod(n) function to the column elements. <br>

<b>Parameters</b> 

<ul>
	<li> <b>n: </b> &#60;int&#62; <br>
		An integer.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].mode(self, dropna: bool = True)
```
Returns the column mode (most occurrent element). <br>

<b>Parameters</b> 

<ul>
	<li> <b>dropna: </b> &#60;bool&#62;, optional <br>
		Do not consider null values as a category.
</ul>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["pclass"].mode()

#Output
3
```

#### mul

```python
vDataframe[].mul(self, x: float)
```
Multiply all the column elements by a float. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A number.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].neq(self, x)
```
Verify if each element of the column is not equal to the input element. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;anytype&#62; <br>
		Float, int or varchar.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].next(self, order_by: list, by: list = [])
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

The parent vDataframe. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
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
#### nlargest

```python
vDataframe.nlargest(self, n: int = 10)
```
Returns the n largest elements of the vDataframe sorting by a specific column. <br>

<b>Parameters</b> 

<ul>
	<li> <b>n: </b> &#60;int&#62;, optional <br>
		The number of elements to consider.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the vDataframe n largest elements (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"].nlargest

#Output
        age    body    survived      ticket                    
0    36.000    None           1    PC 17755
1    58.000    None           1    PC 17755 
2    35.000    None           1    PC 17755 
           cabin       sex    pclass    embarked    parch         fare   
0    B51 B53 B55      male         1           C        1    512.32920   
1    B51 B53 B55    female         1           C        1    512.32920   
2           B101      male         1           C        0    512.32920   
                                       name    boat    sibsp  
0        Cardeza, Mr. Thomas Drake Martinez       3        0  
1  Cardeza, Mrs. James Warburton Martine...       3        0  
2                    Lesurer, Mr. Gustave J       3        0  
Name: nlargest, Number of rows: 3, Number of columns: 14
```

#### normalize

```python
vDataframe[].normalize(self, method: str = "zscore")
```
normalize the column with a specific method. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;str&#62;, optional <br>
		zscore (default) | robust_zscore | minmax <br>
		The method used for the normalization.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

#### nsmallest

```python
vDataframe.nsmallest(self, n: int = 10)
```
Returns the n smallest elements of the vDataframe sorting by a specific column. <br>

<b>Parameters</b> 

<ul>
	<li> <b>n: </b> &#60;int&#62;, optional <br>
		The number of elements to consider.
</ul>

<b>Returns</b> 

The <b>tablesample</b> type containing the vDataframe n smallest elements (the information will be stored in the <b>values</b> attribute). You can convert this object to pandas using the <b>to_pandas</b> method or to vDataframe using the <b>to_vdf</b> method. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"].nsmallest

#Output
        age    body    survived    ticket    
0    39.000    None           0    112050    
1      None    None           0    112051 
2      None    None           0    112058   
     cabin     sex    pclass    embarked    parch       fare   
0      A36    male         1           S        0    0.00000   
1     None    male         1           S        0    0.00000   
2     B102    male         1           S        0    0.00000   
                                      name    boat    sibsp  
0                   Andrews, Mr. Thomas Jr    None        0  
1    Chisholm, Mr. Roderick Robert Crispin    None        0  
2                         Fry, Mr. Richard    None        0  
Name: nsmallest, Number of rows: 3, Number of columns: 14
```

#### numh

```python
vDataframe[].numh(self, method: str = "auto")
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

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"].numh()

#Output
47
```

#### nunique

```python
vDataframe[].nunique(self, approx: bool = False)
```
Returns the column cardinality. <br>

<b>Parameters</b> 

<ul>
	<li> <b>approx: </b> &#60;bool&#62;, optional <br>
		Returns the approximate cardinality instead of the exact one.
</ul>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["pclass"].nunique()

#Output
3
```

#### pct_change

```python
vDataframe[].pct_change(self, order_by: list, by: list = [])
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

```python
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

```python
vDataframe[].pie(self,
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

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["pclass"].pie()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/pie.png" width="400" /></p>

#### plot

```python
vDataframe.plot(self, 
		ts: str,
		by: str,
		start_date: str = "",
		end_date: str = ""
		color: str = '#214579', 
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

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
sm["id0"].plot(ts = "time", area = True)
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/plot4.png" width="400" /></p>

```python
# Plot by grouping by id
sm.cumsum(name = "val_cumsum", column = "val", by = ["id"], order_by = ["time"]).filter("id <= 2")
sm["val_cumsum"].plot(ts = "time", by = "id")
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/plot5.png" width="400" /></p>

#### pow

```python
vDataframe[].pow(self, x: float)
```
Apply the pow(x) function to the column elements. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A float representing the power exponent.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].prev(self, order_by: list, by: list = [])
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

The parent vDataframe. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_smart_meters
sm = load_smart_meters(cur)
sm["val"].add_copy("prev")
sm["prev"].prev(order_by = ["time"], by = ["id"])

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

```python
vDataframe[].prod(self)
```
Returns the column product. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["survived"].prod()

#Output
0.0
```

#### quantile

```python
vDataframe[].quantile(self, x: float)
```
Returns the column selected quantile. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A float living in [0,1] representing the quantile.
</ul>

<b>Example</b> <br>

```python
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

```python
vDataframe[].rename(self, new_name: str)
```
Change the column alias. <br>

<b>Parameters</b> 

<ul>
	<li> <b>new_name: </b> &#60;str&#62; <br>
		New alias.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].round(self, n: int)
```
Round the column elements with the input integer. <br>

<b>Parameters</b> 

<ul>
	<li> <b>n: </b> &#60;int&#62; <br>
		The integer used to round the column elements.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].sem(self)
```
Returns the column unbiased standard error of the mean. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"].std()

#Output
1.49928585339507
```

#### skewness / skew

```python
vDataframe[].skewness(self)
```
Returns the column unbiased skewness. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["age"].skew()

#Output
0.408876460779437
```

#### slice

```python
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

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].std(self)
```
Returns the column standard deviation. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"].std()

#Output
52.6460729831293
```

#### str_contains

```python
vDataframe[].str_contains(self, pat: str)
```
Verify if a regular expression is in each of the column elements. The column will be transformed. <br>

<b>Parameters</b> 

<ul>
	<li> <b>pat: </b> &#60;str&#62; <br>
		The regular expression.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].str_count(self, pat: str)
```
Compute the number of times a regular expression is in each of the column elements. The column will be transformed. <br>

<b>Parameters</b> 

<ul>
	<li> <b>pat: </b> &#60;str&#62; <br>
		The regular expression.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].str_extract(self, pat: str)
```
Extract the regular expression in each of the column elements. The column will be transformed. <br>

<b>Parameters</b> 

<ul>
	<li> <b>pat: </b> &#60;str&#62; <br>
		The regular expression.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].str_replace(self, to_replace: str, value: str = "")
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

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].str_slice(self, start: int, step: int)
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

```python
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

```python
vDataframe[].sub(self, x: float)
```
Subtract a float from the column elements. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float&#62; <br>
		A float number.
</ul>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].sum(self)
```
Returns the column sum. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"].sum()

#Output
41877.3576
```

#### tail

```python
vDataframe[].tail(self, limit: int = 5, offset: int = 0)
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

```python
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

#### topk

```python
vDataframe[].topk(self, k: int = -1, dropna: bool = True)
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

```python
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

```python
vDataframe[].to_timestamp(self)
```
Convert the column to timestamp. <br>

<b>Returns</b> 

The parent vDataframe. <br>

<b>Example</b> <br>

```python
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

```python
vDataframe[].value_counts(self, k: int = 30)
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

```python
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

```python
vDataframe[].var(self)
```
Returns the column variance. <br>

<b>Example</b> <br>

```python
from vertica_ml_python.learn.datasets import load_titanic
titanic = load_titanic(cur)
titanic["fare"].var()

#Output
2771.60900054498
``` 

<br>

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/logo2.png" width="400" /></p>