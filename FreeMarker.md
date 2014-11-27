### Configuration
Spring component initialised with paths should hold the root configuration for all templates

`public Configuration getFreeMarkerConfiguration() {
        if (!configurationIsInitiated) {
            freeMarkerConfiguration.setObjectWrapper(ObjectWrapper.BEANS_WRAPPER);
            try {
                freeMarkerConfiguration.setDirectoryForTemplateLoading(
                        new File("path"));
            } catch (IOException e) {                
            }
            try {
                freeMarkerConfiguration.setSharedVariable("ObjectUsedInTemplates", ourObjRef);
            } catch (TemplateModelException e) {                
            }            
        }
        return freeMarkerConfiguration;
    }`



### Model
- object send to freemarker can be subclassed
- objects inside the parent can also be subclassed

### Operations
`<#if field?has_content>`

`<#if field gt 0>`

### Errors
1) Field is missing
If a field within the object has the value null then the field is seen as being present

2) Order of the fields is important
You can use enum to sort a list.

### Links

http://freemarker.org/docs/pgui_datamodel_objectWrapper.html

http://artofsoftwarereuse.com/2010/08/22/transforming-object-to-xml-using-freemarker/

http://freemarker.org/