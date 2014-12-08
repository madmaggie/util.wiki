# Example

`@Component
`class SimpleApp @Autowired() (@Value("${fileFolder}") @field var myTextFile: String) {`

  `//(@BeanProperty var myTextFile: String) {`

  `def initContext(): SparkContext = {`
    `val conf = new SparkConf().setMaster("local").setAppName("My App")`
    `new SparkContext(conf)`
  `}`

  `def scalaDemoReturnMap(): Array[(Int, Long)] = {`
    `val sc = initContext()`
    `val logData = sc.textFile(myTextFile, 2).cache()`
    `val numAs = logData.filter(line => line.contains("a")).count()`
    `val numBs = logData.filter(line => line.contains("b")).count()`

    `sc.parallelize(List[Long](numAs, numBs)).collect().map(line => (1, line))`
  `}`

  `def  scalaDemoReturnRDD() : RDD[Long] = {`
    `val sc = initContext()`
    `val logData = sc.textFile(myTextFile, 2).cache()`
    `val numAs = logData.filter(line => line.contains("a")).count()`
    `val numBs = logData.filter(line => line.contains("b")).count()`

    `sc.parallelize(List(numAs, numBs))`
  `}`

  `def  scalaDemoReturnTrait() : Returnable = {`
    `val testReturn : Returnable = new CustomReturnType`
    `testReturn`
  `}`
`}`

Java
@Autowired
    private static SimpleApp app;

//  private static com.util.SimpleApp app = new com.util.SimpleApp("C:\\UBS\\Dev\\Tools\\Spark\\README.md");

 public static void getScalaMap() {
        List mapFromScala = Arrays.asList(app.scalaDemoReturnMap());
        System.out.println("Number of letter A: " + mapFromScala.get(0));
        System.out.println("Number of letter B: " + mapFromScala.get(1));
    }

    public static void getScalaRDD() {
        JavaRDD<Object> rddFromScala = app.scalaDemoReturnRDD().toJavaRDD();
        System.out.println("Entire RDD: " + rddFromScala);
    }

 `<pluginRepositories>`
        `<pluginRepository>`
            `<id>scala-tools.org</id>`
            `<name>Scala-tools Repository</name>`
            `<url>http://scala-tools.org/repo-releases</url>`
        `</pluginRepository>`
    `</pluginRepositories>`
    `<dependencies>`
        `<dependency>`
            `<groupId>org.scala-lang</groupId>`
            `<artifactId>scala-library</artifactId>`
            `<version>2.10.4</version>`
        `</dependency>`
        `<dependency>`
            `<groupId>org.scalatest</groupId>`
            `<artifactId>scalatest_2.9.1</artifactId>`
            `<version>1.6.1</version>`
            `<scope>test</scope>`
        `</dependency>`
        `<dependency>`
            `<groupId>junit</groupId>`
            `<artifactId>junit</artifactId>`
            `<version>4.10</version>`
            `<scope>test</scope>`
        `</dependency>`
        `<dependency>`
            `<groupId>org.eclipse.jetty</groupId>`
            `<artifactId>jetty-servlet</artifactId>`
            `<version>8.1.14.v20131031</version>`
        `</dependency>`
        `<dependency>`
            `<groupId>org.apache.spark</groupId>`
            `<artifactId>spark-core_2.10</artifactId>`
            `<version>1.1.0</version>`
        `</dependency>`
    `</dependencies>`


    `<build>`
        `<sourceDirectory>src/main/scala</sourceDirectory>`
        `<testSourceDirectory>src/test/scala</testSourceDirectory>`
        `<plugins>`
            `<plugin>`
                `<groupId>org.scala-tools</groupId>`
                `<artifactId>maven-scala-plugin</artifactId>`
                `<version>2.15.2</version>`
                `<executions>`
                    `<execution>`
                        `<goals>`
                            `<goal>compile</goal>`
                            `<goal>testCompile</goal>`
                        `</goals>`
                    `</execution>`
                `</executions>`
                `<configuration>`
                    `<scalaVersion>2.10.4</scalaVersion>`
                `</configuration>`
            `</plugin>`
        `</plugins>`
    `</build>`


# Links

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


### Questions
- How to handle the data inside an RDD?
		-> structure of an RDD
		-> Nu stiu sa ajung la datele din RDD-ul de Java, RDD-ul avand sigur date
	- What are lambda expressions?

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