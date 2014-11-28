# Example
`object SimpleApp {`
  `def main(args: Array[String]) {`

    `val conf = new SparkConf().setMaster("local").setAppName("My App")`
    `val sc = new SparkContext(conf)`

    `val myTextFile = "C:\\UBS\\Dev\\Tools\\Spark\\README.md"`
    `val logData = sc.textFile(myTextFile, 2).cache()`

    `val numAs = logData.filter(line => line.contains("a")).count()`
    `val numBs = logData.filter(line => line.contains("b")).count()`

    `println("Lines with a: %s, Lines with b: %s".format(numAs, numBs))`
  `}`
`}`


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