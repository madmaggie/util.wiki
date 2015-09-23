
### 2DO

if (lines.length > 1) {
    lines.foreach(line => println(line.line.mkString("\t")))
    println()
  }




### Named Paramethers
http://docs.scala-lang.org/tutorials/tour/named-parameters.html
http://docs.scala-lang.org/tutorials/tour/default-parameter-values.html

### Immutable list optimisation
sequence.map {
      tuple => {
        val marketData: MarketData = tuple._2
        fundsDetailsList += getFundsDetails(marketData, linguaContext.geLinguaConstantsMap)
      }
    }
    val fundList = sequence.map{tuple => val marketData: MarketData = tuple._2
      getFundsDetails(marketData, linguaContext.geLinguaConstantsMap)}


### ???
1) sth.map (x => (getPost(x), x))

2) x => line = p._2.apply(line1, headerPosMap(p._1))

3) val marketDataRVO: CodeListRVO = codeList.getAllValues


          val listOfNames = marketDataRVO.getFieldNames


          var myMap: Map[String, String]  =  Map() //Map()
          listOfNames.foreach{
            name =>
              myMap.add(name -> name.toLowerCase)
          } 


//          val myMap = listOfNames.map(name  => (name, name.toLowerCase))

          val keyName = coderefMapping.get(codeListName).get._1.toLowerCase()
          val valueName = coderefMapping.get(codeListName).get._2.toLowerCase()

          var keys : List[String] = List()
          var values : List[String] = List()

          if (listOfNames.contains(keyName) && listOfNames.contains(valueName) ) {
            val index = listOfNames.indexOf(keyName)
            keys.++(listOfNames.get(index))
            values.++(marketDataRVO.getFieldValues(myMap.getOrElse(keyName, "")))
          }

          //val values: List[String] = marketDataRVO.getFieldValues(valueName).toList

          val dataMap = getDataMap(dataContainer, codeListName)
          keys.zip(values).toMap.foreach(mapEntry => dataMap += mapEntry)
          processedCodeListNames += codeListName
        }

4) What is lazy evaluation?

### Hierarchy
http://www.scala-lang.org/old/sites/default/files/images/classhierarchy.img_assist_custom.png

### Strings

val paramFamilyType = lookUpMethod(id.split('|').head, "lookUpKey", lookUpMap)
val join_strings = ("First" :: second :: Nil).filter{_.nonEmpty}.mkString("_")


### [List] - adding

val generatedList = new mutable.TreeSet[Map[String, String]]()(new CompareByColumn("ubsIndicativeTypeId"))
    linguaData.linguaObjects.foreach(obj => generatedList += obj.getFieldsAndValuesMap.toMap)

rootElement.listOfObjects.foreach(obj => generatedList += obj.getSomeMap().toMap)


### [List] - traversal
`collection.foreach {`

   `element =>`

	`val tupleObtained = getSomething(element)`
        
	`if (tuple._2.isEmpty)`


### [Tuples]
`final val doSth = (input:RDD[SomeObjType], myType: String) => {`
   `input.map(entity => SomeClass.someMethod(entity, myType))`
    `//map.flatMap(l => l.split(LINE_SEPARATOR))`
`}`

### Sorting & converting
`def listMapToString(mapList: mutable.MutableList[Map[String, String]]): String = {`
      `val sb: StringBuilder = new StringBuilder`
      `val lineEnd: String = "\r\n"`

      `for (map: Map[String, String] <- mapList) {`
        `map.toList.sortWith(_._1 < _._1)`
        `for (tuple <- map.toList) {`
          `sb.append(tuple _1)`
          `sb.append(tuple _2)`
          `sb.append(lineEnd)`
        `}`
        `sb.append(lineEnd)`
      `}`
      `sb.toString()`
    `}`


## Homework1

### Parentheses Balancing
`def countApperances (input : List[Char]) : Boolean = {
    def countChar(inputList: List[Char], count : Integer, charToSearch : Character): Integer = {
      var changeCount = count

      if (inputList.isEmpty == true)  return changeCount

      if (inputList.head == charToSearch)
        changeCount = changeCount + 1
      countChar(inputList.tail, changeCount, charToSearch)
    }

    def factorial(n : Integer): Integer = {
      if (n == 1) return 1
      n * factorial (n-1)
    }

    val countOpenBracket = countChar(input, 0, '(')
    var binomCoef : Integer = factorial(2 * countOpenBracket) / factorial(countOpenBracket + 1) * factorial(countOpenBracket)

    false
  }

  def balance(myString: List[Char]): Boolean = {
    @tailrec def balanced(myString: List[Char], open: Int): Boolean =
      myString match {
        case      Nil => open == 0
        case '(' :: tail => balanced(tail, open + 1)
        case ')' :: tail => open > 0 && balanced(tail, open - 1)
        case   _ :: tail => balanced(tail, open)
      }
    balanced(myString, 0)
  }

  def balanceNew(chars: List[Char]): Boolean = {
    def balanceExtra(chars: List[Char], countOpen: Int): Boolean = {
      if (chars.isEmpty) return  (countOpen == 0)

      if (chars.head == "(")
        balanceExtra(chars.tail, countOpen + 1)

      if (chars.head == ")")
          // if (countOpen > 0)
          // stg, dar nu am dr => ignore
          balanceExtra(chars.tail, countOpen - 1) && (countOpen > 0)

      balanceExtra(chars.tail, countOpen)
    }
    balanceExtra(chars, 0)
  }

  def callBalance (list : String) = {
    balanceNew(list.toList)
  }`

`@Test
    assertEquals(true, parenthesis.callBalance("a((b))"));
//        assertEquals(false, parenthesis.callBalance("a(b()"));
//        assertEquals(false, parenthesis.callBalance("ab())"));
    }`



### Counting Change
`@Component`
`class CoinChange {`

  `def countChange(money: Int, coins: List[Int]): Int = {`

    `if(money == 0)`
      `1`

    `else if(money > 0 && !coins.isEmpty)`
      `countChange(money - coins.head, coins) + countChange(money, coins.tail)`

    `else`
      `0`
  `}`

  `def testCountChange () : Integer = {`
    `return countChange(15, List(1, 6, 7) )`
  `}`
`}`

`System.out.println(coins.testCountChange());`





## Links
- Functional Thinking (Neal Ford)

- http://docs.scala-lang.org/tutorials/tour/abstract-types.html

- Scala for Machine Learning

- Programming in Scala