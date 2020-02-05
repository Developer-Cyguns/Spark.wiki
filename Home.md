# **Spark performance Testing**

Spark itself is a fast, distributed processing engine. As per the official documentation, Spark is 100x faster compared to traditional Map-Reduce processing. Another motivation of using Spark is the ease of use. You work with Apache Spark using any of your favorite programming language such as Scala, Java, Python, R, etc.
 
I will benchmark spark in several scenarios for the spark to perform. I will create a source table and target table. Source table is partitioned by date and hour. The target table is partitioned only by date.

## Scenario - 1
### Dataset used: 57M	

In this scenario I will run the spark-submit with the default properties. I will create a python script which will contain the process of removing duplicates and moving data from source table to target table. I submitted the query using the command. 

`spark-submit  spark_test.py`

Spark engine created **24 tasks** for reading and processing the data and **200 tasks** for writing the data into the target table. Totally spark took **6m 32s**.

