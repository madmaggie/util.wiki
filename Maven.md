
Build dependecies
mvn clean instal (-DSkipTests=true)

Import 

mvn idea: idea

[Q] Ce face comanda mvn clean install?
		Ce inseamna ca se creaza o noua distributie?
			- se executa goal-ul de mvn si se impacheteaza distributia intr-un jar
### Packaging
From project root folder
* mvn clean compile
* mvn clean test
* mvn clean install package -DskipTests[=true]

> Now the jar file should be generated in the target folder
- explorer & cmd must not point to target, otherwise it will not clean it

From target folder
* java -jar jarName.jar [-x params]

Check logs
> Logs are also found in target folder

### Manual add to pom file

Jar cannot be imported through maven (local jar)
  - adding it to libray through ide is not enough:

mvn install:install-file -Dfile=<path-to-file> -DgroupId=<group-id> -DartifactId=<artifact-id> -Dversion=<version> -Dpackaging=<packaging>

### Links
http://maven.apache.org/guides/mini/guide-3rd-party-jars-local.html