- [Limitations](#limitations)
- [Time to load the data](#time-to-load-the-data)
- [Object Size](#object-size)
- [Time to execute some queries](#time-to-execute-some-queries)

All the results of this section are obtained using a single node machine (to have a real comparaison) with 128Gb of memory.

## Limitations

### vertica-ml-python

<b>vertica-ml-python</b> has no limitation as it uses Vertica to compute all the aggregations it needs. If we want to increase the speed, we can increase the number of nodes or do query tuning by building the appropriate projections.

### pandas + scikit

<b>pandas</b> and <b>scikit</b> have real limitations. They both need to load data in memory and we can not increase it indefinitely.

## Time to load the data

### vertica-ml-python

If the data is inside a Vertica database, no operation is needed. In the other cases, we need to transfer the data to Vertica. As we are trying to solve the main 'Big Data' issues, the purpose of this library is to avoid moving the data and to bring the logic to the data (not the opposite). It is highly recommended to already have the data in Vertica (even if the time to create the table is still lower than the one to create the <b>pandas.Dataframe</b>).

### pandas + scikit

The data must be loaded in memory. It can take a lot of time depending on where the data is. To give a first idea, you can see the following result.

```python
# Using 35M of rows (the whole dataset) - Less than 4Gb
start_time = time.time()
expedia_df = pandas.read_sql("SELECT * FROM expedia_train", conn)
print(time.time() - start_time)

# Output
1135.22843092306093

# Using 10M of rows - Less than 1Gb
start_time = time.time()
expedia_df = pandas.read_sql("SELECT * FROM expedia_train LIMIT 10000000", conn)
print(time.time() - start_time)

# Output
281.51524472236633

# Using 1M of rows - Less than 100Mb
start_time = time.time()
expedia_df = pandas.read_sql("SELECT * FROM expedia_train LIMIT 1000000",conn)
print(time.time() - start_time)

# Output
42.53745484352112
```

We can notice the complexity of in-memory processing when reaching Big Data. Besides, the limitation is the power of the single-node machine you are using.

## Object Size

### vertica-ml-python

The size of a vDataframe will never exceed some kilo bytes.
```python
print(expedia.memory_usage())

# Output
5566
```

### pandas

The size of a <b>pandas.Dataframe</b> will be proportional to the dataset volume.
```python
print(sys.getsizeof(expedia_df))

# Output
10846031144
```

More than a GB of memory is used. We can imagine the impact in our personal machine. If the user wants to use <b>pandas.Dataframe</b> on very huge dataset, he needs a very powerful machine. Knowing that it is hard to have today a personal machine exceeding 32GB of RAM, the limitation is obvious. These in-memory libraries can only process small datasets (less than 10GB) which is not nowadays 'Big Data' (we can consider the 'Big Data' border as 1TB).

## Time to execute some queries

### vertica-ml-python

Let's start with <b>vertica-ml-python</b>:

```python
# Using 35M of rows (the whole dataset)
#
# describe
#
start_time = time.time()
expedia.describe()
print(time.time() - start_time)

# Output
94.45896601676941

#
# categorical hist
#
start_time = time.time()
expedia["is_mobile"].hist()
print(time.time() - start_time)

# Output
0.480072021484375

# Using 10M of rows
#
# describe
#
start_time=time.time()
expedia.describe()
print(time.time() - start_time)

# Output
28.198142528533936

#
# categorical hist
#
start_time = time.time()
expedia["is_mobile"].hist()
print(time.time() - start_time)

# Output
0.4742517471313477

# Using 1M of rows
#
# describe
#
start_time = time.time()
expedia.describe()
print(time.time() - start_time)

# Output
2.8560750484466553

#
# categorical hist
#
start_time = time.time()
expedia["is_mobile"].hist()
print(time.time() - start_time)

# Output
0.3278229236602783
```

### pandas

And now <b>pandas</b>:

```python
# Using 35M of rows (the whole dataset)
#
# describe
#
start_time = time.time()
expedia_df.describe()
print(time.time() - start_time)

# Output
75.72856092453003

#
# categorical hist
#
start_time = time.time()
expedia_df["is_mobile"].hist()
print(time.time() - start_time)

# Output
3.210484266281128

# Using 10M of rows
#
# describe
#
start_time = time.time()
expedia_df.describe()
print(time.time() - start_time)

# Output
20.789332389831543

#
# categorical hist
#
start_time = time.time()
expedia_df["is_mobile"].hist()
print(time.time() - start_time)

# Output
0.36867237091064453

# Using 1M of rows
#
# describe
#
start_time = time.time()
expedia_df.describe()
print(time.time() - start_time)

# Output
1.2540433406829834

#
# categorical hist
#
start_time = time.time()
expedia_df["is_mobile"].hist()
print(time.time() - start_time)

# Output
0.08945250511169434
```

## Conclusion

At the end, we have more or less the same execution time with a little advantage to <b>pandas</b> for some functions. However, do not forget that <b>pandas</b> is in-memory processing. At the end, <b>vertica-ml-python</b> is more robust and offers more possibilities by processing the data directly where they live. Besides some functions to prepare the data will be time consuming using <b>pandas</b> whereas it will be very fast for <b>vertica-ml-python</b> as only the grammar of the different transformations is kept in memory. If the projections are correctly made, we could reduce drastically the processing time. We can also reduce the processing time by increasing the number of nodes. <b>vertica-ml-python</b> uses the Python flexibility and Vertica Scalability to help any Python user to follow the entire Data Science cycle without moving the data.

<br> 

<p align="center"><img src="https://github.com/vertica/Vertica-ML-Python/blob/master/img/logo2.png" width="400" /></p>
