### Threads
http://www.programcreek.com/2011/12/monitors-java-synchronization-mechanism/

### Converting to Json
`for (Map.Entry<String, List<Object>> entry : contents.entrySet()) {`
            `List<Object> values = entry.getValue();`
            `String json = Boon.toPrettyJson(values);`

### File Handling

- Output large collection to file

`	public void printObjects(List<ObjType> myObjTypeList) throws IOException{

`        FileWriter fstream;`
        `BufferedWriter out;`

        `fstream = new FileWriter("SOME_DATA.txt");`
        `out = new BufferedWriter(fstream);`

        `for (int i = 0; i < myObjTypeList.size(); i++) {`
            `Map myMap = myObjTypeList.get(i).getFieldsAndValuesMap();`
            `out.write("Map(");`
            `Iterator<Map.Entry<Integer, String>> it = myMap.entrySet().iterator();`
            `int count = 0;`
            `while (it.hasNext() && count < myMap.size()) {`
                `Map.Entry<Integer, String> pairs = it.next();`
     `//           System.out.println("Value is " + pairs.getValue());`
                `out.write("\"" + pairs.getKey() + "\"" + " -> " + "\"" + pairs.getValue() + "\"," +  "\n");`
                `count++;`
            `}`
           ` out.write(")" + "\n");`
        `}`
        `out.close();`
    }`

### Checksum

DigestUtils.md5Hex(data)

### CLI Handling

- Apache Commons 

Links

* http://commons.apache.org/
* http://stackoverflow.com/questions/11741625/apache-commons-cli-ordering-help-options
* http://stackoverflow.com/questions/2421760/regarding-java-command-line-arguments


### Questions

1) The Data Access Object Pattern is best suited when...
- the data clients have to be shielded from the underlying database.  yes
- the persistent data storage may have to be changed later.  yes
- the data model keeps changing frequently due to feature addition. NO!

2) What will the following code snippet print when run using the command line arguments: \s[\d]*\s   "12 3abc ab23"  (There are only single spaces in the second argument.) (Assume that there are no errors in the code.)

 Pattern p = Pattern.compile(args[0]);    Matcher m = p.matcher(args[1]);    boolean b = false;    while(b = m.find())    {        System.out.println(m.start()+" "+m.group());    }

3) Consider the following code:  //Assume appropriate imports public class FileCopier {      public static void copy(String records1, String records2) throws IOException {         try (                 InputStream is = new FileInputStream(records1);                 OutputStream os = new FileOutputStream(records2);) {             byte[] buffer = new byte[1024];             int bytesRead = 0;             while ((bytesRead = is.read(buffer)) != -1) {                 os.write(buffer, 0, bytesRead);             }          } catch (FileNotFoundException | java.io.InvalidClassException e) {             e.printStackTrace();         }     }      public static void main(String[] args) throws Exception {         copy("c:\\temp\\test1.txt", "c:\\temp\\test2.txt");     } }  Given that test1.txt exists but test2.txt does not exist, what will happen when the above program is compiled and run?


4) public class TestClass {     public int methodA(int a){  return a*2; } //1     public long methodA(int a){  return a; } //2     public static void main(String[] args)     {         int i = 0;         i = new TestClass().methodA(2);         System.out.println( i );     } }

- Line 2 correctly overloads the method at line 1. NO!
- The program will not compile yes

5) Given:    Connection con = DriverManager.getConnection(dbURL);   String updateString =         "update SALES " +         "set T_AMOUNT = 100 where T_NAME = 'BOB'";   Statement stmt = con.createStatement();   stmt.executeUpdate(updateString);   //INSERT CODE HERE  What statement should be added to the above code so that the update is committed to the database?

- stmt.commit(); NO!
- No code is necessary.

