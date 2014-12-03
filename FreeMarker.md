### Configuration

1) One Spring component initialised with paths holds the root configuration for all templates

`public Configuration getFreeMarkerConfiguration() {`

        `if (!configurationIsInitiated) {`

            `freeMarkerConfiguration.setObjectWrapper(ObjectWrapper.BEANS_WRAPPER);`

            `try {`

                `freeMarkerConfiguration.setDirectoryForTemplateLoading(new File("path"));`

            `} catch (IOException e) {                `
            `}`
            
            `try {`

                `freeMarkerConfiguration.setSharedVariable("ObjectUsedInTemplates", ourObjRef);`

            `} catch (TemplateModelException e) {                `
            `}            `
        `}`

        `return freeMarkerConfiguration;`
    `}`


2) When you need to parse with a template create a new class having an instance of the root configuration

- to set template:

`Configuration newConfig = rootConfig.getFreeMarkerConfiguration();`

`rootConfig.setNumberFormat("0.######");`

`newTemplate = fmCfg.getTemplate("newFolder/templateFile.ftl");`


- to parse template call the parse method on the newTemplate

`import org.w3c.dom.Document;`

`import org.xml.sax.InputSource;`

`import org.xml.sax.SAXException;`

`import javax.xml.XMLConstants;`

`import javax.xml.parsers.DocumentBuilder;`

`import javax.xml.parsers.DocumentBuilderFactory;`

`import javax.xml.parsers.ParserConfigurationException;`

`import javax.xml.transform.stream.StreamSource;`

`import javax.xml.validation.Schema;`

`import javax.xml.validation.SchemaFactory;`

`import javax.xml.validation.Validator;`


`private static Document validate(final String resultParsedByTemplate, final String schema) {`

        `DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();`

        `DocumentBuilder builder;`

        `Document document;`

        `try {`

            `builder = factory.newDocumentBuilder();`

            `document = builder.parse(new InputSource(new StringReader(xmlString)));`

            `document.setXmlStandalone(true);`

            `SchemaFactory scFactory = SchemaFactory.newInstance(XMLConstants.W3C_XML_SCHEMA_NS_URI);`

            `Schema schema = scFactory.newSchema(new File(schemaLocation));`

            `Validator validator = schema.newValidator();`

            `validator.validate(new StreamSource(new StringReader(xmlString)));`

         `} catch (IOException | SAXException | ParserConfigurationException e)`
        `}`
        `return document;`
    `}`

### Model
- object send to freemarker can be subclassed
- objects inside the parent can also be subclassed

### Sintax
`<#if field?has_content>`

`<#if field gt 0>`

` <#function 	FUNCTION_NAME arg1 arg2>
    <#return objectName.method(args1, arg2)>
</#function> `

### Errors
1) Field is missing
If a field within the object has the value null then the field is seen as being present

2) Order of the fields is important
You can use enum to sort a list.

### Links

http://freemarker.org/docs/pgui_datamodel_objectWrapper.html

http://artofsoftwarereuse.com/2010/08/22/transforming-object-to-xml-using-freemarker/

http://freemarker.org/