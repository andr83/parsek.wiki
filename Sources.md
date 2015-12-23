# Sources

## TextFile Source

Read a text file from HDFS, a local file system, or any Hadoop-supported file system URI. Use [SparkContext.textFile](https://spark.apache.org/docs/latest/api/scala/index.html#org.apache.spark.SparkContext) method.

Configuration key | Default | Description
------------------|---------|-------------
path              |    -    | List of paths to read. Path can be a file or directory. 
filters*          |defaultHadoopFilter| List of path filters. 


* Path filter is a simple function defined as `type PathFilter = Path => Boolean`. Available filter types you can find [here](https://github.com/andr83/parsek/blob/master/spark/src/main/scala/com/github/andr83/parsek/spark/PathFilter.scala).
