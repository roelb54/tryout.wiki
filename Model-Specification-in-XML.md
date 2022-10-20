A tbvax model is specified by an XML document.

The type of XML document used for tbvax is formally specified in an XML Schema: 
TB-Vx-schema-[#].xsd where [#] is the version of the XML Schema.

The XML Schema specifies:
* additional data types (e.g. fraction, a double between 0.0 and 1.0 inclusive)
* the structure of the XML document (i.e. the order and hierarchy of XML elements)
* XML attributes 
* referential integrity (e.g. if an age group is referred to in a parameter definition, the value of the age group is checked for validity)

See [https://www.w3schools.com/xml/schema_intro.asp](https://www.w3schools.com/xml/schema_intro.asp) for background information about XML Schema.

The overall structure of the XML document (as defined in the XML Schema) is as follows:

```XML
<TB.Vx.model.inputfile>
  <simulation/>
  <output/>
  <ages/>
  <VXa/>
  <SES/>
  <RISK/>
  <HIV/>
  <TB/>
</TB.Vx.model.inputfile>
```
 
Each of the elements above will be documented below, first in a minimal XML document specifying a simple SIR model, and then in a more elaborate example specifying ZAF complex.

* [A simple SIR model](./A-simple-SIR-model)
* [Complex ZAF](./Complex-ZAF)
* [Two vaccines](./Two-vaccines)

