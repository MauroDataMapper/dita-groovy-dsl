---
title: Getting Started
icon: fas fa-play
order: 1
---

# Getting started

Our Gradle build uses the full-library coordinates `org.maurodata:dita-groovy-dsl`, targets Java 17, and uses Groovy 4.0.25.

## Add the dependency

Version `3.0.0` is published to Maven Central. Add it to your Gradle project:

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation "org.maurodata:dita-groovy-dsl:3.0.0"
}
```

The full publication declares its runtime dependencies, including the bundled DITA-OT plugins. See
[Dependencies]({{ site.baseurl }}/dependencies/) for configured output formats and plugin libraries.

## Build a topic

Use `Topic.build()` to create a DITA element tree. Generated element classes are based on the DITA specification and live in
`org.maurodata.dita.elements.langref.base`.

```groovy
import java.nio.file.Paths
import org.maurodata.dita.elements.langref.base.Topic

Topic topic = Topic.build(id: "welcome") {
    title "Welcome"
    shortdesc "A DITA topic created with the Groovy DSL."
    body {
        p {
            txt "Text is escaped during XML serialization."
        }
    }
}

String xml = topic.toXmlString()
println xml
```

Call `topic.writeToFile(Paths.get("build/welcome.dita"))` to write a topic as a DITA file. To create a multi-topic project map, register topics
with `DitaProject`; see [Projects]({{ site.baseurl }}/projects/) for a complete example and output layout.

## For contributors: build from source

Most users should use the published `3.0.0` release above. To build and try the current development version (`3.0.1-SNAPSHOT`), use Java 17
and the checked-in Gradle wrapper to publish it to your local Maven repository:

```shell
git clone https://github.com/MauroDataMapper/dita-groovy-dsl.git
cd dita-groovy-dsl
./gradlew publishToMavenLocal
```

Then use the local snapshot from another Gradle project:

```groovy
repositories {
    mavenLocal()
    mavenCentral()
}

dependencies {
    implementation "org.maurodata:dita-groovy-dsl:3.0.1-SNAPSHOT"
}
```

Run `./gradlew test` to execute the tests, or `./gradlew build` to test and assemble the library. The wrapper downloads the configured
Gradle version.
