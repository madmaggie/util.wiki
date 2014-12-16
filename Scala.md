## Homework1

### Pascal’s Triangle

`@Component
class PascalTriangle {

  def addColumn(c: Integer) : Integer = {
    if (c == 0) return 1
    else c + addColumn(c-1)
  }

  def addRow(r: Integer) : Integer = {
    if (r == 0) return 1
    if (r == 1) return 1
    else r + addRow(r-1)
  }

  def pascal(c: Integer, r: Integer) : Integer = {
    addColumn(c-1) * addRow(r-1)
  }
}`

`@Test
    public void testPascalTriangle() {
        assertEquals(1, triangle.pascal(0, 2).intValue());
        assertEquals(2, triangle.pascal(1, 1).intValue());
        assertEquals(3, triangle.pascal(1, 3).intValue());
    }`

### Parentheses Balancing
`class Balance {

  var endIndex : Integer = 0;

  def checkClosingBracket(input: List[Char], index : Integer): Integer = {
    if (input.isEmpty == false) {
      var reversedList: List[Char] = input.reverse

      var temp1: Char = reversedList.drop(index).head
      if (reversedList.drop(index).head != ')')
        checkClosingBracket(reversedList.tail.reverse, index + 1)
    }
    return index
  }

  def balance (input : List[Char]) : Boolean = {

    if (input.isEmpty)  return true

    if (input.head == '(')
      endIndex = checkClosingBracket(input, endIndex)

    else
      if (input.head == ')') return false

    balance(input.tail)
  }

  def callBalance (list : String) = {
    balance(list.toList)
  }
}`

`@Test
    public void testBalance() {
     //   assertEquals(false, parenthesis.callBalance("a(b))"));
        assertEquals(true, parenthesis.callBalance("a((b))"));
    }`



### Counting Change

## Homework2

## Homework3

## Homework4

## Homework5

## Homework6

## Homework7