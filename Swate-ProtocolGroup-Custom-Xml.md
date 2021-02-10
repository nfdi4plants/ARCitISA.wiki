# Swate ProtocolGroup Xml Example

Excel saves all custom generated xml inside the `<customXml>` tag. Swate will save all protocol group information inside of this `<customXml>` in a `<ProtocolGroup>` tag. 

```xml
<?xml version="1.0"?>
<ProtocolGroup SwateVersion="0.2.1">
  <Protocol Id="Example" SwateVersion="0.2.1" ProtocolVersion="" TableName="annotationTable" WorksheetName="Sheet1">
    <SpannedBuildingBlock Name="Source Name" TermAccession=""/>
    <SpannedBuildingBlock Name="Parameter [instrument model]" TermAccession="MS:1000031" />
    <SpannedBuildingBlock Name="Parameter [day light exposure]" TermAccession="PECO:0007163" />
    <SpannedBuildingBlock Name="Sample Name" TermAccession=""/>
  </Protocol>
</ProtocolGroup>
```

# Swate ProtocolGroup Xml Schema (XSD)

This is the xml schema that can be used to [validate](https://www.freeformatter.com/xml-validator-xsd.html) `<ProtocolGroup>` xml in the excel `customXml`.

```XSD
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="ProtocolGroup">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="Protocol">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="SpannedBuildingBlock" maxOccurs="unbounded" minOccurs="0">
                <xs:complexType>
                  <xs:simpleContent>
                    <xs:extension base="xs:string">
                      <xs:attribute type="xs:string" name="Name" use="required"/>
                      <xs:attribute type="xs:string" name="TermAccession" use="required"/>
                    </xs:extension>
                  </xs:simpleContent>
                </xs:complexType>
              </xs:element>
            </xs:sequence>
            <xs:attribute type="xs:string" name="Id"/>
            <xs:attribute type="xs:string" name="SwateVersion"/>
            <xs:attribute type="xs:string" name="ProtocolVersion"/>
            <xs:attribute type="xs:string" name="TableName"/>
            <xs:attribute type="xs:string" name="WorksheetName"/>
          </xs:complexType>
        </xs:element>
      </xs:sequence>
      <xs:attribute type="xs:string" name="SwateVersion"/>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

