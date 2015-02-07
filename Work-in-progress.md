`@throws(classOf[IOException])`
  `def convertToHydraFormat(mergedMap: RawDataEntity): String = {`
    `val sb: StringBuilder = new StringBuilder`
    `val lineEnd: String = "\r\n"`
    `val fieldSeparator: String = "\t"`

    `// Header`
    `sb.append("Subbook")`
    `for(key <- mergedMap.asJava.keySet()) {`
      `sb.append(fieldSeparator, key.toString)`
    `}`

    `var position : Int = sb.lastIndexOf("RK")`
    `sb.replace(position, position + "RK".length(), "SomethingElse")`

    `sb.append(lineEnd)`

    `// Fields`
    `sb.append("EQY")`
    `for(value <- mergedMap.asJava.values()) {`
      `sb.append(fieldSeparator, value.toString)`
    `}`
`sb.append(lineEnd)`
    `sb.toString()`
  `}`

`@throws(classOf[IOException])`
  `def readDataFromInstrumentAndPosition: java.util.Map[String, Object] = {`
    `val fileContents = FileUtils.readFileToString(new File("src/test/resources/c_d/FileName.txt"))`
    `val instrumentMap: RawDataEntity = jsonUtil.jsonToMap(fileContents).asScala().as`
    `val positionMap: java.util.Map[String, Object] = jsonUtil.jsonToMap(FileUtils.readFileToString(new File("src/test/resources/cd/fileOtherName.txt")))`
    `val mergedMap: java.util.Map[String, Object] = new java.util.HashMap[String, Object]`
    `mergedMap.putAll(instrumentMap)`
    `mergedMap.putAll(positionMap)`
    `mergedMap`
  `}`
`}`

` type RawDataEntity = Map[String, Object]`



 `convertToCSVFormat(readDataFromInstrumentAndPosition)`