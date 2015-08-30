# Threads
http://www.programcreek.com/2011/12/monitors-java-synchronization-mechanism/

# Json
`for (Map.Entry<String, List<Object>> entry : contents.entrySet()) {`
            `List<Object> values = entry.getValue();`
            `String json = Boon.toPrettyJson(values);`

# IO

### Output large collection to file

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

# CLI Handling

### Apache Commons 

`final Options opts = new Options();
        final OptionGroup mutualExclusive = new OptionGroup();

        final Option helpOption = new Option("h", "help", false, "Shows this message");
        mutualExclusive.addOption(helpOption);
        final Option daemonOption = new Option("d", "daemon", false, "Start in daemon mode");
        mutualExclusive.addOption(daemonOption);
        final Option regionOption = new Option("g", "region", true, "Region to generate for");
        mutualExclusive.addOption(regionOption);
        opts.addOptionGroup(mutualExclusive);
        regionOption.setArgName("region");

        opts.addOption("a", "asat", true, "\"As at\" time");
        opts.addOption("r", "revision", true, "Revision time");
        opts.addOption("c", "context", true, "The cache context used");
        opts.addOption("t", "type", true, "Run type");
        opts.addOption("xhd", "extract-hydra-data", false, "Generate Hydra report");
        opts.addOption("lhd", "load-hydra-data", false, "Load Hydra report into cache");

        opts.getOption("a").setArgName("datetime");
        opts.getOption("r").setArgName("datetime");
        opts.getOption("c").setArgName("name");
        opts.getOption("t").setArgName("type");

        return opts;`



`try {
            logger.debug("Args: {}", Arrays.toString(args));
            cliOptions = buildOptions();
            CommandLine line = new BasicParser().parse(cliOptions, args);
            logger.debug("Parsed CLI: {}", Arrays.toString(line.getOptions()));

            // show help by default, when requested or when both daemon and on-demand is requested at the same time
            // (safer than assuming one or the other)
            if (args.length == 0 || line.hasOption('h') || (line.hasOption('d') && line.hasOption('g'))) {
                printHelp();
            } else if (line.hasOption('d')) {
                runInDaemonMode();
            } else {
                if (line.hasOption('g')) {
                    String region = line.getOptionValue('g');
                    String context = line.getOptionValue('c');
                    String asAtStr = line.getOptionValue('a');
                    String revisionStr = line.getOptionValue('r');
                    String runType = line.getOptionValue('t');
                    boolean extractFromHydra = line.hasOption("xhd");
                    boolean loadFromHydra = line.hasOption("lhd");
                    logger.debug("g=[{}], c=[{}], a=[{}], r=[{}], t=[{}], xhd={}, lhd={}", region, context, asAtStr,
                            revisionStr, runType, extractFromHydra, loadFromHydra);
                    runOnDemand(region, context, asAtStr, revisionStr, runType, extractFromHydra, loadFromHydra);
                } else {
                    exitWithError("Region parameter not specified");
                }
            }
        } catch (ParseException pe) {
            exitWithError("Error reading command line: " + pe.getMessage());
        } finally {
            FaultRepository.getInstance().shutdown();
        }`

# Immutable

### Cum transform o clasa intr-o clasa immutable

### De ce folosim imutable

De ce sunt string-urile in java immutable? 

people.csail.mit.edu/fred/immutator.pdf

# Links

* http://commons.apache.org/
* http://stackoverflow.com/questions/11741625/apache-commons-cli-ordering-help-options
* http://stackoverflow.com/questions/2421760/regarding-java-command-line-arguments
