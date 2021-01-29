# Swate Validation Xml Example

Excel saves all custom generated xml inside the `<customXml>` tag. Swate will save all validation information inside of this `<customXml>` in a `<Validation>` tag. 

```xml
<?xml version="1.0"?>
<customXml>
  <Validation SwateVersion="0.2.1">
    <TableValidation DateTime="2021-01-29 10:09" SwateVersion="0.2.1" TableName="annotationTable" Userlist="" WorksheetName="Sheet1">
      <ColumnValidation ColumnAdress="0" ColumnHeader="Source Name" Importance="100" Unit="None" ValidationFormat="Text"/>
      <ColumnValidation ColumnAdress="1" ColumnHeader="Parameter [instrument model]" Importance="100" Unit="None" ValidationFormat="OntologyTerm instrument model"/>
      <ColumnValidation ColumnAdress="4" ColumnHeader="Factor [day light exposure]" Importance="50" Unit="lux" ValidationFormat="Number"/>
      <ColumnValidation ColumnAdress="10" ColumnHeader="Sample Name" Importance="100" Unit="None" ValidationFormat="Text"/>
    </TableValidation>
  </Validation>
</customXml>
```

# Swate Validation Xml Schema (XSD)

This is the xml schema that can be used to [validate](https://www.freeformatter.com/xml-validator-xsd.html) `customXml` with a `<Validation>` tag.

**Attention!** As of Swate Version 0.2.1 We only have the `<Validation>` xml tag in `<customXml>`. Should we decide to add more tags on the same level as `<Validation>` we might need to change this xml schema to only describe the `<Validation>` tag itself.

````XSD
<?xml version="1.0" encoding="utf-8"?>
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="customXml">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="Validation">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="TableValidation">
                <xs:complexType>
                  <xs:sequence>
                    <xs:element maxOccurs="unbounded" name="ColumnValidation">
                      <xs:complexType>
                        <xs:attribute name="ColumnAdress" type="xs:integer" use="required" />
                        <xs:attribute name="ColumnHeader" type="xs:string" use="required" />
                        <xs:attribute name="Importance" type="xs:integer" use="required" />
                        <xs:attribute name="Unit" type="xs:string" use="required" />
                        <xs:attribute name="ValidationFormat" type="xs:string" use="required" />
                      </xs:complexType>
                    </xs:element>
                  </xs:sequence>
                  <xs:attribute name="DateTime" type="xs:string" use="required" />
                  <xs:attribute name="SwateVersion" type="xs:string" use="required" />
                  <xs:attribute name="TableName" type="xs:string" use="required" />
                  <xs:attribute name="Userlist" type="xs:string" use="required" />
                  <xs:attribute name="WorksheetName" type="xs:string" use="required" />
                </xs:complexType>
              </xs:element>
            </xs:sequence>
            <xs:attribute name="SwateVersion" type="xs:string" use="required" />
          </xs:complexType>
        </xs:element>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```