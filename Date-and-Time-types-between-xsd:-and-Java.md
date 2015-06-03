Considering how to handle dates and times in RDF,  Here is a reconcilliation

xsd schema type | Java w/ TZ | Java w/o TZ 
----------------|------------|------------
 xsd:dateTime | OffsetDateTime| LocalDateTime 
 xsd:date     | | LocalDate
 xsd:Time | OffsetTime | LocalTime
