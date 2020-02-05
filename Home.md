# **Spark performance Testing**

Spark itself is a fast, distributed processing engine. As per the official documentation, Spark is 100x faster compared to traditional Map-Reduce processing. Another motivation of using Spark is the ease of use. You work with Apache Spark using any of your favorite programming language such as Scala, Java, Python, R, etc.
 
I will benchmark spark in several scenarios for the spark to perform. I will create a source table and target table. Source table is partitioned by date and hour. The target table is partitioned only by date.

