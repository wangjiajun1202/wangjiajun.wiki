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

Create a table           
Scala                 
val data = spark.range(0, 5)
data.write.format("delta").save("/tmp/delta-table")

Update the table data           
val data = spark.range(5, 10)              
data.write.format("delta").mode("overwrite").save("/tmp/delta-table")

Read data       
Scala                  
val df = spark.read.format("delta").load("/tmp/delta-table")      
df.show()             
You should see only the values 5-9 you have added because you overwrote the previous data.

Read older versions of data using Time Travel              
val df = spark.read.format("delta").option("versionAsOf", 0).load("/tmp/delta-table")            
df.show()
You should see the first set of data, from before you overwrote it!         

Write a stream of data to a table           
ou can also write to a Delta Lake table using Structured Streaming,By default, streams run in append mode, which adds new records to the table:                   
val streamingDf = spark.readStream.format("rate").load()
val stream = streamingDf.select($"value" as "id").writeStream.format("delta").option("checkpointLocation", "/tmp/checkpoint").start("/tmp/delta-table")

Read a stream of changes from a table             
While the stream is writing to the Delta Lake table, you can also read from that table as streaming source. For example, you can start another streaming query that prints all the changes made to the Delta Lake table.

val stream2 = spark.readStream.format("delta").load("/tmp/delta-table").writeStream.format("console").start()
