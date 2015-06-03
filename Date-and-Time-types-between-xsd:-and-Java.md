Considering how to handle dates and times in RDF when working in Java,  Here is a reconciliation

xsd schema type | Java w/ TZ | Java w/o TZ 
----------------|------------|------------
 xsd:dateTime | OffsetDateTime| LocalDateTime 
 xsd:date     | *missing* | LocalDate
 xsd:time | OffsetTime | LocalTime
 xsd:duration | N/A | Period/Duration 
 xsd:gYearMonth | *missing* | YearMonth
 xsd:gYear | *missing* | Year
 xsd:gDay | *missing* | missing
 xsd:gMonthDay | *missing* | MonthDay
 xsd:gMonth | *missing* | Month

This is based on

[JDK 8 java.time docmentation](https://docs.oracle.com/javase/8/docs/api/java/time/package-summary.html)

[XML Schema Part 2: Datatypes](http://www.w3.org/TR/xmlschema-2/)

An obvious mismatch is that xsd schema supports timezone specifiers on everything except `xsd:duration` 
