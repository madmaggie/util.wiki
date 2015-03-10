### Questions

1) The Data Access Object Pattern is best suited when...

    the data clients have to be shielded from the underlying database. yes
    the persistent data storage may have to be changed later. yes
    the data model keeps changing frequently due to feature addition. NO!

2) Given: Question_Strings 

What will the following code snippet print when run using the command line arguments: \s[\d]*\s   "12 3abc ab23"  (There are only single spaces in the second argument)

3) Given: Question 

Given that test1.txt exists but test2.txt does not exist, what will happen when the above program is compiled and run?

4) Given: Question_Override

    Line 2 correctly overloads the method at line 1. NO!
    The program will not compile yes

5) Given: Question_JDBC_Methods    

What statement should be added to the above code so that the update is committed to the database?

    stmt.commit(); NO!
    No code is necessary.


### Code

`public class Question {`

    `public static void copy(String records1, String records2) throws IOException {`
        `try (`
             `InputStream is = new FileInputStream(records1);`
             `OutputStream os = new FileOutputStream(records2)`
        `) {`
          `byte[] buffer = new byte[1024];`
          `int bytesRead = 0;`
          `while ((bytesRead = is.read(buffer)) != -1) {`
            `os.write(buffer, 0, bytesRead);`
          `}`
        `} catch (FileNotFoundException | java.io.InvalidClassException e) {`
          `e.printStackTrace();`
        `}`
    `}`

    `public static void main(String[] args) throws Exception {`
        `copy("C:\\UBS\\Dev\\Workspace\\in.txt", "c:\\UBS\\Dev\\Workspace\\out.txt");`
    `}`
`}`


`class Question_Override {`
    `public static void main(String[] args) {`
        `int i = 0;`
        `i = new Question_Override().methodA(2);`
        `System.out.println(i);`
    `}`

    `public int methodA(int a) {`
        `return a * 2;`
    `} //1`

    `public long methodB(int a) {        // if it's called methodA it will not compile`
        `return a;`
    `} //2`
`}`


`class Question_JDBC_Methods {`

    `public void connect() throws SQLException {`
        `Connection con = DriverManager.getConnection("dbURL");`
        `String updateString = "update SALES " + "set T_AMOUNT = 100 where T_NAME = 'BOB'";`
        `Statement stmt = con.createStatement();`
        `stmt.executeUpdate(updateString);`
        `//INSERT CODE HERE`
    `}`
`}`

`class Question_CopyOnWriteArraySet {`
    `static CopyOnWriteArraySet<String> arr = new CopyOnWriteArraySet<>();`

    `static void verify() {`
        `String var = "";`
        `Iterator<String> e = arr.iterator();`

        `while (e.hasNext()) {`
            `var = e.next();`
            `if (var.equals("A")) arr.remove(var);`
        `}`
    `}`

    `public static void main(String[] args) {`
        `ArrayList<String> list1 = new ArrayList<>();`
        `list1.add("A");`
        `list1.add("B");`

        `ArrayList<String> list2 = new ArrayList<>();`
        `list1.add("A");`
        `list1.add("D");`

        `arr.addAll(list1);`
        `arr.addAll(list2);`
        `verify();`

        `for (String var : arr)`
            `System.out.println(var + " ");`
    `}`
`}`

`class Question_Strings {`

    `public static void main(String[] args) {`
        `Pattern p = Pattern.compile(args[0]);   // pattern`
        `Matcher m = p.matcher(args[1]);         // string to apply pattern => matcher`
        `boolean b = false;`
        `while (b = m.find()) {`
            `System.out.println(m.start() + " " + m.group());`
        `}`
    `}`

`}`

`mport java.util.HashMap;
import java.util.Map;

/**
 * Created by stanr on 10/03/2015.
 */
public class OCP {
    private String isbn;

    public OCP(String isbn) {
        this.isbn = isbn;
    }

    public boolean equals(Object o) {
        return (o instanceof OCP && ((OCP) o).isbn.equals(this.isbn));
    }     // ... setters and getters
}

class BookStore {
    Map map = new HashMap();

    public BookStore() {
        OCP b = new OCP("A111");
        map.put(b, 10);
        b = new OCP("B222");
        map.put(b, 5);
    }

    Integer getNumberOfCopies (OCP b) {
        return map.get(b);
    }
    
    public static void main(String[] args) {
        BookStore bs = new BookStore();
        OCP b = new OCP("A111");
        System.out.println(bs.getNumberOfCopies(b));  //1     }      }

    }
}`

