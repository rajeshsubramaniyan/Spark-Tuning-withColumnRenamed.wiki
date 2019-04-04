**Performance tuning POC to compare withColumnRenamed and toDF API to rename Dataframe columns**

This POC is to identify efficient way to rename Dataframe columns in Spark application. 

**Use withColumnRenamed to rename each column in a Dataframe:**

_**for col_name in inputDF.columns:**_
    _**inputDF = inputDF.withColumnRenamed(col_name, col_name.lower())**_

The above logic works well if we have only few columns in a dataframe. 

I used same logic to convert a Dataframe with 2000 columns. It drastically reduced the application performance and consumed significant resources because of the accumulating chain of DAG operations.

**withColumnRenamed Logic Execution Stats (in HH:MM:SS.MS):-**
* Time taken for test run using sample file with 100 columns is 00:00:04.181.
* Time taken for test run using sample file with 2000 columns is 04:49:09.033.

**Use toDF API to rename all columns in a Dataframe:**

I have modified the conversion logic as mentioned below.

1. First convert all column names to lower case.
2. Call toDF API by passing lower case column names to create a new Dataframe with correct names.

_**inputDF = inputDF.toDF(*[column.lower() for column in inputDF.columns])**_

**toDF Logic Execution Stats (in HH:MM:SS.MS):-**
* Time taken for test run using sample file with 100 columns is 00:00:00.091.
* Time taken for test run using sample file with 2000 columns is 00:00:00.419.

The above change has significantly improved application performance and reduced execution time. 

**Conclusion:-**
* In order to rename/convert a small number of columns in a Dataframe use withColumnRenamed functionality. 
* In order to rename/convert many or all columns in a Dataframe use toDF API.