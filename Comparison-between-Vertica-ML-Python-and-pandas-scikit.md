- [Limitations](#limitations)
- [Time to load the data](#time-to-load-the-data)
- [Object Size](#object-size)
- [Time to execute some queries](#time-to-execute-some-queries)

All the results of this section are obtained using a single node machine (to have a real comparison) with 128Gb of memory. As pandas is highly distributed, the comparison using this machine is really fare and significant.

## Limitations

### Vertica-ML-Python

Vertica-ML-Python has no limitation as it uses Vertica to compute all the aggregation it needs. If we want to increase the speed, we can increase the number of nodes or their memory.

### pandas+scikit

pandas has real limitation. It loads data in memory and we can not increase it indefinitely.

## Time to load the data

### Vertica-ML-Python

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

### Vertica-ML-Python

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

### Vertica-ML-Python

Let's see what it gives for Vertica-ML-Python.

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

At the end, we have more or less the same execution time with a little advantage to scikit-learn for some functions but do not forget that when the data is inside memory some computation can be faster if the system is highly parallelized. Besides, the loading time can increase considerably if the dataset is bigger (in this example, Vertica-ML-Python is using an ODBC connection which can add some additional time depending on the case). At the end, Vertica-ML-Python is more robust and offers more possibilities (without speaking about data exploration where Vertica-ML-Python is only using standard libraries and offers much more possibilities). Besides some functions to prepare the data will take a lot of time using pandas whereas it will take no time for Vertica-ML-Python as only the grammar of the transformation is kept in memory. If the projections are correctly made and if we use many nodes, we can use really huge dataset very fast using Vertica-ML-Python and the power of Vertica.
