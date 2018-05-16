<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/vpython.png"  width="250" /></p>
<i>"Science knows no country, because knowledge belongs to humanity, and is the torch which illuminates the world."</i>
<br>
<b>Louis Pasteur</b>

# [[Prerequires]]

## Python Version

<b>vertica-ml-python</b> works with Python2 and Python3 and it will try to be adapted for both if it is possible.

## Standard Libraries

<b>vertica-ml-python</b> library is only using the standard <b>Python</b> libraries such as <b>pyodbc</b>, <b>matplotlib</b>, <b>time</b>, <b>shutil</b> (only for Python3) and <b>numpy</b>. If one is missing, you can use the following command in your terminal to install it:
``` 
root@ubuntu:~$ pip install pyodbc
```
Other libraries can be used as <b>anytree</b> for tree visualization or <b>sqlparse</b> for SQL indentation but they are <i>optional</i>.

## Installation

<b>vertica-ml-python</b> doesn't really need installation. <br>
To import easily the <b>vertica-ml-python</b> library from anywhere in your computer just copy paste the ENTIRE <b>vertica_ml_python</b> folder in the <b>site-package</b> folder of the Python framework. In the MAC environment, you can find it in: <br> <b>/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/site-packages</b> <br>

Another way is to call the library from where it is located. <br>

You can then import each library element using a simple syntax.
```
# to import the RVD
from vertica_ml_python import RVD
# to import the logistic regression
from vertica_ml_python import logistic_reg
```

Everything is well detailed in the following documentation.

## Connection to the Database

This step is useless if <b>pyodbc</b> is already installed and you have a DSN in your machine. With this configuration, you do not need to manually create a cursor. It is possible to create a RVD using directly the DSN.

### ODBC

To connect to the database, the user can use an ODBC connection to the <b>Vertica</b> database. <b>pyodbc</b> provides a cursor that will point to the database. It will be used by the <b>vertica-ml-python</b> to create all its objects.
```
import pyodbc

# Connection using all the DSN information
driver="/Library/Vertica/ODBC/lib/libverticaodbc.dylib"
server="10.211.55.14"
database="testdb"
port="5433"
uid="dbadmin"
pwd="XxX"
dsn=("DRIVER={};SERVER={};DATABASE={};PORT={};UID={};PWD={};").format(
				driver,server,database,port,uid,pwd)
cur=pyodbc.connect(dsn).cursor()

# Connection using directly the DSN
dsn=("DSN=VerticaDSN")
cur=pyodbc.connect(dsn).cursor()
```

### JDBC

The user can also use a JDBC connection to the <b>Vertica</b> database. For example, <b>jaydebeapi</b> provides the cursor used by <b>vertica-ml-python</b>.
```
import jaydebeapi

uid="dbadmin"
pwd="XxX"
driver="/Library/Vertica/JDBC/vertica-jdbc-9.0.1-0.jar" #Path to JDBC Driver
url='jdbc:vertica://10.211.55.14:5433/'
name='com.vertica.jdbc.Driver'
cur=jaydebeapi.connect(name,[url,uid,pwd],driver).cursor()
```

# Jupyter

Jupyter offers a really beautiful interface to use vertica-ml-python. If you want to see how to do fast and easy analytics and ML, feel free to install and use Jupyter.

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/images/jupyter.png"  width="850" /></p>

Besides a lot of notebooks will be available in order to understand the library.

# Comparison between vertica-ml-python and pandas+scikit

All the results of this section are obtained using a single node machine (to have a real comparaison) with 128Gb of memory. As pandas is highly distributed, the comparison using this machine is really fare and significant.

## Limitations

### vertica-ml-python

vertica-ml-python has no limitation as it uses Vertica to compute all the aggregation it needs. If we want to increase the speed, we can increase the number of nodes or their memory.

### pandas+scikit

pandas has real limitation. It loads data in memory and we can not increase it indefinitely.

## Time to load the data

### vertica-ml-python

If the data is inside a Vertica database, no operation is needed. In the other case, we need to transfer the data to Vertica. It is highly recommended to already have the data inside Vertica even if the time to create the table is still largely lower than the time to create the pandas.Dataframe.

### pandas+scikit

The data must be loaded in memory. It can take a lot of time depending on where the data is. To give a first idea, you can see the following result.

```
# Connector Creation
import pandas
import time
conn=pyodbc.connect(dsn)

# Using 35M of rows (the whole dataset)
start_time=time.time()
expedia_df=pandas.read_sql("select * from expedia_train",conn)
print(time.time()-start_time)

# Output
1135.22843092306093

# Using 10M of rows
start_time=time.time()
expedia_df=pandas.read_sql("select * from expedia_train limit 10000000",conn)
print(time.time()-start_time)

# Output
281.51524472236633

# Using 1M of rows
start_time=time.time()
expedia_df=pandas.read_sql("select * from expedia_train limit 1000000",conn)
print(time.time()-start_time)

# Output
42.53745484352112
```


## Object Size

### vertica-ml-python

The size of a RVD will never exceed some bytes.
```
import sys
print(sys.getsizeof(expedia_rvd))

# Output
56
```

### pandas+scikit

The size of a pandas.Dataframe can become really big.
```
print(sys.getsizeof(expedia_df))

# Output
10846031144
```

More than a GB of memory is used... We can imagine the impact in our personal machine. If the user wants to use pandas on very huge dataset, he needs a machine with a lot of memories. Knowing that it is hard to have today a personal machine exceeding 32GB of RAM, the limitation is obvious to small datasets (less than 10GB) and we can not call it big data (we can consider the big data border as 1TB).

## Time to execute some queries

### vertica-ml-python

Let's see what it gives for vertica-ml-python.

```
# Using 35M of rows (the whole dataset)
#
# describe
#
start_time=time.time()
expedia_rvd.describe()
print(time.time()-start_time)

# Output
94.45896601676941

#
# categorical hist
#
start_time=time.time()
expedia_rvd["is_mobile"].hist()
print(time.time()-start_time)

# Output
0.480072021484375

# Using 10M of rows
#
# describe
#
start_time=time.time()
expedia_rvd.describe()
print(time.time()-start_time)

# Output
28.198142528533936

#
# categorical hist
#
start_time=time.time()
expedia_rvd["is_mobile"].hist()
print(time.time()-start_time)

# Output
0.4742517471313477

# Using 1M of rows
#
# describe
#
start_time=time.time()
expedia_rvd.describe()
print(time.time()-start_time)

# Output
2.8560750484466553

#
# categorical hist
#
start_time=time.time()
expedia_rvd["is_mobile"].hist()
print(time.time()-start_time)

# Output
0.3278229236602783
```

### pandas+scikit

And now for pandas.

```
# Using 35M of rows (the whole dataset)
#
# describe
#
start_time=time.time()
expedia_df.describe()
print(time.time()-start_time)

# Output
75.72856092453003

#
# categorical hist
#
start_time=time.time()
expedia_df["is_mobile"].hist()
print(time.time()-start_time)

# Output
3.210484266281128

# Using 10M of rows
#
# describe
#
start_time=time.time()
expedia_df.describe()
print(time.time()-start_time)

# Output
20.789332389831543

#
# categorical hist
#
start_time=time.time()
expedia_df["is_mobile"].hist()
print(time.time()-start_time)

# Output
0.36867237091064453

# Using 1M of rows
#
# describe
#
start_time=time.time()
expedia_df.describe()
print(time.time()-start_time)

# Output
1.2540433406829834

#
# categorical hist
#
start_time=time.time()
expedia_df["is_mobile"].hist()
print(time.time()-start_time)

# Output
0.08945250511169434
```

## Conclusion

At the end, we have more or less the same execution time with a little advantage to scikit-learn for some functions but do not forget that when the data is inside memory some computation can be faster if the system is highly parallelized. Besides, the loading time can increase considerably if the dataset is bigger (in this example, vertica-ml-python is using an ODBC connection which can add some additional time depending on the case). At the end, vertica-ml-python is more robust and offers more possibilities (without speaking about data exploration where vertica-ml-python is only using standard libraries and offers much more possibilities). Besides some functions to prepare the data will take a lot of time using pandas whereas it will take no time for vertica-ml-python as only the grammar of the transformation is kept in memory. If the projections are correctly made and if we use many nodes, we can use really huge dataset very fast using vertica-ml-python and the power of Vertica.

# vertica_ml_python.rvd

## Warning

&#9888; <b>Before creating a RVD be sure that the names of your table/view columns do not contain illegal characters such as space ' ', dot '.', comma ','... Be sure to have the required libraries installed and check your Vertica version. You can have information about what you can do using the <i>RVD.version()</i> method.</b>

## Resilient Vertica Dataset (RVD)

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

### initialization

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

### attributes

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

### methods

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

### attributes

When the RVD is created, it will creates as many RVC as there are columns in the input relation. The RVC has only 3 attributes.
<ul>
	<li> <b>parent</b>: the RVC parent (must be a RVD).
	<li> <b>alias</b>: the alias of the column.
	<li> <b>transformations</b>: list of all the transformations since the beginning with their types and categories.
</ul>

### methods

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

```
run_query(query, cursor, limit=1000)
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
</ul>

<b>Returns</b> 

An object named column_matrix containing the query result (the information will be stored in the data_columns attribute).  <br>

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
```

# vertica_ml_python.vml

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
Load the ML model. <br>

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
??? (title=Mr)
?   ??? 0 (probability=0.869301)
??? (title!=Mr)
    ??? (title=Mrs)
    ?   ??? 1 (probability=0.825)
    ??? (title!=Mrs)
        ??? (pclass<2.0625)
        ?   ??? 1 (probability=0.852941)
        ??? (pclass>=2.0625)
            ??? 0 (probability=0.630952)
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

### Cross Validation (cross_validate)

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

### Kmeans (kmeans)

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

### Linear Regression (linear_reg)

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

### Logistic Regression (logistic_reg)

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

### Naive Bayes (naive_bayes)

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

### Random Forest Classifier (rf_classifier)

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

### Random Forest Regressor (rf_regressor)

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

### SVM Classifier (svm_classifier)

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

### SVM Regressor (svm_regressor)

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