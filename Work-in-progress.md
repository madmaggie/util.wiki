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

    `var position : Int = sb.lastIndexOf("RISKCLASS")`
    `sb.replace(position, position + "RISKCLASS".length(), "RiskClass")`

    `position = sb.lastIndexOf("FIRM")`
    `sb.replace(position, position + "FIRM".length(), "Firm")`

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
    `val fileContents = FileUtils.readFileToString(new File("src/test/resources/cache_data/INSTRUMENT_HEADER_guid_APAC_289672079_value.txt"))`
    `val instrumentMap: RawDataEntity = jsonUtil.jsonToMap(fileContents).asScala().as`
    `val positionMap: java.util.Map[String, Object] = jsonUtil.jsonToMap(FileUtils.readFileToString(new File("src/test/resources/cache_data/POSITION_GUID_[APAC_289672079]_value.txt")))`
    `val mergedMap: java.util.Map[String, Object] = new java.util.HashMap[String, Object]`
    `mergedMap.putAll(instrumentMap)`
    `mergedMap.putAll(positionMap)`
    `mergedMap`
  `}`
`}`

` type RawDataEntity = Map[String, Object]`



 `convertToCSVFormat(readDataFromInstrumentAndPosition)`