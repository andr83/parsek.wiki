# Sinks

## TextFile Sink

Save RDD as a text file, using serialization to convert PValue to string line. Use [RDD.saveAsTextFile](https://spark.apache.org/docs/latest/api/scala/index.html#org.apache.spark.rdd.RDD) method.

Configuration key | Default | Description
------------------|---------|-------------
**path**          |    -    | Path to store result.
**serializer**    |    -    | Serializer config. See [SerDe](https://github.com/andr83/parsek/wiki/SerDe) documentation for more details.
codec             |    -    | Compression codec. Can be "bzip2", "default", "deflate", "gzip", "lz4" or "snappy"
