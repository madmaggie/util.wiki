[M] Scala compiler server error
	- Idea settings
		-> Languages - Scala compile server
	
	- Prj level settings
		-> set JVM
		
[M] Checkstyle & Scalastyle setup
	- Idea settings
		-> Other settings - Checkstyle xml
		
	- Git settings
		Copy the file bd-devtools\checkstyle\pre-commit to the .git\hooks folder from the batch distribution project

		From the command line setup git variables using the following commands (Pay attention at the files separator, all of them should be UNIX style.) :
		git config --add checkstyle.jar <-location of jar-> (eg: git config --add checkstyle.jar should point to bd-devtools/checkstyle-5.7-all.jar)
		git config --add checkstyle.checkfile <-location of checkfile-> (should point to bd-devtools/checkstyle/BatchCheckstyle.xml)
			
[M] src/main/scala/com/ubs/ged/risk/stdout/hydra/generator/decompSlides/Helper.java
	src/main/scala/com/ubs/ged/risk/stdout/hydra/generator/decompSlides/final.txt
	src/main/scala/com/ubs/ged/risk/stdout/hydra/generator/decompSlides/initial.txt	


	16:19:30.555 t-getter-0 org.apache.spark.Logging$class       WARN  - Lost task 0.0 in stage 7874.0 (TID 6442, localhost): java.lang.IndexOutOfBoundsException: 1
		at scala.collection.immutable.Vector.checkRangeConvert(Vector.scala:132)
		at scala.collection.immutable.Vector.apply(Vector.scala:122)
		at com.ubs.ged.risk.stdout.hydra.HydraLine.getValueWithValidation(HydraLine.scala:25)
		at com.ubs.ged.risk.stdout.hydra.aggregator.HydraAggregation$$anonfun$com$ubs$ged$risk$stdout$hydra$aggregator$HydraAggregation$$getGroupingKey$1.apply(HydraAggregation.scala:58)








## Customize

Project Settings - Code Style - Wrapping and Braces - Keep when reformatting 
			-> Line breaks 
			-> wrap if long pt linii lungi

### Debug
Double dot

 •Exception watch

 •Field has a certain value 

### Shortcuts
- Shift + F6: Refactoring

- ALT + F7 : Find usages

- CTRL + ALT + L: Formatting

- CTRL + /: Comment

- CTRL + click on method / class => goes to where method / class is defined

- CTRL + Shift + insert => smart paste

- CTRL + Shift + Alt + T  => Refactor

- CTRL + Shift + Alt + down arrow  => Move selected

- CTRL + w  => smart select

- sout + tab => System.out.println();

### Plugins

- Checkstyle

    Set config xml from global settings
    Set colour of Checkstyle errors from global settings/editor

- Findbugs