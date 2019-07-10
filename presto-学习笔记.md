### WHAT IS PRESTO?
Presto is an open source distributed SQL query engine for running interactive analytic queries against data sources of all sizes ranging from gigabytes to petabytes.

### Presto has a few basic requirements:
Linux or Mac OS X
Java 8, 64-bit
Python 2.4+

### The following file formats are supported: Text, SequenceFile, RCFile, ORC and Parquet.

### 命令行运行presto:
./presto --server localhost:8080 --catalog hive --schema default

### maven  pom文件：
<dependency>
    <groupId>com.facebook.presto</groupId>
    <artifactId>presto-jdbc</artifactId>
    <version>0.221</version>
</dependency>

### Connecting
The following JDBC URL formats are supported:

jdbc:presto://host:port
jdbc:presto://host:port/catalog
jdbc:presto://host:port/catalog/schema

