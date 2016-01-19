https://www.gitbook.com/book/databricks/databricks-spark-knowledge-base/details

handleDuplicatedPositions(linguaFeed, broadcastVariablesContainer, dataLines, headerLine)
protected def getDuplicatePositionsSourceData(broadcastVariablesContainer: Broadcast[BroadcastVariablesContainer],
                                                dataLines: RDD[String],
                                                headerLine: String) =
    getDataFrameDuplicates(dataLines, headerLine, HydraAggregationForEOB)


  protected def handleDuplicatedPositions(linguaFeed: LinguaFeed, broadcastVariablesContainer: Broadcast[BroadcastVariablesContainer],
                                dataLines: RDD[String], headerLine: String): Unit = {

    val duplicatedPositionsRawData = getDuplicatePositionsSourceData(broadcastVariablesContainer, dataLines, headerLine)

    val duplicatedPositions = transformDuplicatedPositions(linguaFeed, broadcastVariablesContainer, duplicatedPositionsRawData)

    val errorFileWritter: ReportWritter[ReportOutputData] = DefaultLinguaFileWriter
    ReportOutputData(LinguaFileType.ERROR_FILE_TYPE, duplicatedPositions)
    val reportOutputData = List(ReportOutputData(LinguaFileType.ERROR_FILE_TYPE, duplicatedPositions))
    errorFileWritter.writeFileContent(linguaFeed, reportOutputData, broadcastVariablesContainer)
  }

private def aggregateLines(lines: Seq[HydraLine]): Seq[Seq[String]] = {
    if (lines.length == 1) {
      Seq(lines.head.line)
    } else {
      val multiNameType = getMultiNameType(lines)
      getSyntethicRow(lines, multiNameType)
    }
  }

  // Duplicate line = 2 Positions with the same key have 2 different values for Products column
  private def isDuplicateLine(lines: Seq[HydraLine]): Boolean = {

    if (lines.size == 1 ) {
      false
    } else {
      if (keyFields.contains(HydraColumn.Products)) {
        false
      } else {
        val products: mutable.HashSet[String] = mutable.HashSet()
        lines.foreach {
          line =>
            products.add(line.line(line.hydraFileHeaderMap.getOrElse(HydraColumn.Products, -1)))
        }
        if (lines.size > 1 && products.toList.distinct.length == 1) {
          true
        } else {
          false
        }
      }
    }
  }


private def getGroupingKey(line: HydraLine): String = {
    val key = new StringBuilder
    keyFields.foreach { field =>
      key.append(line.getValueWithValidation(field))
    }
    key.toString()
  }


 private def getHydraLines(dataLines: RDD[String], schemaAttributes: Seq[String]): RDD[HydraLine] = {
    val hydraFileHeaderMap = schemaAttributes.filter(t => HydraColumn.hasValue(t))
      .map(t => (HydraColumn.withName(t), schemaAttributes.indexOf(t))).toMap
    dataLines.zipWithIndex().map(line => new HydraLine(mutable.IndexedSeq(line._1.split(FileUtils.FIELD_SEPARATOR):_*),
      hydraFileHeaderMap, line._2))
  }


 def aggregateData(dataLines: RDD[String], headerLine: String): (RDD[Seq[String]], RDD[Seq[String]], Seq[String]) = {
    val schemaAttributes = getSchemaAttributes(headerLine)
    val hydraLines = getHydraLines(dataLines, schemaAttributes)
    val groupedLinesMap = if (keyFields.isEmpty) {
      hydraLines.map(x => Iterable(x))
    } else {
      hydraLines.map(x => (getGroupingKey(x), x)).groupByKey().values
    }

    val aggregatedData = groupedLinesMap.flatMap(
      lines => if (!isDuplicateLine(lines.toSeq)) {
        aggregateLines(lines.toSeq)
      } else {
        Seq()
      }
    )
    val duplicatedData = groupedLinesMap.flatMap(
      lines => if (isDuplicateLine(lines.toSeq)) {
        aggregateLines(lines.toSeq)
      } else {
        Seq()
      }
    )
    (aggregatedData, duplicatedData, schemaAttributes)
  }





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
http://spark.apache.org/docs/latest/cluster-overview.html


https://spark.apache.org/docs/1.2.1/spark-standalone.html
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