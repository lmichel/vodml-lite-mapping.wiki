
## Mapping Element `<INSTANCE>`

Mapping for an object. 
* `<INSTANCE>` is a set of key/value pairs. 
* Keys are the roles of the components
* Values can be  `<VALUE>`, `<INSTANCE>` or `<COMPOSITION/ARRAY>`
  * Must have a dmrole
  * Should he a dmtype
  * Can have an ID
  
Example
```xml
<INSTANCE dmrole="ds:dataset.Dataset.dataID" dmtype="ds:dataset.DataID" ID="_ds_">
    <VALUE dmrole="ds:dataset.DataID.title" value="Gaia TS Mapping Test" />
    <VALUE dmrole="ds:dataset.DataID.datasetID" value="ivoa://gaia/ts/12345" />
    <VALUE dmrole="ds:dataset.DataID.creatorDID" value="ivoa://esa/gaia/" />
    <VALUE dmrole="ds:dataset.DataID.version" value="0.0" />
    <VALUE dmrole="ds:dataset.DataID.date" value="2018:11:11" />
    <VALUE dmrole="ds:dataset.DataID.creationType" value="LiteMappingTest" />
    <INSTANCE dmrole="ds:dataset.DataID.creator" dmtype="ds:dataset.Creator">
        <INSTANCE dmrole="ds:party.Role.party" dmtype="ds:party.Individual">
            <VALUE dmrole="ds:party.Party.name" value="VODML-Team" />
       </INSTANCE>
    </INSTANCE>
</INSTANCE>
```
An instance can refer to another instance. In this case, it is empty and it has a `ref` or a `tableref` attribute.
* If the instance has a `ref` attribute, the parser will look for the instance having an `ID` matching the reference. The parser has to check that the target instance has the same role (this cross checking is not implemented yet)
```xml
<INSTANCE dmrole="cube:DataProduct.dataset" ref="_ds_" />
```
* If the instance has a `tableref` attribute, the parser will look for the instance of the target table having he same role (not implemented yet)
* `globals` is a name reserved for instances being in the `<GLOBALS>` block.
```xml
<INSTANCE dmrole="cube:DataProduct.dataset" tableref="globals" />
```
## Mapping Element `<VALUE>`
A value refers to a simple value. 
* It can be either a literal or a value read in the VOTable
* A `<VALUE>` must have a `dmrole`
* A `<VALUE>` must have a `ref` attribute, a 'value` or both

Value Setting
* A `<VALUE>` with a `ref` will be set by the value of the `<FIELD>` with the matching ID. 
* If there is non field, it will be set with the `<PARAM>` having the matching ID
* If there is no param, it will be set with the `value` attribute which act here as a default value.
* it is kept empty otherwise

Value set with `false`
```xml
<VALUE dmrole="cube:DataAxis.dependent" value="false" />
``` 
Value set with the field and then with the param having `ID=time`
```xml
<VALUE dmrole="coords:domain.time.JD.date" ref="time" />
``` 
Value set with `today` if there no field nor param having `ID=time`
```xml
<VALUE dmrole="coords:domain.time.JD.date" ref="time" value="today"/>
``` 

## `<ARRAY>`

## `<COMPOSITION>`

## `<SET>`

## `<FILTER>`

## `<FOREIGNKEY>`