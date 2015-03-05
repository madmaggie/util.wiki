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
