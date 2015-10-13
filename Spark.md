### Reading
	Map Reduce
		Map Reduce is a software framework:
			- allwos writing of programs that can process 
				-> massive amonunts of unstrucutred data
				-> in parallel
				-> across distributed processors
	
	RDD
		An RDD in Spark is a distributed collection of objects.
			- Each RDD is split on mutiple partitions that can be computed on different nodes of the cluster.
			- They can contain any type of objects.
		
		RDD Creation
			1) loading an external dataset
			2) distributing a collection of objects in their driver program
	
	Traits
		They are similar to Java Interfaces, only Scala allows trats to be partially implemented.
		Used to define object types by specifing the signature of the supported methods.


### Example

//(@BeanProperty var myTextFile: String) {` 

//  private static com.util.SimpleApp app = new com.util.SimpleApp("C:\\UBS\\Dev\\Tools\\Spark\\README.md");

# Links
https://spark.apache.org/docs/1.2.1/spark-standalone.html
http://blog.cloudera.com/blog/2014/05/apache-spark-resource-management-and-yarn-app-models/
http://spark.apache.org/docs/latest/cluster-overview.html
http://spark.apache.org/docs/latest/submitting-applications.html
http://stackoverflow.com/questions/24696777/what-is-the-relationship-between-workers-worker-instances-and-executors
http://stackoverflow.com/questions/29906686/failed-to-bind-to-spark-master-using-a-remote-cluster-with-two-workers

http://www.apache.org/dist/spark/spark-1.3.0/

https://spark.apache.org/docs/latest/api/scala/index.html#org.apache.spark.mllib.tree.configuration.FeatureType$

https://spark.apache.org/docs/latest/sql-programming-guide.html

http://www.academy-cube.com/become-a-big-data-specialist-with-academy-cube/?gclid=CNjrttqxqsUCFcISwwod0aEAKQ

http://siliconangle.com/blog/2014/06/30/4-use-cases-for-spark-transforming-large-scale-data-analysis-bigdatasv/

http://www.hackandpaint.net/2014/06/spark-streaming-hello-world-in-intellij.html

https://whatiscomingtomyhead.wordpress.com/2011/10/31/scala-maven-pom-example/
http://stackoverflow.com/questions/13123714/scala-spring-value-in-constructor-body
http://chariotsolutions.com/blog/post/converting-java-spring-to-scala/
https://www.safaribooksonline.com/library/view/learning-spark/9781449359034/ch04.html
http://comments.gmane.org/gmane.comp.lang.scala.spark.user/229
http://stackoverflow.com/questions/26351382/how-to-convert-scala-rdd-to-map
http://refcardz.dzone.com/refcardz/apache-spark
	
http://nexus.burn.ubs.net/nexus/#view-repositories
http://repo.spring.io/libs-milestone/org/springframework/scala/spring-scala/1.0.0.M2/
