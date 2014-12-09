## Manual add to pom file

Jar cannot be imported through maven (local jar)
  - adding it to libray through ide is not enough:

mvn install:install-file -Dfile=<path-to-file> -DgroupId=<group-id> -DartifactId=<artifact-id> -Dversion=<version> -Dpackaging=<packaging>




# Links
http://maven.apache.org/guides/mini/guide-3rd-party-jars-local.html