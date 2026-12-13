# ph-fatturapa

<!-- ph-badge-start -->
[![Sonatype Central](https://maven-badges.sml.io/sonatype-central/com.helger/ph-fatturapa/badge.svg)](https://maven-badges.sml.io/sonatype-central/com.helger/ph-fatturapa/)
[![javadoc](https://javadoc.io/badge2/com.helger/ph-fatturapa/javadoc.svg)](https://javadoc.io/doc/com.helger/ph-fatturapa)

> If this project saved you some time or made your day a little easier, a star would mean a lot — it helps others find it too.
<!-- ph-badge-end -->

Java library to easily read and write XML Schema compliant fatturaPA invoices.

Supported versions are:
* v1.2 (valid until 2020-12-31) 
* v1.2.1 (valid from 2020-10-01 to 2022-09-30)
* v1.2.2 (valid from 2022-10-01 to 2025-03-31)
* v1.2.3 (valid from 2025-04-01)
* v1.2.4 (valid from 2027-01-11)

It is licensed under Apache 2.0 license.

It requires at least Java 11 to be used.

# Usage guide

All XML Schema files are converted using JAXB.
For version 1.2 the generated types are prefixed with "FPA120", for version 1.2.1 they are prefixed with "FPA121" for easy differentiation.

## Read and write fatturaPA invoices

Using the classes `FatturaPA120Marshaller` and `FatturaPA121Marshaller` you can read and write fatturaPA invoices.
Class `FatturaPA120Marshaller` handles version 1.2 and class `FatturaPA121Marshaller` handles version 1.2.1.

### Reading

Reading an existing fatturaPA 1.2 from an existing File is as easy as this:

```java
FPA120FatturaElettronicaType aInvoice = new FatturaPA120Marshaller ().read (new File ("invoice.xml"));
if (aInvoice != null) { 
  // Reading was successful
} else {
  // Error handling
}
```
There are several overloads of `read` to read from different kind of sources.

### Writing

Writing an existing `FPA120FatturaElettronicaType` is also very simple:

```java
FPA120FatturaElettronicaType aInvoice = ....;
if (new FatturaPA120Marshaller ().write (aInvoice, new File ("new-invoice.xml")).isSuccess ()) { 
  // Writing was successful
} else {
  // Error handling
}
```
There are several overloads of `write` to write from different kind of targets and `getAs...` methods to convert the invoice to different formats.

By default a namespace context is present that uses the "p" prefix for the main element. If you want to change that, see the method `setNamespaceContext` of the Marshaller classes. 

# Building from source

To build from source you need Apache Maven and Java 17 or later.
Just run this on the commandline:

```shell
mvn clean install
```

## Usage in an IDE

If you have build errors in your IDE, ensure that you once call `mvn process-sources` on the project. This will create the Java classes representing the XML schema objects.

Afterwards you might need to manually add the following folders to your buildpath:
* `target/generated-sources/fatturapa120`
* `target/generated-sources/fatturapa121`
* `target/generated-sources/fatturapa122`
* `target/generated-sources/fatturapa123`
* `target/generated-sources/fatturapa124`

# Maven usage

Add the following to your pom.xml to use this artifact, replacing `x.y.z` with the real version number:

```xml
<dependency>
  <groupId>com.helger</groupId>
  <artifactId>ph-fatturapa</artifactId>
  <version>x.y.z</version>
</dependency>
```

# References

* [Official fatturaPA format page](https://www.fatturapa.gov.it/it/norme-e-regole/documentazione-fattura-elettronica/formato-fatturapa/) - check the Italian version of the page; the English version is out of date

# News and noteworthy

v3.1.3 - work in progress
* Requires at least ph-commons 12.9.2
* Added the new class `CFatturaPaVersion` with the constants `BUILD_VERSION` and `BUILD_TIMESTAMP`, read from the build-time generated `ph-fatturapa-version.properties`

v3.1.2 - 2026-11-24
* Added support for fatturaPA 1.2.4 (valid from 2027-01-11) via the new class `FatturaPA124Marshaller`; the generated types are prefixed with "FPA124".
  The XML Schema is `Schema_VFPA12_v1.2.4.xsd` - the separately published `Schema_VFPR12_v1.2.4.xsd` for the "Fattura Ordinaria" is byte-identical.
  Compared to 1.2.3 it adds the tax regime `RF21`; all other changes are documentation only.
  See [phive-rules-foundations issue #4](https://github.com/phax/phive-rules-foundations/issues/4)

v3.1.1 - 2026-09-30
* Removed OSGI bundling
* Added support for fatturaPA 1.2.3 (valid from 2025-04-01) via the new class `FatturaPA123Marshaller`; the generated types are prefixed with "FPA123".
  The XML Schema is `Schema_VFPA12_V1.2.3.xsd` - the separately published `Schema_VFPR12_v1.2.3.xsd` for the "Fattura Ordinaria" is byte-identical.
  Compared to 1.2.2 it adds the document type `TD29` and the tax regime `RF20`.
  See [phive-rules-foundations issue #2](https://github.com/phax/phive-rules-foundations/issues/2)

v3.1.0 - 2025-11-16
* Updated to ph-commons 12.1.0
* Using JSpecify annotations

v3.0.0 - 2025-08-25
* Requires Java 17 as the minimum version
* Updated to ph-commons 12.0.0
* Removed all deprecated methods marked for removal
* Switched JAXB Maven plugin to `org.jvnet.jaxb:jaxb-maven-plugin` 

v2.0.2 - 2023-04-07
* Added v1.2.2 to `EFatturaPADocumentType`
* Moved XML Schemas and test files to a folder `external/...`

v2.0.1 - 2023-03-22
* Added support for fatturaPA 1.2.2

v2.0.0 - 2023-01-08
* Using Java 11 as the baseline
* Updated to ph-commons 11
* Using JAXB 4.0 as the baseline

v1.2.0 - 2021-05-02
* Updated to ph-commons 10.1

v1.1.0 - 2021-03-21
* Updated to ph-commons 10

v1.0.3 - 2020-09-17
* Updated to Jakarta JAXB 2.3.3

v1.0.2 - 2020-08-28
* Using Java 8 date and time classes for JAXB created classes

v1.0.1 - 2020-06-30
* Minor API extension

v1.0.0 - 2020-06-17
* Initial version

---

My personal [Coding Styleguide](https://github.com/phax/meta/blob/master/CodingStyleguide.md) |
It is appreciated if you star the GitHub project if you like it.
