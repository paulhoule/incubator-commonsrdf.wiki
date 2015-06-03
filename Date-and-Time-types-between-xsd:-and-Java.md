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

## Use cases

Here are some issues that come up.

First of all,  it is common for broad-spectrum databases such as Freebase and DBpedia to contain dates without times,  as well as years,  yearmonths,  and similar things.  If you are stuck with DateTime,  you can put special values in when no value is specified (i.e. midnight or Jan-01.)  The existing `xsd:` types can represent most of the cases that turn up.

Note that in business applications it is common to issue a bill for `April`,  thus a wide range of time types is desirable.  (Unfortunately,  we don't have types for "week of year" or many of the other things that can be specified in the real ISO 8601.

## Durations

Note that the xsd:duration has

1. year
2. month
3. days
4. hours
5. minutes
6. seconds

in terms of the underlying semantics,  there is a real need to incorporate multiple units into a duration because there are things we'd like to specify,  such as "one month in the future" and "one year in the future" don't correspond to a fixed number of seconds,  so we have a need for something other than a delta in seconds,  days,  or any other fixed period.  (i.e. Unix time,  Julian days,  etc.)

Note that jdk8 has a `Duration` type which is a duration in year, month and days.  It also has a `Period` type which is ultimately some number of seconds;  with Period I don't think we could differentiate from `1 minute` and `60 seconds` even though for most purposes these are the same thing.

