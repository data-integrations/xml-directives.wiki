## XML Directive

This page defines a few XML directives supported for interacting with complex XML documents through Dataprep directives. 

## Parse XML into Document.

`PARSE-XML-TO-DOCUMENT` directive converts an XML string or XML byte array into a XML Document. 

### Syntax 
`parse-xml-to-document :<column>`

### Usage Notes

`PARSE-XML-TO-DOCUMENT` directive transforms an XML string into a `Document` object. This is equivalent to performing the following within Java. 

```
  DocumentBuilderFactory builderFactory =  DocumentBuilderFactory.newInstance();
  builderFactory.setNamespaceAware(true);
  builder = builderFactory.newDocumentBuilder();
  ...
  Document xmlDocument = builder.parse(<column value>);
  ...
```
This directive replaces `:<column>` value from string type to XML Document type. If there any issues with XML parsing, an error is thrown terminating the processing. 

## Extract XPath from the Document.

`EXTRACT-XPATH` directive extracts a XML node using a XPath.

### Syntax 
`extract-xpath '<xpath>' :<source column> :<destination column>`

### Usage Notes

### Example