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





## Homework2

## Homework3

## Homework4

## Homework5

## Homework6

## Homework7