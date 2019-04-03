### # Welcome to the **Spark-Tuning-withColumnRenamed** wiki!

**Python Spark application performance tuning POC - withColumnRenamed**

We have a Spark application to ingest different files from various source systems. These files are stored in HDFS in ORC format and on top of it we create an external Hive table.

Before creating Hive table we are converting all column names to lower case to avoid any ambiguity and naming conflicts with other source systems. 

The logic which we used to perform this lower case conversion was:

_**for col_name in inputDF.columns:**_
    _**inputDF = inputDF.withColumnRenamed(col_name, col_name.lower())**_

The above logic worked fine when we had source files with 10 to 20 columns. 

Later, we received another set of source files with 1600 to 2000 columns. When we tried to ingest these files, it drastically reduced the application performance. It consumed significant cluster resources because of the accumulating chain of DAG operations.

Upon analyzing the execution logs it was determined that the above logic for lower case conversion was the significant contributor for the depreciated performance. 

**Existing Logic Execution Stats (in HH:MM:SS.MS):-**
* Time taken for test run using sample file with 100 columns is 00:00:04.181.
* Time taken for test run using sample file with 2000 columns is 04:49:09.033.

### Solution:-
To resolve this issue I have modified the conversion logic as mentioned below.

1. First convert all column names to lower case.
2. Call toDF API by passing lower case column names to create a new Dataframe with correct names.

inputDF = inputDF.toDF(*[column.lower() for column in inputDF.columns])

**New Logic Execution Stats (in HH:MM:SS.MS):-**
* Time taken for test run using sample file with 100 columns is 00:00:00.091.
* Time taken for test run using sample file with 2000 columns is 00:00:00.419.

The above change has significantly improved application performance and reduced execution time. 

**Key takeaway:-**
* In order to rename/convert a small number of columns in a Dataframe use withColumnRenamed functionality. 
* In order to rename/convert many or all columns in a Dataframe use toDF API.