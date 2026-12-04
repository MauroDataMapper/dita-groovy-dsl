---
layout: page
title: dita-groovy-dsl
permalink: /
toc: true
---

We built `dita-groovy-dsl` to make it easier to create [DITA](https://en.wikipedia.org/wiki/Darwin_Information_Typing_Architecture) XML from
Groovy. The DSL follows the familiar [MarkupBuilder](https://docs.groovy-lang.org/latest/html/api/groovy/xml/MarkupBuilder.html) pattern while
providing typed builders shaped by the DITA content model. `DitaProject` assembles topics, links, and other resources into a project structure.

The library integrates with the [DITA Open Toolkit](https://www.dita-ot.org) to publish projects to formats such as HTML and PDF. Validation
support is limited; see the [Markup]({{ site.baseurl }}/markup-language/) and [Projects]({{ site.baseurl }}/projects/) guides for current
behavior and examples.

## Requirements

* Java 17 (Temurin) to build the project
* The included Gradle wrapper (Gradle 9.7.1)
* Groovy 4.0.25, supplied as a project dependency

Install Java with [SDKMAN!](https://sdkman.io/install); the Gradle wrapper downloads the configured Gradle version.

The source code is available on [GitHub](https://github.com/MauroDataMapper/dita-groovy-dsl) under the Apache 2.0 licence.
