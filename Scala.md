## Homework1

### Pascal’s Triangle

`@Component
class PascalTriangle {

  def pascal(r: Integer, c: Integer) : Integer = {
    if ((r == 0) || (r == c))  return 1
    if (c == 0) return 1

    pascal((r-1), (c-1)) + pascal(r, (c-1))
  }
}`

`@Test
    public void testPascalTriangle() {
        assertEquals(1, triangle.pascal(0, 2).intValue());
        assertEquals(2, triangle.pascal(1, 2).intValue());
        assertEquals(3, triangle.pascal(1, 3).intValue());
        assertEquals(4, triangle.pascal(1, 4).intValue());
        assertEquals(6, triangle.pascal(2, 4).intValue());
    }`

### Parentheses Balancing
`@Component
class Balance {

  def countApperances (input : List[Char]) : Boolean = {
    def checkChar(inputList: List[Char], count : Integer, charToSearch : Character): Integer = {
      var changeCount = count

      if (inputList.isEmpty == true)  return changeCount

      if (inputList.head == charToSearch)
        changeCount = changeCount + 1
      checkChar(inputList.tail, changeCount, charToSearch)
    }

    if ( checkChar(input, 0, '(') == checkChar(input, 0, ')')) return true
    false
  }


  def checkClosingBracket(input: List[Char], count : Integer): Integer = {
    if (input.isEmpty == true)  return count

    if (input.head == ')')
      balance(input.tail, count + 1)

    checkClosingBracket(input.tail, count + 1)
  }


  def balance (input : List[Char], count : Integer) : Boolean = {
    var newCount : Integer = count

    if (input.isEmpty == true) {
      if (count % 2 != 0) return false
      return true
    }

    if (input.head == '(')
      newCount = checkClosingBracket(input.tail, count + 1)


    if (newCount % 2 != 0) return false
    balance(input.tail, newCount)
  }


  def callBalance (list : String) = {
    balance(list.toList, 0)
  }
}`

`@Test
    assertEquals(true, parenthesis.callBalance("a((b))"));
//        assertEquals(false, parenthesis.callBalance("a(b()"));
//        assertEquals(false, parenthesis.callBalance("ab())"));
    }`



### Counting Change

## Homework2

## Homework3

## Homework4

## Homework5

## Homework6

## Homework7