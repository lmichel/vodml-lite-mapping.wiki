```java
List<MappingElement> ack = liteMappingParser.getNodesByRole("photdm:Access.reference");
for( MappingElement mappingElement: ack){
   System.out.println(mappingElement.getStringValue());
}
```