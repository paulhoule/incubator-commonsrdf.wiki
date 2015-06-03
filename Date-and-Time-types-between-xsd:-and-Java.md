## Java types vs. xsd: types

Considering how to handle dates and times in RDF when working in Java,  Here is a reconciliation

xsd schema type | Java w/ TZ | Java w/o TZ 
----------------|------------|------------
 xsd:dateTime | OffsetDateTime| LocalDateTime 
 xsd:date     | *missing* | LocalDate
 xsd:time | OffsetTime | LocalTime
 xsd:duration | N/A | Period/Duration 
 xsd:gYearMonth | *missing* | YearMonth
 xsd:gYear | *missing* | Year
 xsd:gDay | *missing* | *missing*
 xsd:gMonthDay | *missing* | MonthDay
 xsd:gMonth | *missing* | Month

This is based on

[JDK 8 java.time docmentation](https://docs.oracle.com/javase/8/docs/api/java/time/package-summary.html)

[XML Schema Part 2: Datatypes](http://www.w3.org/TR/xmlschema-2/)

An obvious mismatch is that xsd schema supports timezone specifiers on everything except `xsd:duration`.  This can cause two problems:  (1) dates really are different in different time zones (Emperor Hirohito was informed of the Pearl Harbor attack as soon as it happened,  which was Dec 8, 1941 in Japan.) and (2) RDF facts taken off the street may or may not have timezones.

Note a reasonable way to add a timezone to another type is to write something like

```
factory.createLiteral(LocalDate.of(2004,4,11),ZoneOffset.of("Z"))

```

the trouble is getting it out for a round trip,  since Java functions return just one result.  If we feel strongly enough about it,  however,  we could define our own `OffsetDate` and other types.

## The special position of xsd:dateTime

Note that `xsd:dateTime` is the only date and time type supported by SPARQL 1.1.





