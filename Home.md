# Implementation Status
## Works and tested
All functions are implemented and tested.
- [DataFrameReader](http://spark.apache.org/docs/2.3.0/api/python/pyspark.sql.html#pyspark.sql.DataFrameReader)
- [DataFrameWriter](http://spark.apache.org/docs/2.3.0/api/python/pyspark.sql.html#pyspark.sql.DataFrameWriter)

## Works but not fully tested
Functions may or may not be explicitly implemented but can work.
- DataFrame
- SQLContext
- SparkContext

## Doesn't work
- Selecting a column via `col()`
- Streaming
- mlib