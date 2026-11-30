# XML Schema 1.1 for Java

- [parser](https://github.com/xmlschema11/parser): a Java XML parser with XML Schema 1.1 validation, forked from the XML Schema 1.1 branch of Apache Xerces-J.
- [xpath20](https://github.com/xmlschema11/xpath20): the XPath 2.0 processor that the parser uses for assertions and type alternatives, forked from the PsychoPath processor of Eclipse WTP.

They are published on Maven Central in the `io.github.xmlschema11` group.

These projects are not affiliated with the Apache Software Foundation or with the Eclipse Foundation.

## Why these projects exist

Apache Xerces-J has supported XML Schema 1.1 since 2010, but only in a separate branch: never merged into its main line, and never published on Maven Central.
That branch needs an XPath 2.0 processor that has been unmaintained for years.
In November 2026 I proposed to merge that branch into Xerces-J and to revive the processor: it wasn't accepted, so both are maintained here, as ordinary Maven dependencies that are kept up to date with Xerces-J.

The rest of this page tells the whole story.

## The XPath 2.0 engine

Supporting XSD 1.1 requires an [XPath 2.0](https://www.w3.org/TR/xpath20/) engine that's not provided by the Java SDK.

### PsychoPath

PsychoPath is an XPath 2.0 processor written in Java.
It was started in 2005 by Andrea Bittau and others, as a research project at University College London, and it was [hosted on SourceForge](https://sourceforge.net/projects/psychopath/).

### Eclipse

In January 2009 the author contributed the code to Eclipse, for the XSL Tools of the Web Tools Platform (WTP): see the [announcement](https://www.eclipse.org/lists/wtp-incubator-dev/msg00625.html) by David Carver.
It became the `org.eclipse.wst.xml.xpath2.processor` plugin, in the `webtools.sourceediting.xpath` repository.
From the beginning the plugin was meant to work outside Eclipse too, as a plain jar.

David Carver, Mukul Gandhi, Jesper Steen Møller and others then brought it close to full compliance with the W3C test suite.
The processor was released with WTP:

| WTP | Date | Processor |
|---|---|---|
| 3.1 | June 2009 | 1.0 |
| 3.2 | June 2010 | 1.1 |
| 3.3 | June 2011 | 2.0, with a new API (`org.eclipse.wst.xml.xpath2.api`) |

The new API split the code in two lines.
Eclipse went on with 2.x.
Xerces-J, which had been using the processor for XSD 1.1 since May 2009 ([XERCESJ-1365](https://issues.apache.org/jira/browse/XERCESJ-1365)), stayed on 1.1: the `R3_2_maintenance` branch, kept compatible with Java 1.4.
Until 2014-08-07 Mukul Gandhi fixed there what XSD 1.1 needed, committing each fix at Eclipse and a rebuilt jar in Xerces-J.

Between 2017 and 2018 Eclipse moved the repository into the main `webtools.sourceediting` one, which is now [eclipse-sourceediting/sourceediting](https://github.com/eclipse-sourceediting/sourceediting) on GitHub.
The processor is in its `xpath` directory, at version 2.2.0: since the move it has received 13 commits, about licenses and dependencies.
`R3_2_maintenance` was not moved: it can still be read in a [mirror of the old repository](https://eclipse.googlesource.com/sourceediting/webtools.sourceediting.xpath).

### xercesj/xpath20

On 2021-09-23 Mukul Gandhi published the code of `R3_2_maintenance`, without the Eclipse history, at [xercesj/xpath20](https://github.com/xercesj/xpath20), and the branch in Xerces-J that supports XSD 1.1 started using the jar created from this repository.
He did it because he could no longer commit at Eclipse, as he [explained](https://lists.apache.org/thread/rqvcmhhysg68t3d0j0flcxfqboxcgblq) on the Xerces-J mailing list.
The version became 1.2.1, following the names of the jars in Xerces-J (at Eclipse the branch was at 1.1.4), and the minimum Java version 1.7.
Until February 2022 he reworked there the regular expressions of `fn:matches`, `fn:replace` and `fn:tokenize` ([XERCESJ-1732](https://issues.apache.org/jira/browse/XERCESJ-1732)).

### The problems of xercesj/xpath20

- It belongs to a personal GitHub account, and [nobody seems to have access](https://github.com/xercesj/xpath20/pull/3#issuecomment-7126998172) to it anymore
- It can't move to Apache as it is: its license is the EPL, and changing it would need the agreement of all its copyright holders (see [this discussion](https://lists.apache.org/thread.html/lxnqoj4sk76os76mhdsyo1qdvcb5ogwp))
- Its `xercesj` name was contested on the Xerces-J mailing list, since it's outside Apache (see [LEGAL-741](https://issues.apache.org/jira/browse/LEGAL-741))
- It has had no commits since February 2022, and its maintainer [considers it frozen](https://lists.apache.org/thread/4ccgx00lp4mmz9ql8pr2hmq54rrkynfv)
- It is not on Maven Central (and never will be, officially): the only copies of its jar there were published by others, under their own names (like `com.evolvedbinary.thirdparty.org.eclipse.wst.xml:xpath2`)

### Evaluated alternatives to xercesj/xpath20

I tried the other XPath processors with the XSD 1.1 tests of Xerces-J (see [here](https://lists.apache.org/thread/5qtt87nkbgykst698wzkwqf62f5dd4lv) and [here](https://lists.apache.org/thread/vn3ygc47qyg0qgw4qcpqv90m18kvl4gd)):

- **The current Eclipse processor (2.2.0)**: it gets wrong the assertions that depend on the typed value of some nodes or on some regular expressions, its API is not the one Xerces-J uses, and it isn't on Maven Central
- **The XPath 3.1 engine of Xalan-J**: its parser rejects valid XPath 2.0 expressions (like `@kind = ('a', 'b')` or `*/name()`), using it means rewriting the part of Xerces-J that talks to the processor, and it depends on Xerces-J itself
- **[Xactus](https://github.com/Regnology/xactus) 1.2.1**, a fork of the Eclipse 2.x line that is on Maven Central: it has the same problems with typed values and regular expressions, and it requires ICU4J and Java 8, while Xerces-J has dropped ICU4J and supports Java 1.7
- **Saxon-HE 12.10**: assertions are evaluated on validated nodes, whose values have the types declared in the schema, and Saxon supports that only in its commercial edition

### xmlschema11/xpath20

For all the reasons above, on 2026-11-28 I forked the `xercesj/xpath20` repository, with its full history, as [xmlschema11/xpath20](https://github.com/xmlschema11/xpath20), and I published it on Maven Central as `io.github.xmlschema11:xpath20`.

These are the changes since the last commit of `xercesj/xpath20` (see the [full comparison](https://github.com/xmlschema11/xpath20/compare/be006f925b9c96a118413bdc96628b0fafdc7b19...main)):

- the tests run with Ant, without Eclipse, and on GitHub with Java 8, 11, 17, 21 and 25
- ICU4J is no longer needed
- the XPath regular expressions are translated to `java.util.regex` (the previous implementation had problems with Java 17+)
- the CUP runtime is inside the jar
- the generated lexer and parser are checked against their grammars
- the jar is reproducible, and it comes with sources and javadoc

## XML Schema 1.1 in Xerces-J

### The development branch

On 2007-11-26 Khaled Noaman created the [`xml-schema-1.1-dev`](https://svn.apache.org/repos/asf/xerces/java/branches/xml-schema-1.1-dev/) branch in the Subversion repository of Xerces-J, years before XML Schema 1.1 became a W3C Recommendation (April 2012).
The branch received about 1200 commits, most of them between 2008 and 2011, mainly by Michael Glavassevich, Mukul Gandhi, Khaled Noaman and Sandy Gao.
It was never merged back: for almost twenty years Xerces-J has had two lines of code, the main one, with XML Schema 1.0 only, and the branch, with XML Schema 1.1 too.

### The releases

Since version 2.10.0 every release of Xerces-J comes in two flavors, built from the two lines:

| Version | Date | XML Schema 1.1 flavor |
|---|---|---|
| 2.10.0 | June 2010 | beta |
| 2.11.0 | November 2010 | beta |
| 2.12.0 | April 2018 | described as a fully compliant implementation |
| 2.12.1 | January 2020 | |
| 2.12.2 | January 2022 | |

Xerces-J doesn't publish its releases on Maven Central: having the XML Schema 1.1 flavor there has been asked since January 2022 ([XERCESJ-1736](https://issues.apache.org/jira/browse/XERCESJ-1736)).
What is there was uploaded by others:

- `xerces:xercesImpl` is the XML Schema 1.0 flavor, signed with keys that are not among the [release keys](https://downloads.apache.org/xerces/j/KEYS) of Xerces-J
- the XML Schema 1.1 flavor is there as unrelated copies, each under the name of who uploaded it (like `org.exist-db.thirdparty.xerces:xercesImpl`, `com.evolvedbinary.thirdparty.xerces:xercesImpl`, `org.ibissource:ibis-xerces` or `com.rackspace.apache:xerces2-xsd11`)

### The move to git

In 2024 Xerces-J moved to git, at [apache/xerces-j](https://github.com/apache/xerces-j).
The XML Schema 1.1 branch was imported as a single commit, without its history.
In November 2026 I rebuilt that history from the Subversion repository and I proposed to restore it ([XERCESJ-1808](https://issues.apache.org/jira/browse/XERCESJ-1808)).
The proposal is still open, and nothing has been done so far.

### The attempt to merge the branch

On 2026-11-19 I opened [a pull request](https://github.com/apache/xerces-j/pull/186) that merged the XSD 1.1 branch (rebuilt with its full history) into `main`, together with its tests: one jar, with XML Schema 1.1 as an opt-in ([XERCESJ-1817](https://issues.apache.org/jira/browse/XERCESJ-1817)).

The answers:

- XML Schema 1.1 would be better kept in its own branch
- one jar for both versions would be welcome, but with as few runtime dependencies as possible, and code under the EPL can't be hosted by Apache

So the discussion moved to the XPath 2.0 processor, with the problems described above.
I proposed to move it to a GitHub organization owned by the Xerces-J committers, to remove its dependencies and to publish it on Maven Central.
On 2026-11-27 [the answer](https://lists.apache.org/thread/zvr1mfq210j2zq3rff8koy7nf0tnqfbp) was a firm no, without a vote: a fork that relies on the availability of a few individuals was not acceptable as a dependency, and XML Schema 1.1 wasn't considered ready to be merged or released.
The ways indicated were fixing the processor at Eclipse, or writing a new one under the Apache license.
I don't think the first one is realistic in a reasonable time, given what's described above: at Eclipse the processor has only received housekeeping since 2017, the line used by Xerces-J was left behind, and the current one has another API and its own bugs.
So I withdrew the proposal, and the pull request was closed.

### xmlschema11/parser

On 2026-11-28 I created the [xmlschema11](https://github.com/xmlschema11) organization, for the XPath 2.0 processor and for [xmlschema11/parser](https://github.com/xmlschema11/parser).
In practice the parser is a fork of Apache Xerces-J that stays as close to it as possible: the code of its `main` branch, with all its fixes (also the ones that came after 2.12.2, its last release), plus XML Schema 1.1 as an opt-in.
It's the `main` branch of Xerces-J with the XML Schema 1.1 branch merged into it, keeping the history of both, and `main` keeps being merged into it.

Since 2026-11-29 it's on Maven Central as `io.github.xmlschema11:xmlschema11-parser`:

- it's one jar, where XML Schema 1.0 remains the default and XML Schema 1.1 is chosen at runtime
- it depends on the XPath 2.0 processor only, plus `xml-apis` with Java 8 or older, and `xml-resolver` for those who use XML catalogs
- its versions follow the ones of Xerces-J (`2.12.3-1` is the first release based on its `main` branch, where the version in development is 2.12.3)
- the Java packages are still `org.apache.xerces`, so it replaces Xerces-J without code changes (see [what to do](https://github.com/xmlschema11/parser/blob/main/CLASSPATH.md) when both are on the class path)
- for the same reason, going back to Xerces-J will be immediate, if one day it supports XML Schema 1.1
