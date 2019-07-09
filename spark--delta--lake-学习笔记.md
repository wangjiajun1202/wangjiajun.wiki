按照文档介绍，Delta Lake 是需要 Spark 2.4.2 或以上版本的

输入命令 bin/spark-shell --packages io.delta:delta-core_2.12:0.1.0 就可以启动加载了 Delta Lake 的 spark shell 

目前，spark最新版本2.4.3,所以如果spark版本不够需要自行升级版本。

If you want to build a project using Delta Lake binaries from Maven Central Repository, you can use the following Maven coordinates.
Delta Lake is cross compiled with Scala versions 2.11 and 2.12;
<dependency>
  <groupId>io.delta</groupId>
  <artifactId>delta-core_2.11</artifactId>
  <version>0.2.0</version>
</dependency>

### Create a table           
Scala                 
val data = spark.range(0, 5)
data.write.format("delta").save("/tmp/delta-table")

### Update the table data           
val data = spark.range(5, 10)              
data.write.format("delta").mode("overwrite").save("/tmp/delta-table")

### Read data       
Scala                  
val df = spark.read.format("delta").load("/tmp/delta-table")      
df.show()             
You should see only the values 5-9 you have added because you overwrote the previous data.

### Read older versions of data using Time Travel              
val df = spark.read.format("delta").option("versionAsOf", 0).load("/tmp/delta-table")            
df.show()
You should see the first set of data, from before you overwrote it!         

### Write a stream of data to a table           
ou can also write to a Delta Lake table using Structured Streaming,By default, streams run in append mode, which adds new records to the table:                   
val streamingDf = spark.readStream.format("rate").load()
val stream = streamingDf.select($"value" as "id").writeStream.format("delta").option("checkpointLocation", "/tmp/checkpoint").start("/tmp/delta-table")

### Read a stream of changes from a table             
While the stream is writing to the Delta Lake table, you can also read from that table as streaming source. For example, you can start another streaming query that prints all the changes made to the Delta Lake table.

val stream2 = spark.readStream.format("delta").load("/tmp/delta-table").writeStream.format("console").start()



##  针对元数据的操作：
### Add columns:   
   write or writeStream have .option("mergeSchema", "true")
The added columns are appended to the end of the struct they are present in. Case is preserved when appending a new column.

### Replace table schema   
  df.write.option("overwriteSchema", "true")
采用覆盖模式写入（overwrite）不能覆盖元数据，若想覆盖元数据需加入以上参数。
By default, overwriting the data in a table does not overwrite the schema. When overwriting a table using mode("overwrite") without replaceWhere, you may still want to override the schema of the data being written. You can choose to replace the schema and partitioning of the table by setting:

### NullType columns  
Columns that are NullType are dropped from the DataFrame when writing into Delta (because Parquet doesn’t support NullType), but are still stored in the schema. When a different data type is received for that column, Delta Lake merges the schema to the new data type. If we receive a NullType for an existing column, we will keep the old schema, and drop the new column during the write.
 NullType in streaming is not supported. Since you must set schemas when using streaming this should be very rare. NullType is also not accepted for complex types such as ArrayType and MapType.

Configuration for HDFS
### 读取hadoop分布式文件系统,需制定参数：
spark.delta.logStore.class=org.apache.spark.sql.delta.storage.HDFSLogStore
例如： sparkconf.set("spark.delta.logStore.class","org.apache.spark.sql.delta.storage.HDFSLogStore")
      或者在提交命令行指定 --conf spark.delta.logStore.class=org.apache.spark.sql.delta.storage.HDFSLogStore










