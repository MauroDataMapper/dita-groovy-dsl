---
title: Getting Started
icon: fas fa-play
order: 1
---

# Getting started

Our Gradle build uses the full-library coordinates `org.maurodata:dita-groovy-dsl`, targets Java 17, and uses Groovy 4.0.25.

## Add the dependency

For a released version available from Maven Central, add the dependency to your Gradle project and replace `<release-version>` with that release's
version:

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation "org.maurodata:dita-groovy-dsl:<release-version>"
}
```

The current checkout is version `2.0.1-SNAPSHOT`; snapshots are not released through Maven Central. To try this version locally, clone the
repository and publish it to your local Maven repository:

```shell
git clone https://github.com/MauroDataMapper/dita-groovy-dsl.git
cd dita-groovy-dsl
./gradlew publishToMavenLocal
```

Then use the snapshot from another Gradle project:

```groovy
repositories {
    mavenLocal()
    mavenCentral()
}

dependencies {
    implementation "org.maurodata:dita-groovy-dsl:2.0.1-SNAPSHOT"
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

## Build and test from source

To build the project, use Java 17 and the checked-in Gradle wrapper:

```shell
./gradlew test
```

The wrapper downloads the configured Gradle version. `./gradlew build` runs the tests and assembles the library.
