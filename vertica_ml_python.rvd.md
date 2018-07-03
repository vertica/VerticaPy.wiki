- [Warning](#warning)
- [Resilient Vertica Dataset](#resilient-vertica-dataset)
  * [RVD initialization](#rvd-initialization)
  * [RVD attributes](#rvd-attributes)
  * [RVD methods](#rvd-methods)
    + [add_feature](#add_feature)
    + [bar](#bar)
    + [corr](#corr)
    + [corr_log](#corr_log)
    + [count](#count)
    + [current_table](#current_table)
    + [describe](#describe)
    + [drop_columns](#drop_columns)
    + [dsn_restart](#dsn_restart)
    + [dtypes](#dtypes)
    + [filter](#filter)
    + [fully_stacked_bar](#fully_stacked_bar)
    + [group_by](#group_by)
    + [head](#head)
    + [help](#help)
    + [hexbin](#hexbin)
    + [hist](#hist)
    + [history](#history)
    + [missing](#missing)
    + [multiple_hist](#multiple_hist)
    + [normalize](#normalize)
    + [pivot_table](#pivot_table)
    + [save](#save)
    + [scatter](#scatter)
    + [scatter_matrix](#scatter_matrix)
    + [select](#select)
    + [set_colors](#set_colors)
    + [set_cursor](#set_cursor)
    + [set_dsn](#set_dsn)
    + [set_figure_size](#set_figure_size)
    + [set_legend_loc](#set_legend_loc)
    + [set_limit](#set_limit)
    + [set_offset](#set_offset)
    + [sql_on_off](#sql_on_off)
    + [stacked_bar](#stacked_bar)
    + [stacked_hist](#stacked_hist)
    + [time_on_off](#time_on_off)
    + [train_test_split](#train_test_split)
    + [undo_all_filters](#undo_all_filters)
    + [undo_filter](#undo_filter)
    + [version](#version)
- [Resilient Vertica Column](#resilient-vertica-column)
  * [RVC attributes](#rvc-attributes)
  * [RVC methods](#rvc-methods)
    + [abs](#abs)
    + [acos](#acos)
    + [add](#add)
    + [asin](#asin)
    + [atan](#atan)
    + [bar](#bar-1)
    + [boxplot](#boxplot)
    + [cardinality](#cardinality)
    + [category](#category)
    + [convert_to_num](#convert_to_num)
    + [count](#count-1)
    + [cos](#cos)
    + [cosh](#cosh)
    + [cot](#cot)
    + [date_part](#date_part)
    + [decode](#decode)
    + [degrees](#degrees)
    + [density](#density)
    + [describe](#describe)
    + [distinct](#distinct)
    + [div](#div)
    + [donut](#donut)
    + [drop_column](#drop_column)
    + [dropna](#dropna)
    + [dtype](#dtype)
    + [duplicate](#duplicate)
    + [enum](#enum)
    + [exp](#exp)
    + [fillna](#fillna)
    + [final_transformation](#final_transformation)
    + [floor](#floor)
    + [head](#head)
    + [hist](#hist-1)
    + [label_encode](#label_encode)
    + [log](#log)
    + [max](#max)
    + [mean](#mean)
    + [mean_encode](#mean_encode)
    + [median](#median)
    + [min](#min)
    + [mod](#mod)
    + [mult](#mult)
    + [normalize](#normalize-1)
    + [one_hot_encoder](#one_hot_encoder)
    + [outliers](#outliers)
    + [percentile_cont](#percentile_cont)
    + [pie](#pie)
    + [pow](#pow)
    + [radians](#radians)
    + [regexp_substr](#regexp_substr)
    + [rename](#rename)
    + [round](#round)
    + [sign](#sign)
    + [sin](#sin)
    + [sinh](#sinh)
    + [sqrt](#sqrt)
    + [std](#std)
    + [sub](#sub)
    + [tan](#tan)
    + [tanh](#tanh)
    + [undo_impute](#undo_impute)
    + [value_counts](#value_counts)
- [Functions](#functions)
  * [drop_table](#drop_table)
  * [drop_view](#drop_view)
  * [read_csv](#read_csv)
  * [run_query](#run_query)

## Warning

&#9888; <b>Before creating a RVD be sure that the names of your table/view columns do not contain illegal characters such as space ' ', dot '.', comma ','... Be sure to have the required libraries installed and check your Vertica version. You can have information about what you can do using the <i>RVD.version()</i> method.</b>

## Resilient Vertica Dataset

The RVD is a <b>Python</b> object which will keep in mind all the user modifications in order to use an optimized SQL query. It will send the query to the database which will use its aggregations to compute fast results. It is created using a view or a table stored in the user database and a database cursor. It will create for each column of the table a RVC (Resilient Vertica Column) which will store for each column its name, its imputations and allows to do easy modifications and explorations. 

RVC and RVD coexist and one can not live without the other. RVC will use the RVD information and reciprocally. It is imperative to understand both structures to know how to use the entire object.

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/RVD.png"  width="550" /></p>

When the user imputes or filters the data, the RVD gets in memory all the transformations to select for each query the needed data in the input relation. Let's try to understand thanks to an example.

```
# We create the RVD
titanic=RVD('titanic',cur)

# We filter some values
titanic.filter("fare<100")

85 elements were filtered

# We impute the column age
titanic["age"].fillna(method="mean")

258 elements were filled

# We drop some missing values
titanic["fare"].dropna()

Nothing was dropped

# We encode the column embarked
titanic["embarked"].label_encode()

embarked      encoding 
Q                    0  
C                    1  
S                    2
The label encoding was successfully done.

# We print all the queries used during the next executions
titanic.sql_on_off(reindent=True)

# We summarize our RVD
titanic.describe()

```

We can see as follows, the query which was generated by our RVD.

```
select summarize_numcol(age, body, embarked, fare, parch, pclass, sibsp, survived) over ()
from
  (select *
   from
     (select coalesce(age,29.3879399585921) as age,
             boat as boat,
             body as body,
             cabin as cabin,
             decode(embarked,NULL,0,'Q',1,'C',2,'S',3,4) as embarked,
             fare as fare,
             homedest as homedest,
             name as name,
             parch as parch,
             pclass as pclass,
             sex as sex,
             sibsp as sibsp,
             survived as survived,
             ticket as ticket
      from
        (select age as age,
                boat as boat,
                body as body,
                cabin as cabin,
                embarked as embarked,
                fare as fare,
                homedest as homedest,
                name as name,
                parch as parch,
                pclass as pclass,
                sex as sex,
                sibsp as sibsp,
                survived as survived,
                ticket as ticket
         from titanic) t1
      where fare<100
        offset 0) t2
   where fare is not null) new_table
```

The RVD will try to keep in mind where the transformations occurred in order to use the appropriate query. In that case, when the user has done a lot of transformations, it is highly recommended to save the RVD in order to gain in efficiency (using the save method). We can also see all the modifications using the <b>history</b> method.

```
titanic.history()

#Output
The RVD was modified many times: 
 * {Tue Feb  6 15:44:51 2018} [Filter]: 85 elements were filtered using the filter 'fare<100'
 * {Tue Feb  6 15:44:51 2018} [Fillna]: 258 missing values of the RVC 'age' were filled using the imputation 'coalesce({},29.3879399585921)'.
 * {Tue Feb  6 15:44:52 2018} [Label Encode]: The RVC 'embarked' was imputed with the 'label encoding'.
	None => 0
	Q => 1
	C => 2
	S => 3
	others => 4
```

### why RVD?

It is normal to ask the question. When we look at the definition of resilience, we can see that "Resilience is the ability to provide and maintain an acceptable level of service in the face of faults and challenges to normal operation" (Wikipedia). As the RVD keeps in mind all the user actions, it can easily be recreated from scratch. Besides, if the connection to the database failed, it is easy to set a new database cursor using the <b>set_cursor</b> method or if the connection was made using a DSN the <b>dsn_restart</b> method. The RVD will never load data inside, all the aggregations are computed thanks to Vertica. Having this information, we know that the object will never crash because of the data. It is then resilient according to the definition. <br>

As all the data are inside Vertica, we can call it Vertica Dataset. We can even call the object RVVD (Resilient Virtual Vertica Dataset) as none of the modifications are made in the table. The RVD will just send SQL queries to get the information it needs.

### RVD initialization

To instantiate a new RVD, the user can use a database cursor and the name of a relation (table or view).
```
from vertica_ml_python import RVD

myRVD=RVD(input_relation,cursor)
```

The simplest way is to use directly a DSN (without setting a cursor).
```
myRVD=RVD(input_relation,dsn="VerticaDSN")
```
Using this method, the RVD keeps in mind the DSN name and in case of connection failure the user can restart a connection using the <b>dsn_restart</b> method.

<b>Example</b> <br>

```
titanic=RVD("titanic",cursor)
print(titanic)

#Output
       age     boat    body    cabin    embarked        fare   \\
0     None        1    None     None           S    26.00000   \\
1     None       10    None     E101           Q    12.35000   \\
2     None       10    None     None           S    16.10000   \\
3     None       11    None     None           S    33.00000   \\
4     None       13    None     None           Q     7.72080   \\
5     None       13    None     None           Q     7.73330   \\
6     None       13    None     None           Q     7.75000   \\
7     None       13    None     None           Q     7.78750   \\
8     None       13    None     None           Q     7.82920   \\
9     None       13    None     None           Q     7.87920   \\
10    None       13    None     None           S     8.11250   \\
11    None       13    None     None           S    56.49580   \\
12    None       14    None     None           C    30.69580   \\
13    None       14    None     None           Q     7.75000   \\
14    None       14    None     None           S    13.00000   \\
15    None       15    None     None           C     7.22920   \\
16    None       15    None     None           Q     7.75000   \\
17    None       15    None     None           S     7.05000   \\
18    None    15 16    None     None           Q     7.75000   \\
19    None       16    None     None           Q     7.73330   \\
20    None       16    None     None           Q     7.73750   \\
21    None       16    None     None           Q     7.75000   \\
22    None       16    None     None           Q     7.75000   \\
23    None       16    None     None           Q     7.87920   \\
24    None       16    None     None           Q    15.50000   \\
25    None       16    None     None           Q    15.50000   \\
26    None       16    None     None           Q    15.50000   \\
27    None       16    None     None           Q    23.25000   \\
28    None       16    None     None           Q    23.25000   \\
29    None       16    None     None           Q    23.25000   \\
...    ...      ...     ...      ...         ...         ...   \\
--More--
Name: titanic, Number of rows: 1309, Number of columns: 14
```

In all the examples used, we consider that we created the four following RVDs:
```
titanic=RVD("titanic",cursor)
iris=RVD("iris",cursor)
expedia=RVD("expedia",cursor)
```

### RVD attributes

When the RVD is created, it will creates as many RVC as there are columns in the input relation (<b>columns</b> attribute). It will keep in minds the cursor, the input relation and the dsn if this connection method is used. It will also create 8 other attributes in order to keep in mind the user modifications. 
<ul>
	<li> <b>limit</b>: the maximum number of elements took into account.
	<li> <b>offset</b>: the number of skipped elements in the relation.
	<li> <b>query_on</b>: print all the queries executed by the RVD in the terminal.
	<li> <b>reindent</b>: indent all the queries printed by the RVD using sqlparse (available in github)
	<li> <b>time_on</b>: print all the queries elapsed time in the terminal.
	<li> <b>legend_loc</b>: the legend location.
	<li> <b>rvd_history</b>: keep in mind all the user actions.
	<li> <b>colors</b>: the colors used to draw the different charts.
</ul>

For example, when the user wants to create a new column in the RVD. The RVD will create a new RVC and will add it in the list of RVC (<b>columns</b> attribute). If it wants to delete a column, the RVD will simply delete it from the list of RVC. The table initial is then never changed !

### RVD methods

#### add_feature

```
RVD.add_feature(alias, imputation)
```
Add a new feature to the RVD (a new RVC will be created). <br>

<b>Parameters</b> 

<ul>
	<li> <b>alias: </b> &#60;str&#62; <br>
		Name of the new feature.
	<li> <b>imputation: </b> &#60;str&#62; <br>
		Relation used to compute the new feature.
</ul>

<b>Example</b> <br>

```
titanic.add_feature(alias="family_size",imputation="parch+sibsp+1")

#Output
The new RVC 'family_size' was added to the RVD.
```

#### bar

```
RVD.bar(columns, method="density", of=None, max_cardinality=[6,6], h=[None,None], color=None, limit_distinct_elements=200)
```
Draw the corresponding 2 variables bar chart. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list of str&#62; <br>
		The two columns used to draw the bar chart (first will be on the x-axis and the second in the y-axis)
	<li> <b>method: </b> &#60;str&#62;, <i>optional</i> <br>
		count | density | avg | min | max | sum <br>
		count: count is used as aggregation <br>
		density (default): density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed
	<li> <b>of: </b> &#60;str&#62;, <i>optional</i> <br>
		The column used to compute the aggregation. This variable is used only if "method" in {avg | min |max | sum}
	<li> <b>max_cardinality: </b> &#60;list of positive int&#62;, <i>optional</i> <br>
		The maximum cardinality of each column. Under this number the column is automatically considered as categorical.
	<li> <b>h: </b> &#60;list of positive float&#62;, <i>optional</i> <br>
		The interval size of each column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically. If the column is a date, h represents the interval size in seconds.
	<li> <b>color: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The color list for each category	
	<li> <b>limit_distinct_elements: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum number of distinct elements. The other categories will be ignored.
</ul>

<b>Example</b> <br>

```
titanic.bar(columns=["age","pclass"])
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/bar2D.png"  width="550" /></p>

#### corr

```
RVD.corr(columns=[], cmap="PRGn", show=True)
```
Compute the correlation matrix of the corresponding RVD columns, excluding NA/null values. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list of str&#62;, <i>optional</i> <br>
		List of the columns the user wants to consider.
	<li> <b>cmap: </b> &#60;str&#62;, <i>optional</i> <br>
		Color Maps.
	<li> <b>show: </b> &#60;bool&#62;, <i>optional</i> <br>
		Display the result using matplotlib.
</ul>

<b>Returns</b> 

An object named column_matrix containing the matrix (the information will be stored in the data_columns attribute).  <br>

<b>Example</b> <br>

```
titanic.corr()

#Output
                 age      body      fare     parch    pclass   \\
age                1     0.059     0.179    -0.151    -0.408   \\
body           0.059         1    -0.043     0.051    -0.035   \\
fare           0.179    -0.043         1     0.222    -0.559   \\
parch         -0.151     0.051     0.222         1     0.018   \\
pclass        -0.408    -0.035    -0.559     0.018         1   \\
sibsp         -0.244      -0.1      0.16     0.374     0.061   \\
survived      -0.056         0     0.244     0.083    -0.312   \\
               sibsp    survived  
age           -0.244      -0.056  
body            -0.1           0  
fare            0.16       0.244  
parch          0.374       0.083  
pclass         0.061      -0.312  
sibsp              1      -0.028  
survived      -0.028           1 
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/corr.png"  width="450" /></p>

#### corr_log

```
RVD.corr_log(columns=[], cmap="PRGn", epsilon=1e-8, show=True)
```
Compute the log correlation matrix of the corresponding RVD columns, excluding NA/null values. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list of str&#62;, <i>optional</i> <br>
		List of the columns the user wants to consider.
	<li> <b>cmap: </b> &#60;str&#62;, <i>optional</i> <br>
		Color Maps.
	<li> <b>epsilon: </b> &#60;float&#62;, <i>optional</i> <br>
		Add epsilon to the log computation in order to avoid forbidden values.
	<li> <b>show: </b> &#60;bool&#62;, <i>optional</i> <br>
		Display the result using matplotlib.
</ul>

<b>Returns</b> 

An object named column_matrix containing the matrix (the information will be stored in the data_columns attribute).  <br>

<b>Example</b> <br>

```
titanic.corr()

#Output
                   log(age)    log(body)    log(fare)    log(parch)    log(pclass)   \\
age                   0.839        0.138        0.061         -0.24         -0.414   \\
body                  0.105        0.871        0.051           0.0         -0.029   \\
fare                  0.114         0.02        0.369         0.245         -0.583   \\
parch                -0.271        0.011        0.167         0.819          0.017   \\
pclass               -0.298       -0.106       -0.216        -0.034          0.992   \\
sibsp                -0.318       -0.145        0.166         0.445          0.055   \\
survived             -0.104         None        0.168         0.171         -0.311   \\
                   log(sibsp)    log(survived)  
age                    -0.108           -0.056  
body                   -0.037             None  
fare                    0.212            0.244  
parch                   0.349            0.083  
pclass                 -0.092           -0.312  
sibsp                   0.722           -0.028  
survived                0.101              1.0 
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/corr_log.png"  width="550" /></p>

#### count

```
RVD.count()
``` 

<b>Returns</b> 

Returns the RVD count.

<b>Example</b> <br>

```
titanic.count()

#Output
1309
```

#### current_table

```
RVD.current_table()
``` 

<b>Returns</b> 

Returns the RVD current virtual table.

<b>Example</b> <br>

```
titanic.current_table()

#Output
"(select * from (select coalesce(age,avg(age) over (partition by pclass,gender)) as age, decode(embarked,'Q',0,'C',1,'S',2,3) as embarked, fare as fare, parch as parch, pclass as pclass, sibsp as sibsp, survived as survived, decode(gender,'female',0,'male',1,2) as gender from (select age as age, embarked as embarked, fare as fare, parch as parch, pclass as pclass, sibsp as sibsp, survived as survived, sex as gender from titanic) t1 offset 0) t2 where embarked is not null and fare is not null) new_table"
```

#### describe

```
RVD.describe(mode="auto", columns=None, include_cardinality=True)
```
Summarize the dataset with mathematical information. <br>

<b>Parameters</b> 

<ul>
	<li> <b>mode: </b> &#60;str&#62;, <i>optional</i> <br>
		auto | all | categorical | date <br>
		auto (default): This mode is used to have only numerical information. Other types are ignored. <br>
		all: This mode is used to print each column information one by one. <br>
		categorical: This mode is used to only print the categorical variables information (text or <i>cardinality&le;6</i>) <br>
		date: This mode is used to only print the date variables information
	<li> <b>columns: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The columns used to compute the mathematical information.
	<li> <b>include_cardinality: </b> &#60;bool&#62;, <i>optional</i> <br>
		Include the cardinality of each element in the computation (only used when mode is "auto")
</ul>

<b>Returns</b> 

Only when mode is "auto": An object named column_matrix containing all the summarized information (they will be stored in the data_columns attribute). <br>

<b>Note</b> 

The mathematical information are different depending on the data type and if they are categorical. For more flexibility, the user can use the RVC <b>describe</b> method which is specific to each column of the dataset. <br>

<b>Example</b> <br>

```
#auto
titanic.describe()

#Output
              count                 mean                  std     min   \\
age            1046      29.881137667304     14.4134932112713    0.17   \\
body            121     160.809917355372     97.6969219960031     1.0   \\
fare           1308     33.2954792813456     51.7586682391741     0.0   \\
parch          1309    0.385026737967914    0.865560275349515     0.0   \\
pclass         1309     2.29488158899923    0.837836018970128     1.0   \\
sibsp          1309    0.498854087089381      1.0416583905961     0.0   \\
survived       1309    0.381970970206264    0.486055170866483     0.0   \\
                 25%        50%       75%         max    cardinality  
age             21.0       28.0      39.0        80.0             98  
body            72.0      155.0     256.0       328.0            121  
fare          7.8958    14.4542    31.275    512.3292            281  
parch            0.0        0.0       0.0         9.0              8  
pclass           2.0        3.0       3.0         3.0              3  
sibsp            0.0        0.0       1.0         8.0              7  
survived         0.0        0.0       1.0         1.0              2 

#all
titanic.describe(mode="all")

#Output
count                    1046
mean          29.881137667304
std          14.4134932112713
min                      0.17
25%                      21.0
50%                      28.0
75%                      39.0
max                      80.0
cardinality                98
Name: age,dtype: numeric(6,3)
------------------------------
823            None
252          Others
39               13
38                C
37               15
33               14
31                4
cardinality      27
Name: boat,dtype: varchar(30)
------------------------------
count                     121
mean         160.809917355372
std          97.6969219960031
min                       1.0
25%                      72.0
50%                     155.0
75%                     256.0
max                     328.0
cardinality               121
Name: body,dtype: int
----------------------
--More--
```

#### drop_columns

```
RVD.drop_columns(columns=[])
```
Drop all the selected RVC from the RVD. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list of str&#62; <br>
		Name of the different columns.
</ul>

<b>Example</b> <br>

```
titanic.drop_columns(columns=["body","cabin","boat","homedest","ticket"])

#Output
RVC 'body' deleted from the RVD.
RVC 'cabin' deleted from the RVD.
RVC 'boat' deleted from the RVD.
RVC 'homedest' deleted from the RVD.
RVC 'ticket' deleted from the RVD.
```

#### dsn_restart

```
RVD.dsn_restart()
```
Set a new RVD cursor using the corresponding DSN. <br>

<b>Example</b> <br>

```
# If the connection to the Vertica DB failed and you used a DSN to create the RVD
titanic.dsn_restart()
```

#### dtypes

```
RVD.dtypes()
```
Print all the RVC of the RVD and their corresponding types. <br>

<b>Example</b> <br>

```
titanic.dtypes()

#Output
                       type  
age            numeric(6,3)  
boat            varchar(30)  
body                    int  
cabin           varchar(30)  
embarked        varchar(20)  
fare          numeric(10,5)  
homedest       varchar(100)  
name           varchar(164)  
parch                   int  
pclass                  int  
sex             varchar(20)  
sibsp                   int  
survived                int  
ticket          varchar(36) 
Name: titanic,Number of rows: 1309,Number of columns: 14
```

#### filter

```
RVD.filter(conditions)
```
Filter the values of the RVD (adding a where clause) following the conditions. <br>

<b>Parameters</b> 

<ul>
	<li> <b>conditions: </b> &#60;list of str&#62; <br>
		The filtering conditions.
</ul>

<b>Example</b> <br>

```
titanic.filter(["age>3","fare<100"])

#Output
304 elements were filtered
78 elements were filtered
```

#### fully_stacked_bar

```
RVD.fully_stacked_bar(columns, max_cardinality=[6,6], h=[None,None], color=None, limit_distinct_elements=200)
```
Draw the corresponding 2 variables fully stacked bar chart. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list of str&#62; <br>
		The two columns used to draw the bar chart (first will be on the x-axis and the second in the y-axis)
	<li> <b>max_cardinality: </b> &#60;list of positive int&#62;, <i>optional</i> <br>
		The maximum cardinality of each column. Under this number the column is automatically considered as categorical.
	<li> <b>h: </b> &#60;list of positive float&#62;, <i>optional</i> <br>
		The interval size of each column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically.
	<li> <b>color: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The color list for each category	
	<li> <b>limit_distinct_elements: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum number of distinct elements. The other categories will be ignored.
</ul>

<b>Example</b> <br>

```
titanic.fully_stacked_bar(columns=["age","pclass"])
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/fully_stacked_bar.png"  width="550" /></p>

#### group_by

```
RVD.group_by(columns, aggregations, order_by=None, limit=1000)
```
Group the aggregations by the corresponding columns. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list of str&#62; <br>
		List of the columns to use for the group by.
	<li> <b>aggregations: </b> &#60;list of str&#62; <br>
		List of all the aggregations to compute.
	<li> <b>order_by: </b> &#60;list of str&#62;, <i>optional</i> <br>
		List of all the columns to order with.
	<li> <b>limit: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum number of elements to take into account.
</ul>

<b>Returns</b> 

An object named column_matrix containing all the grouped information (they will be stored in the data_columns attribute). <br>

<b>Example</b> <br>

```
titanic.group_by(['pclass','age'], ["count(*)","sum(survived)","sum(fare)"], limit=20)

#Output
      pclass       age    count    sum_survived      sum_fare  
0          1      None       39              19    2072.26650  
1          1     0.920        1               1     151.55000  
2          1     2.000        1               0     151.55000  
3          1     4.000        1               1      81.85830  
4          1     6.000        1               1     134.50000  
5          1    11.000        1               1     120.00000  
6          1    13.000        1               1     262.37500  
7          1    14.000        1               1     120.00000  
8          1    15.000        1               1     211.33750  
9          1    16.000        3               3     183.87920  
10         1    17.000        4               3     323.88330  
11         1    18.000        6               5     791.55000  
12         1    19.000        5               3     463.46250  
13         1    21.000        5               4     505.55000  
14         1    22.000        7               6     579.66250  
15         1    23.000        6               5     698.55830  
16         1    24.000        9               6    1003.25000  
17         1    25.000        5               3     379.51260  
18         1    26.000        3               3     245.62920  
19         1    27.000        7               5     808.12920  
...      ...       ...      ...             ...           ... 
count=212 rows, elapsed_time=0.012332916259765625
```

#### head

```
RVD.head(n=5)
```
Print in the terminal the first RVD rows. <br>

<b>Parameters</b> 

<ul>
	<li> <b>n: </b> &#60;positive int&#62; <br>
		The number of rows to print.
</ul>

<b>Example</b> <br>

```
titanic.head()

#Output
      age    boat    body    cabin    embarked        fare   \\
0    None       1    None     None           S    26.00000   \\
1    None      10    None     E101           Q    12.35000   \\
2    None      10    None     None           S    16.10000   \\
3    None      11    None     None           S    33.00000   \\
4    None      13    None     None           Q     7.72080   \\
...   ...     ...     ...      ...         ...         ...   \\
                 homedest                                      name   \\
0            New York, NY                    Salomon, Mr. Abraham L   \\
1          Harrisburg, PA                       Keane, Miss. Nora A   \\
2                    None  Thorneycroft, Mrs. Percival (Florence...   \\
3    London / Chicago, IL                Leitch, Miss. Jessie Wills   \\
4                    None           Riordan, Miss. Johanna Hannah     \\
...                   ...                                       ...   \\
--More--
Name: titanic, Number of rows: 1309, Number of columns: 14
```

#### help

```
RVD.help()
```
Return information about the RVD. <br>

<b>Example</b> <br>

```
titanic.help()

#Output

############################
#   _______      _______   #
#  |  __ \ \    / /  __ \  #
#  | |__) \ \  / /| |  | | #
#  |  _  / \ \/ / | |  | | #
#  | | \ \  \  /  | |__| | #
#  |_|  \_\  \/   |_____/  #
#                          #
#############################
#                           #
# Resilient Vertica Dataset #
#                           #
#############################

The RVD is a Python object which will keep in mind all the user modifications in order to use an optimized SQL query. 
--More--
```

#### hexbin

```
RVD.hexbin(columns, method="count", of=None, cmap='Blues', gridsize=10, color=None)
```
Draw the corresponding hexbin plot. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list of str&#62; <br>
		The two columns used to draw the hexbin (first will be on the x-axis and the second in the y-axis)
	<li> <b>method: </b> &#60;str&#62;, <i>optional</i> <br>
		count | density | avg | min | max | sum <br>
		count (default): count is used as aggregation <br>
		density: density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed
	<li> <b>of: </b> &#60;str&#62;, <i>optional</i> <br>
		The column used to compute the aggregation. This variable is used only if "method" in {avg | min |max | sum}
	<li> <b>cmap: </b> &#60;str&#62;, <i>optional</i> <br>
		Color Maps.
	<li> <b>gridsize: </b> &#60;positive int&#62;, <i>optional</i> <br>
		Grid Size.
	<li> <b>color: </b> &#60;str&#62;, <i>optional</i> <br>
		Hexbin outline color.
</ul>

<b>Example</b> <br>

```
titanic.hexbin(columns=["family_size","fare"],method="avg",of="survived")
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/hexbin.png"  width="550" /></p>

#### hist

```
RVD.hist(columns, method="density", of=None, max_cardinality=[6,6], h=[None,None], color=None, limit_distinct_elements=200)
```
Draw the corresponding 2 variables histogram. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list of str&#62; <br>
		The two columns used to draw the hist (first will be on the x-axis and the second in the y-axis)
	<li> <b>method: </b> &#60;str&#62;, <i>optional</i> <br>
		count | density | avg | min | max | sum <br>
		count: count is used as aggregation <br>
		density (default): density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed
	<li> <b>of: </b> &#60;str&#62;, <i>optional</i> <br>
		The column used to compute the aggregation. This variable is used only if "method" in {avg | min |max | sum}
	<li> <b>max_cardinality: </b> &#60;list of positive int&#62;, <i>optional</i> <br>
		The maximum cardinality of each column. Under this number the column is automatically considered as categorical.
	<li> <b>h: </b> &#60;list of positive float&#62;, <i>optional</i> <br>
		The interval size of each column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically. If the column is a date, h represents the interval size in seconds.
	<li> <b>color: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The color list for each category	
	<li> <b>limit_distinct_elements: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum number of distinct elements. The other categories will be ignored.
</ul>

<b>Example</b> <br>

```
titanic.hist(columns=["fare","survived"])
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/hist2D.png"  width="550" /></p>

#### history

```
RVD.history()
```
Resume all the modifications made on the RVD. <br>

<b>Example</b> <br>

```
# Modifications
titanic["body"].drop_column()
titanic["cabin"].drop_column()
titanic["boat"].drop_column()
titanic["homedest"].drop_column()
titanic["sex"].rename('gender')
titanic["ticket"].drop_column()
titanic["gender"].label_encode()
titanic["embarked"].dropna()
titanic["embarked"].label_encode()
titanic["name"].drop_column()
titanic["fare"].dropna()
titanic["age"].fillna(method="avg",by=["pclass","gender"])

# History
titanic.history()

#Output
The RVD was modified many times: 
 * {Tue Jan 30 18:10:48 2018} [Drop Column]: Column 'body' was deleted from the RVD.
 * {Tue Jan 30 18:10:48 2018} [Drop Column]: Column 'cabin' was deleted from the RVD.
 * {Tue Jan 30 18:10:48 2018} [Drop Column]: Column 'boat' was deleted from the RVD.
 * {Tue Jan 30 18:10:48 2018} [Drop Column]: Column 'homedest' was deleted from the RVD.
 * {Tue Jan 30 18:10:48 2018} [Drop Column]: Column 'sex' was deleted from the RVD.
 * {Tue Jan 30 18:10:48 2018} [Rename]: The RVC 'sex' was renamed 'gender'.
 * {Tue Jan 30 18:10:49 2018} [Drop Column]: Column 'ticket' was deleted from the RVD.
 * {Tue Jan 30 18:10:49 2018} [label Encode]: The RVC 'gender' was imputed with the 'label encoding'.
	female => 0
	male => 1
	others => 2
 * {Tue Jan 30 18:10:49 2018} [Dropna]: The 2 missing elements of column 'embarked' were dropped from the RVD.
 * {Tue Jan 30 18:10:49 2018} [label Encode]: The RVC 'embarked' was imputed with the 'label encoding'.
	Q => 0
	C => 1
	S => 2
	others => 3
 * {Tue Jan 30 18:10:49 2018} [Drop Column]: Column 'name' was deleted from the RVD.
 * {Tue Jan 30 18:10:49 2018} [Dropna]: The only missing element of column 'fare' was dropped from the RVD.
 * {Tue Jan 30 18:10:49 2018} [Fillna]: 263 missing values of the RVC 'age' were filled using the imputation 'coalesce({},avg({}) over (partition by pclass,gender))'.
```

#### missing

```
RVD.missing()
```
Print the array of all the RVD missing values. <br>

<b>Returns</b> 

An object named column_matrix containing all the missing information (they will be stored in the data_columns attribute). <br>

<b>Example</b> <br>

```
titanic.missing()

#Output
              total    percent  
body           1188      0.908  
cabin          1014      0.775  
boat            823      0.629  
homedest        564      0.431  
age             263      0.201  
embarked          2      0.002  
fare              1      0.001  
name              0        0.0  
ticket            0        0.0  
pclass            0        0.0  
sibsp             0        0.0  
survived          0        0.0  
parch             0        0.0  
sex               0        0.0 
```

#### multiple_hist

```
RVD.multiple_hist(columns, method="density", of=None, h=None, color=None)
```
Draw the corresponding numerical variables histograms in the same figure. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list of str&#62; <br>
		The columns used to draw the histograms (they must be numerical) <br>
		The maximum number of columns is 5.
	<li> <b>method: </b> &#60;str&#62;, <i>optional</i> <br>
		count | density | avg | min | max | sum <br>
		count: count is used as aggregation <br>
		density (default): density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed
	<li> <b>of: </b> &#60;str&#62;, <i>optional</i> <br>
		The column used to compute the aggregation. This variable is used only if "method" in {avg | min |max | sum}
	<li> <b>h: </b> &#60;list of positive float&#62;, <i>optional</i> <br>
		The interval size of each column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically. If the column is a date, h represents the interval size in seconds.
	<li> <b>color: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The color list for each column.	
	<li> <b>limit_distinct_elements: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum number of distinct elements. The other categories will be ignored.
</ul>

<b>Example</b> <br>

```
titanic.multiple_hist(columns=["age","fare"])
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/multiple_hist.png"  width="550" /></p>


#### normalize

```
RVD.normalize(method="zscore", with_int=False)
```
Normalize the numerical columns of the RVD using the corresponding method. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;str&#62;, <i>optional</i> <br>
		The method to be used: {zscore | robust_zscore | minmax}
	<li> <b>with_int: </b> &#60;bool&#62;, <i>optional</i> <br>
		Include integer columns for the global normalization.
</ul>

<b>Example</b> <br>

```
titanic.normalize()

#Output
The RVC 'age' was successfully normalized.
The RVC 'fare' was successfully normalized.
```

#### pivot_table

```
RVD.pivot_table(columns, method="count", of=None, max_cardinality=[20,20], h=[None,None], cmap='Blues', limit_distinct_elements=1000)
```
Draw the corresponding pivot table. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list of str&#62; <br>
		The two columns used to build the pivot table.
	<li> <b>method: </b> &#60;str&#62;, <i>optional</i> <br>
		count | density | avg | min | max | sum <br>
		count (default): count is used as aggregation <br>
		density: density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed.
	<li> <b>of: </b> &#60;str&#62;, <i>optional</i> <br>
		The column used to compute the aggregation. This variable is used only if "method" in {avg | min |max | sum}
	<li> <b>max_cardinality: </b> &#60;list of positive int&#62;, <i>optional</i> <br>
		The maximum cardinality of each column. Under this number the column is automatically considered as categorical.
	<li> <b>h: </b> &#60;list of positive float&#62;, <i>optional</i> <br>
		The interval size of each column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically. If the column is a date, h represents the interval size in seconds.
	<li> <b>cmap: </b> &#60;str&#62;, <i>optional</i> <br>
		Color Maps
	<li> <b>limit_distinct_elements: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum number of distinct elements. The other categories will be ignored.
	<li> <b>show: </b> &#60;bool&#62;, <i>optional</i> <br>
		Draw the pivot table using matplotlib.
	<li> <b>show: </b> &#60;bool&#62;, <i>optional</i> <br>
		Draw the pivot table using matplotlib.
</ul>

<b>Returns</b> 

An object named column_matrix containing the pivot table (the information will be stored in the data_columns attribute).  <br>

<b>Example</b> <br>

```
titanic.pivot_table(columns=["fare","survived"])

#Output
fare/survived          0      1  
[0.00;46.58]         713    340  
[46.58;93.16]         69     98  
[93.16;139.74]         8     26  
[139.74;186.32]        6     10  
[186.32;232.90]        8     10  
[232.90;279.48]        4     12  
[465.80;512.38]               4 
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/pivot_table.png"  width="350" /></p>


#### save

```
RVD.save(name, columns=None, mode="view", affect=True)
```
Save the RVD by creating a new relation in the database. <br>
<ul>
	<li> <b>name: </b> &#60;str&#62; <br>
		Name of the new relation.
	<li> <b>columns: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The columns used to build the relation. If it is not a list, all the columns will be considered in the creation.
	<li> <b>mode: </b> &#60;str&#62;, <i>optional</i> <br>
		view (default) | table | temporary table <br>
	<li> <b>affect: </b> &#60;bool&#62;, <i>optional</i> <br>
		Affect the new RVD created thanks to the new input relation. In this case, it will be impossible to undo imputation or filtering. <br>
</ul>

<b>Note</b> 

By saving, the efficiency will be maximal as the requests to the database will contain smaller queries. The input relation of the RVD will become this new relation.<br>

<b>Example</b> <br>

```
titanic.save(name="titanic_temp")

#Output
The RVD was successfully saved.
```

#### scatter

```
RVD.scatter(columns, h=None,max_cardinality=3, cat_priority=None, with_others=True, color=None, marker=["^","o","+","*","h","x","D","1"]*10, max_nb_points=1000)
```
Draw the scatter plot of the considered columns. It is recommended to use the method 'scatter2D' or 'scatter3D' for respectively 2D and 3D scatter Plot (they have exactly the same parameters). This function will try to find the most adapted plot between 2D and 3D <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list of str&#62; <br>
		The two, three or four columns used to draw the scatter plot
	<li> <b>h: </b> &#60;positive float&#62;, <i>optional</i> <br>
		The interval size of the categorical column (third or fourth position in "columns" depending on the case)
	<li> <b>max_cardinality: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum cardinality of the categorical column (third or fourth position in "columns" depending on the case), all the other categories are merged to create the "others" category.
	<li> <b>cat_priority: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The list of the categories took into account during the computation.
	<li> <b>with_others: </b> &#60;bool&#62;, <i>optional</i> <br>
		Include the "others" category.
	<li> <b>color: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The color list for each category.
	<li> <b>marker: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The list of categories markers.
	<li> <b>max_nb_points: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum number of points in the scatter plot. The points are taken randomly from the table.
</ul>

<b>Examples</b> <br>

```
iris.scatter(columns=["PetalLengthCm","SepalLengthCm","Species"])
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/scatter1.png"  width="550" /></p>

```
iris.scatter(columns=["PetalLengthCm","SepalLengthCm","PetalWidthCm"], mode="3D")
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/scatter2.png"  width="550" /></p>


```
iris.scatter(columns=["PetalLengthCm","SepalLengthCm","PetalWidthCm","Species"])
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/scatter3.png"  width="550" /></p>

```
iris.scatter(columns=["PetalLengthCm","SepalWidthCm","PetalWidthCm","Species"], cat_priority=["Iris-setosa"])
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/scatter4.png"  width="550" /></p>

#### scatter_matrix

```
RVD.scatter_matrix(columns=None, color=None)
```
Draw the scatter matrix of the corresponding columns. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list of str&#62; <br>
		The columns used to draw the scatter matrix.
	<li> <b>color: </b> &#60;str&#62;, <i>optional</i> <br>
		The color of the scatter matrix. 
</ul>

<b>Example</b> <br>

```
iris.scatter_matrix()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/scatter_matrix.png"  width="550" /></p>

#### select

```
RVD.select(columns, order_by=None, asc=True, limit=100)
```
Group the aggregations by the corresponding columns. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list of str&#62; <br>
		List of the columns to select.
	<li> <b>order_by: </b> &#60;list of str&#62;, <i>optional</i> <br>
		List of all the columns to order with.
	<li> <b>asc: </b> &#60;bool&#62;, <i>optional</i> <br>
		To order asc.
	<li> <b>limit: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum number of elements to take into account.
</ul>

<b>Returns</b> 

An object named column_matrix containing all the selected information (they will be stored in the data_columns attribute). <br>

<b>Example</b> <br>

```
titanic.select(['pclass','age'], limit=20)

#Output
      pclass     age  
0          1    None  
1          2    None  
2          3    None  
3          2    None  
4          3    None  
5          3    None  
6          3    None  
7          3    None  
8          3    None  
9          3    None  
10         3    None  
11         3    None  
12         1    None  
13         3    None  
14         2    None  
15         3    None  
16         3    None  
17         3    None  
18         3    None  
19         3    None  
...      ...     ... 
count=1309 rows, elapsed_time=0.006971836090087891
```

#### set_colors

```
RVD.set_colors(colors)
```
Replace the current colors used to plot the different charts for the new ones. <br>
<ul>
	<li> <b>colors: </b> &#60;list of str&#62; <br>
		The list of colors.
</ul>

#### set_cursor

```
RVD.set_cursor(cursor)
```
Replace the current cursor for a new one. <br>
<ul>
	<li> <b>cursor: </b> &#60;object&#62; <br>
		The database cursor.
</ul>

#### set_dsn

```
RVD.set_dsn(dsn)
```
Replace the current dsn for a new one. <br>
<ul>
	<li> <b>dsn: </b> &#60;object&#62; <br>
		Vertica DSN.
</ul>

<b>Example</b> <br>

```
titanic.set_dsn("VerticaDSN")
```

#### set_figure_size

```
RVD.set_figure_size(figsize=(7,5))
```
Change the figure size for all the RVD chart. <br>
<ul>
	<li> <b>figsize: </b> &#60;tuple&#62;, <i>optional</i> <br>
		Size of the figures.
</ul>

<b>Example</b> <br>

```
titanic.set_figure_size(figsize=(10,8))
```

#### set_legend_loc

```
RVD.set_legend_loc(bbox_to_anchor=None, ncol=None, loc=None)
```
Change the legend position for all the RVD chart. <br>
<ul>
	<li> <b>bbox_to_anchor: </b> &#60;tuple&#62;, <i>optional</i> <br>
		Position of the legend following "loc".
	<li> <b>ncol: </b> &#60;positive int&#62;, <i>optional</i> <br>
		Number of columns of the legend.
	<li> <b>loc: </b> &#60;str&#62;, <i>optional</i> <br>
		Location of the legend.
</ul>

<b>Example</b> <br>

```
titanic.set_legend_loc(bbox_to_anchor=(0.5,1), ncol=2, loc="upper right")
```

#### set_limit

```
RVD.set_limit(limit=None)
```
Change the RVD limit. <br>
<ul>
	<li> <b>limit: </b> &#60;positive int&#62;, <i>optional</i> <br>
		New RVD limit value.
</ul>

<b>Example</b> <br>

```
titanic.set_limit(limit=100)
```

#### set_offset

```
RVD.set_offset(offset=0)
```
Change the RVD offset. <br>
<ul>
	<li> <b>offset: </b> &#60;positive int&#62;, <i>optional</i> <br>
		New RVD offset value.
</ul>

<b>Example</b> <br>

```
titanic.set_offset(offset=100)
```

#### sql_on_off

```
RVD.sql_on_off(reindent=False)
```
Print all the sql queries used by the RVD in the terminal. If it is already enable, it will turn it off. <br>

<b>Parameters</b> 

<ul>
	<li> <b>reindent:</b> &#60;bool&#62;, <i>optional</i> <br>
		Use sqlparse available in github to indent all the queries.
</ul>

<b>Example</b> <br>

```
titanic.sql_on_off(reindent=True)
titanic.describe()

#Output
--------------------------------------------------------------------------------
select summarize_numcol(age,body,fare,parch,pclass,sibsp,survived) over ()
from
  (select age as age,
          boat as boat,
          body as body,
          cabin as cabin,
          embarked as embarked,
          fare as fare,
          homedest as homedest,
          name as name,
          parch as parch,
          pclass as pclass,
          sex as sex,
          sibsp as sibsp,
          survived as survived,
          ticket as ticket
   from titanic) x
--------------------------------------------------------------------------------
--------------------------------------------------------------------------------
select count(distinct age),
       count(distinct body),
       count(distinct fare),
       count(distinct parch),
       count(distinct pclass),
       count(distinct sibsp),
       count(distinct survived)
from
  (select age as age,
          boat as boat,
          body as body,
          cabin as cabin,
          embarked as embarked,
          fare as fare,
          homedest as homedest,
          name as name,
          parch as parch,
          pclass as pclass,
          sex as sex,
          sibsp as sibsp,
          survived as survived,
          ticket as ticket
   from titanic) x
--------------------------------------------------------------------------------
--More--
```

#### stacked_bar

```
RVD.stacked_bar(columns, method="density", of=None, max_cardinality=[6,6], h=[None,None], color=None, limit_distinct_elements=200)
```
Draw the corresponding 2 variables stacked bar chart. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list of str&#62; <br>
		The two columns used to draw the stacked bar (first will be on the x-axis and the second in the y-axis)
	<li> <b>method: </b> &#60;str&#62;, <i>optional</i> <br>
		count | density | avg | min | max | sum <br>
		count: count is used as aggregation <br>
		density (default): density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed
	<li> <b>of: </b> &#60;str&#62;, <i>optional</i> <br>
		The column used to compute the aggregation. This variable is used only if "method" in {avg | min |max | sum}
	<li> <b>max_cardinality: </b> &#60;list of positive int&#62;, <i>optional</i> <br>
		The maximum cardinality of each column. Under this number the column is automatically considered as categorical.
	<li> <b>h: </b> &#60;list of positive float&#62;, <i>optional</i> <br>
		The interval size of each column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically. If the column is a date, h represents the interval size in seconds.
	<li> <b>color: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The color list for each category	
	<li> <b>limit_distinct_elements: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum number of distinct elements. The other categories will be ignored.
</ul>

<b>Example</b> <br>

```
titanic.stacked_bar(columns=["age","fare"])
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/stacked_bar.png"  width="550" /></p>

#### stacked_hist

```
RVD.stacked_hist(columns, method="density", of=None, max_cardinality=[6,6], h=[None,None], color=None, limit_distinct_elements=200)
```
Draw the corresponding 2 variables stacked histogram. <br>

<b>Parameters</b> 

<ul>
	<li> <b>columns: </b> &#60;list of str&#62; <br>
		The two columns used to draw the stacked hist (first will be on the x-axis and the second in the y-axis)
	<li> <b>method: </b> &#60;str&#62;, <i>optional</i> <br>
		count | density | avg | min | max | sum <br>
		count: count is used as aggregation <br>
		density (default): density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed
	<li> <b>of: </b> &#60;str&#62;, <i>optional</i> <br>
		The column used to compute the aggregation. This variable is used only if "method" in {avg | min |max | sum}
	<li> <b>max_cardinality: </b> &#60;list of positive int&#62;, <i>optional</i> <br>
		The maximum cardinality of each column. Under this number the column is automatically considered as categorical.
	<li> <b>h: </b> &#60;list of positive float&#62;, <i>optional</i> <br>
		The interval size of each column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically. If the column is a date, h represents the interval size in seconds.
	<li> <b>color: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The color list for each category	
	<li> <b>limit_distinct_elements: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum number of distinct elements. The other categories will be ignored.
</ul>

<b>Example</b> <br>

```
titanic.stacked_hist(columns=["fare","survived"])
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/stacked_hist.png"  width="550" /></p>

#### time_on_off

```
RVD.time_on_off()
```
Print all the queries elapsed time used by the RVD in the terminal. If it is already enable, it will turn it off. <br>

<b>Example</b> <br>

```
titanic.time_on_off()
titanic.describe()

#Output
Elapsed Time: 0.013292789459228516
--------------------------------------------------------------------------------
Elapsed Time: 0.04647397994995117
--------------------------------------------------------------------------------
```

#### train_test_split

```
RVD.train_test_split(split=None, test_name=None, train_name=None, columns="*", test_size=0.33, mode="view")
```
Separate the data into two relations using a specific column. <br>

<b>Parameters</b> 

<ul>
	<li> <b>split:</b> &#60;str&#62;, <i>optional</i> <br>
		Name of the column used to split the data. If it doesn't exist a table with one random float column will be created and used to split the data.
	<li> <b>test_name:</b> &#60;str&#62;, <i>optional</i> <br>
		Name of the test set.
	<li> <b>train_name:</b> &#60;str&#62;, <i>optional</i> <br>
		Name of the training set.
	<li> <b>columns:</b> &#60;list of str&#62;, <i>optional</i> <br>
		List of the columns to be used.
	<li> <b>test_size:</b> &#60;float in [0,1]&#62;, <i>optional</i> <br>
		Size of the test set.
	<li> <b>mode: </b> &#60;str&#62;, <i>optional</i> <br>
		view | table | temporary table <br>
		The mode is used to create the new relations.
</ul>

&#9888; <b>If no name is given to test or train, the function will always generate default names (test_(input_relation)_0(test_size) and train_(input_relation)_0(test_size)). If these relations already exist, it will drop them. Besides, if the column "split" does not exist, a new table having only one column of random numbers (between 0 and 1) and the same number of rows than the RVD will be created. If the table already exists (default name = random_vpython_table_(input_relation)), it will use it for computation without creating a new one. This table will be used to separate the data (using a natural join on the row number). Do not delete this column if you are using the view mode !</b>  <br>

<b>Example</b> <br>

```
titanic.train_test_split()

#Output
The random table random_vpython_table_titanic was successfully created
The views test_titanic033 and train_titanic067 were successfully created.

(       age    boat    body    cabin    embarked         fare   \\
 0     None       1    None     None           S     26.00000   \\
 1     None      10    None     E101           Q     12.35000   \\
 2     None      11    None     None           S     33.00000   \\
 3     None      13    None     None           Q      7.72080   \\
 4     None      13    None     None           Q      7.73330   \\
 5     None      13    None     None           Q      7.75000   \\
 6     None      13    None     None           Q      7.78750   \\
 7     None      13    None     None           Q      7.82920   \\
 8     None      13    None     None           Q      7.87920   \\
 9     None      13    None     None           S      8.11250   \\
 10    None      13    None     None           S     56.49580   \\
 11    None      14    None     None           C     30.69580   \\
 12    None      15    None     None           S      7.05000   \\
 13    None      16    None     None           Q      7.73330   \\
 14    None      16    None     None           Q      7.75000   \\
 15    None      16    None     None           Q      7.75000   \\
 16    None      16    None     None           Q      7.87920   \\
 17    None      16    None     None           Q     15.50000   \\
 18    None      16    None     None           Q     15.50000   \\
 19    None      16    None     None           Q     15.50000   \\
 20    None      16    None     None           Q     23.25000   \\
 21    None      16    None     None           Q     23.25000   \\
 22    None      16    None     None           Q     23.25000   \\
 23    None      16    None     None           S     16.10000   \\
 24    None       3    None     C106           S     30.50000   \\
 25    None       4    None     None           C    110.88330   \\
 26    None       5    None     None           C     27.72080   \\
 27    None       5    None     None           S    133.65000   \\
 28    None     5 7    None     C126           S     52.00000   \\
 29    None       6    None      B78           C    146.52080   \\
 ...    ...     ...     ...      ...         ...          ...   \\
 --More--
```

#### undo_all_filters

```
RVD.undo_all_filters()
```
Undo all the filters.

#### undo_filter

```
RVD.undo_filter()
```
Undo the last filter.

#### version

```
RVD.version()
```
Return the Vertica DB version and information about the RVD adaptation for this version. <br>

<b>Example</b> <br>

```
titanic.version()

#Output

############################################################################################################
#  __ __   ___ ____  ______ ____   __  ____      ___ ___ _          ____  __ __ ______ __ __  ___  ____    #
# |  |  | /  _|    \|      |    | /  ]/    |    |   |   | |        |    \|  |  |      |  |  |/   \|    \   #
# |  |  |/  [_|  D  |      ||  | /  /|  o  |    | _   _ | |        |  o  |  |  |      |  |  |     |  _  |  #
# |  |  |    _|    /|_|  |_||  |/  / |     |    |  \_/  | |___     |   _/|  ~  |_|  |_|  _  |  O  |  |  |  #
# |  :  |   [_|    \  |  |  |  /   \_|  _  |    |   |   |     |    |  |  |___, | |  | |  |  |     |  |  |  #
#  \   /|     |  .  \ |  |  |  \     |  |  |    |   |   |     |    |  |  |     | |  | |  |  |     |  |  |  #
#   \_/ |_____|__|\_| |__| |____\____|__|__|    |___|___|_____|    |__|  |____/  |__| |__|__|\___/|__|__|  #
#                                                                                                          #
############################################################################################################
#
# Author: Badr Ouali, Datascientist at Vertica
#
# You are currently using Vertica Analytic Database v9.0.1-0
#
# You have a perfectly adapted version for using RVD and Vertica ML
#
# For more information about the RVD you can use the help() method

(9, 0)

```

## Resilient Vertica Column (RVC)

### RVC attributes

When the RVD is created, it will creates as many RVC as there are columns in the input relation. The RVC has only 3 attributes.
<ul>
	<li> <b>parent</b>: the RVC parent (must be a RVD).
	<li> <b>alias</b>: the alias of the column.
	<li> <b>transformations</b>: list of all the transformations since the beginning with their types and categories.
</ul>

### RVC methods

#### abs

```
RVC.abs()
```
Apply the abs function to the RVC. 

#### acos

```
RVC.acos()
```
Apply the acos function to the RVC. 

#### add

```
RVC.add(x)
```
Add a number to the RVC. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;positive float or int&#62; <br>
		Value to add.
</ul>

#### asin

```
RVC.asin()
```
Apply the asin function to the RVC. 

#### atan

```
RVC.atan()
```
Apply the atan function to the RVC. 

#### bar

```
RVC.bar(method="density", of=None, max_cardinality=6, bins=None, h=None, color=None)
```
Draw the RVC bar. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;str&#62;, <i>optional</i> <br>
		count | density | avg | min | max | sum <br>
		count: count is used as aggregation <br>
		density (default): density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed
	<li> <b>of: </b> &#60;str&#62;, <i>optional</i> <br>
		The column used to compute the aggregation. This variable is used only if "method" in {avg | min |max | sum}
	<li> <b>max_cardinality: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum cardinality of the column. Under this number the column is automatically considered as categorical.
	<li> <b>bins: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The number of the histogram bins.
	<li> <b>h: </b> &#60;positive float&#62;, <i>optional</i> <br>
		The interval size of the column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically. If the column is a date, h represents the interval size in seconds.
	<li> <b>color: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The histogram color.
</ul>

<b>Example</b> <br>

```
titanic["age"].bar()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/bar.png"  width="550" /></p>

#### boxplot

```
RVC.boxplot(by=None, h=None, max_cardinality=8, cat_priority=None)
```
Draw the RVC boxplot. <br>

<b>Parameters</b> 

<ul>
	<li> <b>by: </b> &#60;str&#62;, <i>optional</i> <br>
		The group by column. It is uses to separate the column per categories. 
	<li> <b>max_cardinality: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum cardinality of the column. Under this number the column is automatically considered as categorical.
	<li> <b>h: </b> &#60;positive float&#62;, <i>optional</i> <br>
		The interval size of the column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically.
	<li> <b>cat_priority: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The principal categories to show.
</ul>

<b>Example</b> <br>

```
titanic["age"].boxplot()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/boxplot1.png"  width="400" /></p>

```
titanic["age"].boxplot(by="pclass")
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/boxplot2.png"  width="400" /></p>

#### cardinality

```
RVC.cardinality()
``` 

<b>Returns</b> 

Returns the RVC cardinality.

<b>Example</b> <br>

```
titanic["pclass"].cardinality()

#Output
3
```

#### category

```
RVC.category()
``` 

<b>Returns</b> 

Returns the RVC current category.

<b>Example</b> <br>

```
titanic["pclass"].category()

#Output
int
```

#### convert_to_num

```
RVC.convert_to_num()
``` 
Try to convert a categorical RVC to a numerical one.

#### count

```
RVC.count()
``` 

<b>Returns</b> 

Returns the RVC count (number of non-missing values).

<b>Example</b> <br>

```
titanic["age"].count()

#Output
1046
```

#### cos

```
RVC.cos()
```
Apply the cos function to the RVC. 

#### cosh

```
RVC.cosh()
```
Apply the cosh function to the RVC. 

#### cot

```
RVC.cot()
```
Apply the cot function to the RVC. 

#### date_part

```
RVC.date_part(field="month")
```
Extract the date part from the RVC. <br>

<b>Parameters</b> 

<ul>
	<li> <b>field: </b> &#60;str&#62; <br>
		The field must be in {century | day | decade | doq | dow | doy | epoch | hour | isodow | isoweek | isoyear | microseconds | millenium | milliseconds | minute | month | quarter | second | timezone | timezone_hour | timezone_minute | week | year}
</ul>

<b>Example</b> <br>

```
expedia["date_time"].date_part(field="month")
expedia["date_time"]

#Output
0      1.0
1      1.0
2      1.0
3      1.0
4      1.0
5      1.0
--More--
...    ...
Name: date_time, dtype: int
```

#### decode

```
RVC.decode(categories, values, others=None)
```
Apply the decode function to the RVC. <br>

<b>Parameters</b> 

<ul>
	<li> <b>categories: </b> &#60;list of str&#62; <br>
		The different categories to compare.
	<li> <b>values: </b> &#60;list of str/int/float&#62; <br>
		The new categories values.
	<li> <b>others: </b> &#60;str&#62;, <i>optional</i> <br>
		The value in the other case.
</ul>

<b>Example</b> <br>

```
titanic["name"].regexp_substr(' ([A-Za-z]+)\.')
titanic["name"].decode([" Mr."," Miss."," Mrs."," Ms."," Mlle."," Lady."," Mme."," Sir."," Rev."," Dr."," Col."," Major."," Capt."], ["Mr","Miss","Mrs","Miss","Miss","Mrs","Mrs","Mr","Rev","Dr","Army","Army","Army"], "Rare")
titanic["name"].describe(max_cardinality=8)

#Output
758    Mr
264  Miss
199   Mrs
65   Rare
8     Rev
8      Dr
7    Army
Name: name,dtype: varchar(6)
```

#### degrees

```
RVC.degrees()
```
Apply the degrees function to the RVC. 

#### density

```
RVC.density(a=None, kernel="gaussian", smooth=200, color=None)
```
Draw the RVC density plot. <br>

<b>Parameters</b> 

<ul>
	<li> <b>a: </b> &#60;float&#62;, <i>optional</i> <br>
		The kernel window. If it is not informed, an optimal one is computed.
	<li> <b>kernel: </b> &#60;str&#62;, <i>optional</i> <br>
		gaussian (default) | logistic | sigmoid | silverman <br>
		The Kernel used for the plot.
	<li> <b>smooth: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The number of points used for the smoothing.
	<li> <b>color: </b> &#60;str&#62;, <i>optional</i> <br>
		The density plot color.
</ul>

<b>Example</b> <br>

```
titanic["age"].density()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/density.png"  width="550" /></p>

#### describe

```
RVC.describe(mode="auto", max_cardinality=6)
```
Summarize the RVC with mathematical information. <br>

<b>Parameters</b> 

<ul>
	<li> <b>mode: </b> &#60;str&#62;, <i>optional</i> <br>
		auto | categorical | numerical <br>
		auto (default): This mode is used to detect the correct category. <br>
		numerical: This mode is used to print numerical information if it is possible. <br>
		categorical: This mode is used to only print the categorical variables information (text or <i>cardinality&le; max_cardinality</i>). <br>
		date: This mode is used to only print the date variables information
	<li> <b>max_cardinality: </b> &#60;bool&#62;, <i>optional</i> <br>
		The maximum cardinality of the column. Under this number the column is automatically considered as categorical.
</ul>

<b>Returns</b> 

An object named column_matrix containing all the summarized information (they will be stored in the data_column attribute). <br>

<b>Note</b> 

The mathematical information are different depending on the data type and if they are categorical.

<b>Example</b> <br>

```
titanic["age"].describe()

#Output
count                    1046
mean          29.881137667304
std          14.4134932112713
min                      0.17
25%                      21.0
50%                      28.0
75%                      39.0
max                      80.0
cardinality                98
Name: age,dtype: numeric(6,3)

titanic["pclass"].describe()

#Output
709  3
323  1
277  2
Name: pclass,dtype: int
```

#### distinct

```
RVC.distinct()
``` 

<b>Returns</b> 

Returns the RVC list of distinct elements.

<b>Example</b> <br>

```
titanic["pclass"].distinct()

#Output
[1, 2, 3]
```

#### div

```
RVC.div(x)
```
Div the RVC by a number. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float or int&#62; <br>
		Value to div with.
</ul>

#### donut

```
RVC.donut(method="density", of=None, max_cardinality=6, h=None, colors=['dodgerblue','seagreen','indianred','gold','tan','pink','darksalmon','lightskyblue','lightgreen','palevioletred','coral']*10)
```
Draw the RVC donut chart. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;str&#62;, <i>optional</i> <br>
		count | density | avg | min | max | sum <br>
		count: count is used as aggregation <br>
		density (default): density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed
	<li> <b>of: </b> &#60;str&#62;, <i>optional</i> <br>
		The column used to compute the aggregation. This variable is used only if "method" in {avg | min |max | sum}
	<li> <b>max_cardinality: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum cardinality of the column. Under this number the column is automatically considered as categorical.
	<li> <b>h: </b> &#60;positive float&#62;, <i>optional</i> <br>
		The interval size of the column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically. If the column is a date, h represents the interval size in seconds.
	<li> <b>colors: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The donut chart colors.
</ul>

<b>Example</b> <br>

```
titanic["age"].donut()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/donut.png"  width="550" /></p>

#### drop_column

```
RVC.drop_column()
``` 
Drop the RVC from the RVD.

<b>Example</b> <br>

```
titanic["pclass"].drop_column()

#Output
RVC 'pclass' deleted from the RVD.

titanic["pclass"]

#Output
Error: 'RVD' object has no attribute 'pclass'
```

#### dropna

```
RVC.dropna()
``` 
Drop the RVC missing values.

<b>Example</b> <br>

```
titanic["pclass"].dropna()

#Output
263 elements were dropped
```

#### dtype

```
RVC.dtype()
``` 
Print the RVC data type.

<b>Example</b> <br>

```
titanic["pclass"].dtype()

#Output
col   numeric(6,3)
dtype: object
```

#### duplicate

```
RVC.duplicate(name=None)
```
Duplicate the RVC.<br>

<b>Parameters</b> 

<ul>
	<li> <b>name: </b> &#60;str&#62;, <i>optional</i> <br>
		Duplicate RVC name.
</ul>

<b>Example</b> <br>

```
titanic["age"].duplicate()

#Output
Duplication age4779 added to the RVD.
'age4779'
```

#### enum

```
RVC.enum(h=None)
```
Try to convert the RVC to enum.<br>

<b>Parameters</b> 

<ul>
	<li> <b>h: </b> &#60;positive float&#62;, <i>optional</i> <br>
		The interval size of the column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically. 
</ul>

<b>Example</b> <br>

```
titanic["fare"].enum()
print(titanic["fare"])

#Output
0       [0.00;46.58]
1       [0.00;46.58]
2       [0.00;46.58]
3       [0.00;46.58]
4       [0.00;46.58]
5       [0.00;46.58]
--More--
...              ...
Name: fare, dtype: varchar
```

#### exp

```
RVC.exp()
```
Apply the exp function to the RVC. 

#### fillna

```
RVC.fillna(val=None, method=None, by=[], compute_before=True)
```
Impute the RVC following the corresponding method. <br>

<b>Parameters</b> 

<ul>
	<li> <b>val: </b> &#60;str&#62;, <i>optional</i> <br>
		The value used for the imputation.
	<li> <b>method: </b> &#60;str&#62;, <i>optional</i> <br>
		mean | median | lead | lag <br>
		The method used for the imputation.
	<li> <b>by: </b> &#60;list of str&#62;, <i>optional</i> <br>
		List of the group by columns.
	<li> <b>compute_before: </b> &#60;bool&#62;, <i>optional</i> <br>
		Compute all the needed statistical information before the imputation.
</ul>

<b>Example</b> <br>

```
titanic["age"].fillna(method="avg",by=["pclass","sex"])

#Output
263 elements were filled
```

#### final_transformation

```
RVC.final_transformation()
```
Return the RVC final transformation (if every transformation is applied). 

<b>Example</b> <br>

```
titanic["embarked"].label_encode()
titanic["embarked"].final_transformation()

#Output
decode(embarked,'Q',0,'C',1,'S',2,NULL)
```

#### floor

```
RVC.floor()
```
Apply the floor function to the RVC. 

#### head

```
RVC.head(n=5)
```
Print in the terminal the first RVC rows. <br>

<b>Parameters</b> 

<ul>
	<li> <b>n: </b> &#60;positive int&#62; <br>
		The number of rows to print
</ul>

<b>Example</b> <br>

```
titanic["age"].head()

#Output
0     None
1     None
2     None
3     None
4     None
...    ...
Name: age, dtype: numeric(6,3)
```

#### hist

```
RVC.hist(method="density", of=None, max_cardinality=6, bins=None, h=None, color=None)
```
Draw the RVC histogram. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;str&#62;, <i>optional</i> <br>
		count | density | avg | min | max | sum <br>
		count: count is used as aggregation <br>
		density (default): density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed
	<li> <b>of: </b> &#60;str&#62;, <i>optional</i> <br>
		The column used to compute the aggregation. This variable is used only if "method" in {avg | min |max | sum}
	<li> <b>max_cardinality: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum cardinality of the column. Under this number the column is automatically considered as categorical.
	<li> <b>bins: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The number of the histogram bins.
	<li> <b>h: </b> &#60;positive float&#62;, <i>optional</i> <br>
		The interval size of the column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically. If the column is a date, h represents the interval size in seconds.
	<li> <b>color: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The histogram color.
</ul>

<b>Example</b> <br>

```
titanic["age"].hist()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/hist1D.png"  width="550" /></p>

#### label_encode

```
RVC.label_encode(cat_priority=None, values=None, others=None, order_by="count", force_encoding=False, show=True)
```
Use the label encoding to encode the RVC. <br>

<b>Parameters</b> 

<ul>
	<li> <b>cat_priority: </b> &#60;list of str&#62; <br>
		The different categories to encode.
	<li> <b>values: </b> &#60;list of float/int&#62; <br>
		The new categories values.
	<li> <b>others: </b> &#60;str&#62;, <i>optional</i> <br>
		The value in the other case.
	<li> <b>order_by: </b> &#60;str&#62;, <i>optional</i> <br>
		Order the encoding by count.
	<li> <b>force_encoding: </b> &#60;bool&#62;, <i>optional</i> <br>
		Allow the encoding even for numerical variables.
	<li> <b>show: </b> &#60;bool&#62;, <i>optional</i> <br>
		Print all the label encoding in the terminal.
</ul>

<b>Example</b> <br>

```
titanic["embarked"].label_encode()

#Output
embarked      encoding  
Q                    0  
C                    1  
S                    2 
The label encoding was successfully done.
```

#### log

```
RVC.log()
```
Apply the log function to the RVC. 

#### max

```
RVC.max()
``` 

<b>Returns</b> 

Returns the RVC maximum.

<b>Example</b> <br>

```
titanic["age"].max()

#Output
80.0
```

#### mean

```
RVC.mean()
``` 

<b>Returns</b> 

Returns the RVC average.

<b>Example</b> <br>

```
titanic["age"].mean()

#Output
29.881137667304
```

#### mean_encode

```
RVC.mean_encode(response_column)
``` 

Apply a mean encoding using a specific response column.<br>

<b>Parameters</b> 

<ul>
	<li> <b>response_column: </b> &#60;str&#62; <br>
		the response column (must be a RVC in the main RVD)
</ul>

<b>Example</b> <br>

```
titanic["embarked"].mean_encode("survived")

The mean encoding was successfully done.

titanic["embarked"].describe()
#Output
                       value  
0.332603938730853        914  
0.555555555555556        270  
0.357723577235772        123  
1                          2 
Name: embarked,dtype: int
```

#### median

```
RVC.median()
``` 

<b>Returns</b> 

Returns the RVC median.

<b>Example</b> <br>

```
titanic["age"].median()

#Output
28.0
```

#### min

```
RVC.min()
``` 

<b>Returns</b> 

Returns the RVC minimum.

<b>Example</b> <br>

```
titanic["age"].min()

#Output
0.17
```

#### mod

```
RVC.mod(n)
```
Use the mod function on the RVC. <br>

<b>Parameters</b> 

<ul>
	<li> <b>n: </b> &#60;int&#62; <br>
		Value of the mod.
</ul>

#### mult

```
RVC.mult(x)
```
Mult the RVC by a number. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float or int&#62; <br>
		Value to mult with.
</ul>

#### normalize

```
RVC.normalize(method="zscore", compute_before=True)
```
Normalize the RVC. <br>

<b>Parameters</b> 

<ul>
	<li> <b>compute_before: </b> &#60;bool&#62;, <i>optional</i> <br>
		Compute all the needed statistical information before the normalization.
	<li> <b>method: </b> &#60;str&#62;, <i>optional</i> <br>
		zscore (default) | robust_zscore | minmax <br>
		The method used for the normalization.
</ul>

<b>Example</b> <br>

```
titanic["fare"].normalize()
print(titanic["fare"])

#Output
The RVC 'fare' was successfully normalized.
0       -0.14095183530676586
1        -0.4046757769067325
2       -0.33222414459904936
3      -0.005708788332423966
4         -0.494113935914393
5        -0.4938724304733674
--More--
...                      ...
Name: fare, dtype: numeric(10,5)
```

#### one_hot_encoder

```
RVC.one_hot_encoder()
``` 
Apply a one hot encoder to encode the RVC.

<b>Example</b> <br>

```
titanic["pclass"].one_hot_encoder()

#Output
3 new features: pclass_1, pclass_2, pclass_3

print(titanic["pclass_1"])

#Output
0      1
1      0
2      0
3      0
4      0
5      0
6      0
7      0
8      0
9      0
10     0
11     0
12     1
13     0
14     0
--More--
```

#### outliers

```
RVC.outliers(max_number=10, threshold=3)
```
Detect the RVC outliers using the corresponding threshold. <br>

<b>Parameters</b> 

<ul>
	<li> <b>max_number: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum of detected outliers.
	<li> <b>threshold: </b> &#60;float&#62;, <i>optional</i> <br>
		The outliers threshold
</ul>

<b>Example</b> <br>

```
titanic["fare"].outliers()

#Output
          fare     normalized_fare  
0     512.3292    9.25513999906382  
1     512.3292    9.25513999906382  
2     512.3292    9.25513999906382  
3     512.3292    9.25513999906382  
4        263.0    4.43799132653881  
5        263.0    4.43799132653881  
6        263.0    4.43799132653881  
7        263.0    4.43799132653881  
8        263.0    4.43799132653881  
9        263.0    4.43799132653881  
...        ...                 ...  
Total of 10 outliers detected.
```

#### percentile_cont

```
RVC.percentile_cont(x)
```

<b>Returns</b> 

The corresponding percentile cont. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;float in [0,1]&#62; <br>
		Percentile Cont.
</ul>

<b>Example</b> <br>

```
titanic["age"].percentile_cont(0.25)

#Output
21.0
```


#### pie

```
RVC.pie(method="density", of=None, max_cardinality=6, h=None, colors=['dodgerblue','seagreen','indianred','gold','tan','pink','darksalmon','lightskyblue','lightgreen','palevioletred','coral']*10)
```
Draw the RVC pie chart. <br>

<b>Parameters</b> 

<ul>
	<li> <b>method: </b> &#60;str&#62;, <i>optional</i> <br>
		count | density | avg | min | max | sum <br>
		count: count is used as aggregation <br>
		density (default): density is used as aggregation <br>
		avg | min | max | sum: these aggregations are used only if "of" is informed
	<li> <b>of: </b> &#60;str&#62;, <i>optional</i> <br>
		The column used to compute the aggregation. This variable is used only if "method" in {avg | min |max | sum}
	<li> <b>max_cardinality: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum cardinality of the column. Under this number the column is automatically considered as categorical.
	<li> <b>h: </b> &#60;positive float&#62;, <i>optional</i> <br>
		The interval size of the column. It is used if the column is numerical. In the other case, if h is not informed. The best "h" will be computed automatically. If the column is a date, h represents the interval size in seconds.
	<li> <b>colors: </b> &#60;list of str&#62;, <i>optional</i> <br>
		The pie chart colors.
</ul>

<b>Example</b> <br>

```
titanic["age"].pie()
```

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/pie.png"  width="550" /></p>

#### pow

```
RVC.pow(n)
```
Use the pow function on the RVC. <br>

<b>Parameters</b> 

<ul>
	<li> <b>n: </b> &#60;float&#62; <br>
		Value of the pow.
</ul>

#### radians

```
RVC.radians()
```
Apply the radians function to the RVC. 

#### regexp_substr

```
RVC.regexp_substr(expression)
```
Extract regular expression from each RVC raw. <br>

<b>Parameters</b> 

<ul>
	<li> <b>expression: </b> &#60;str&#62; <br>
		The Regular Expression. 
</ul>

<b>Example</b> <br>

```
titanic["name"].regexp_substr(' ([A-Za-z]+)\.')
titanic["name"].describe()

#Output
757               Mr.
260             Miss.
197              Mrs.
61            Master.
14             Others
8                 Dr.
8                Rev.
cardinality        18
Name: name,dtype: varchar(164)
```

#### rename

```
RVC.rename(new_name)
```
Rename the RVC. <br>

<b>Parameters</b> 

<ul>
	<li> <b>new_name: </b> &#60;str&#62; <br>
		New RVC name. 
</ul>

<b>Example</b> <br>

```
titanic["sex"].rename(new_name="gender")
```

#### round

```
RVC.round(n)
```
Rounds the RVC. <br>

<b>Parameters</b> 

<ul>
	<li> <b>n: </b> &#60;int&#62; <br>
		Value for the round.
</ul>

#### sign

```
RVC.sign()
```
Apply the sign function to the RVC. 

#### sin

```
RVC.sin()
```
Apply the sin function to the RVC. 

#### sinh

```
RVC.sinh()
```
Apply the sinh function to the RVC. 

#### sqrt

```
RVC.sqrt()
```
Apply the sqrt function to the RVC. 

#### std

```
RVC.std()
``` 

<b>Returns</b> 

Returns the RVC standard deviation.

<b>Example</b> <br>

```
titanic["age"].std()

#Output
14.4134932112713
```

#### sub

```
RVC.sub(x)
```
Sub a number to the RVC. <br>

<b>Parameters</b> 

<ul>
	<li> <b>x: </b> &#60;positive float or int&#62; <br>
		Value to sub.
</ul>

#### tan

```
RVC.tan()
```
Apply the tan function to the RVC. 

#### tanh

```
RVC.tanh()
```
Apply the tanh function to the RVC. 

#### undo_impute

```
RVC.undo_impute()
```
Undo the last imputation. 

#### value_counts

```
RVC.value_counts(max_cardinality=6)
```
Summarize the RVC categories using the count aggregation. <br>

<b>Parameters</b> 

<ul>
	<li> <b>max_cardinality: </b> &#60;bool&#62;, <i>optional</i> <br>
		The maximum cardinality of the column. Under this number the column is automatically considered as categorical.
</ul>

<b>Returns</b> 

An object named column_matrix containing all the summarized information (they will be stored in the data_column attribute). <br>

<b>Example</b> <br>

```
titanic["pclass"].value_counts()

#Output
709  3
323  1
277  2
Name: pclass,dtype: int
```


## Functions

### drop_table

```
drop_table(input_relation, cursor)
```

Drop the corresponding input relation. <br>

<b>Parameters</b> 

<ul>
	<li> <b>input_relation:</b> &#60;str&#62; <br>
		Name of the input relation (table or temporary table).
	<li> <b>cursor:</b> &#60;object&#62; <br>
		Database cursor.
</ul>

&#9888; <b>Be sure before dropping a table, this action is irreversible !</b>  <br>

<b>Example</b> <br>

```
drop_table("titanic",cur)

#Output
The table titanic was successfully dropped.
```

### drop_view

```
drop_view(view_name, cursor)
```

Drop the corresponding view. <br>

<b>Parameters</b> 

<ul>
	<li> <b>view_name:</b> &#60;str&#62; <br>
		Name of the view.
	<li> <b>cursor:</b> &#60;object&#62; <br>
		Database cursor.
</ul>

&#9888; <b>Be sure before dropping a view, this action is irreversible !</b>  <br>

<b>Example</b> <br>

```
drop_view("titanic_temp",cur)

#Output
The view titanic_temp was successfully dropped.
```

### read_csv

```
read_csv(path, cursor, local=True, input_relation=None, delimiter=',', columns=None, types=None, null='',enclosed_by='"',escape='<br>',skip=1, temporary=False, skip_all=False, split=False, split_name='vpython_split')
```

Read a CSV file and create an input relation automatically or manually. <br>

<b>Parameters</b> 

<ul>
	<li> <b>path:</b> &#60;str&#62; <br>
		Path to the file in the Vertica server.
	<li> <b>cursor:</b> &#60;object&#62; <br>
		Database cursor.
	<li> <b>local:</b> &#60;bool&#62; <br>
		To use a local path instead of the node path.
	<li> <b>input_relation:</b> &#60;str&#62;, <i>optional</i> <br>
		Name of the new input relation.
	<li> <b>delimiter:</b> &#60;str&#62;, <i>optional</i> <br>
		Delimiter used to parse the file.
	<li> <b>columns:</b> &#60;list of str&#62;, <i>optional</i> <br>
		List of the different columns ("types" and "columns" must have the same size).
	<li> <b>types:</b> &#60;list of str&#62;, <i>optional</i> <br>
		List of the different types ("types" and "columns" must have the same size).
	<li> <b>null:</b> &#60;str&#62;, <i>optional</i> <br>
		How the null elements are encoded.
	<li> <b>enclosed_by:</b> &#60;str&#62;, <i>optional</i> <br>
		How the text elements are enclosed.
	<li> <b>escape:</b> &#60;str&#62;, <i>optional</i> <br>
		How the escape is encoded.
	<li> <b>skip:</b> &#60;positive int&#62;, <i>optional</i> <br>
		Number of elements to skip.
	<li> <b>temporary:</b> &#60;bool&#62;, <i>optional</i> <br>
		Create a temporary table instead of a table.
	<li> <b>skip_all:</b> &#60;bool&#62;, <i>optional</i> <br>
		To skip the types changements.
	<li> <b>split:</b> &#60;bool&#62;, <i>optional</i> <br>
		Add a split column to the table (random numbers between 0 and 1).
	<li> <b>split_name:</b> &#60;str&#62;, <i>optional</i> <br>
		Name of the split column.
</ul>

<b>Returns</b> 

The RVD of the new table.  <br>

<b>Example</b> <br>

```
titanic=read_csv('titanic.csv',cur)

#Output
The parser guess the following columns and types:
age: Numeric(6,3)
boat: Integer
body: Integer
cabin: Varchar(30)
embarked: Varchar(20)
fare: Numeric(10,5)
home.dest: Varchar(100)
name: Varchar(164)
parch: Integer
pclass: Integer
sex: Varchar(20)
sibsp: Integer
survived: Integer
ticket: Varchar(36)
Illegal characters in the columns names will be erased.
Is any type wrong?
If one of the types is not correct, it will be considered as Varchar(100).
0 - There is one type that I want to modify.
1 - I wish to continue.
2 - I wish to see the columns and their types again.
#Input=1
/!\ Warning: Type of boat was changed to Varchar(100)
The table titanic has been successfully created.
```

### run_query

This function can return the output of select statement in 3 ways



```
run_query(query, cursor, limit=1000,pandas_rtn=False,table_name=None)
```
Return a query result (only for a select statement). <br>

<b>Parameters</b> 

<ul>
	<li> <b>query: </b> &#60;str&#62; <br>
		The sql query.
	<li> <b>cursor: </b> &#60;object&#62; <br>
		The database cursor.
	<li> <b>limit: </b> &#60;positive int&#62;, <i>optional</i> <br>
		The maximum number of element to return.
	<li> <b>pandas_rtn: </b> &#60;boolean&#62; <br>
		Set this parameter true to return a pandas dataframe
	<li> <b>table_name: </b> &#60;str&#62; <br>
		This option returns a RVD if the table_name parameter value is set 
</ul>

<b>Returns</b> 

1. An object named column_matrix containing the query result (the information will be stored in the data_columns attribute).
2. Convert the select query output to pandas and return a pandas dataframe object if pandas_rtn parameter is set true
3. Convert the select query output to RVD if the table_name parameter is passed.  <br>

<b>Example</b> <br>

```
from vertica_ml_python import run_query

run_query("select survived, pclass, sex, count(*) from titanic group by sex, pclass, survived;", cur)

#Output

      survived    pclass       sex    count  
0            0         1      male      118  
1            1         1      male       61  
2            1         2    female       94  
3            0         2    female       12  
4            1         2      male       25  
5            0         2      male      146  
6            0         3    female      110  
7            1         3    female      106  
8            0         3      male      418  
9            1         3      male       75  
10           1         1    female      139  
11           0         1    female        5 
count=12 rows, elapsed_time=0.0224916934967041

pd_dataframe=run_query("select survived, pclass, sex, count(*) from titanic group by sex, pclass, survived;", cur,1000,True)

survived_rvd=run_query("select survived, pclass, sex, count(*) from titanic group by sex, pclass, survived;", cur,1000,False,"Survived_List")


```