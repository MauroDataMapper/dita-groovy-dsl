---
title: Projects
icon: fas fa-sitemap
order: 3
---

## Creating a project

We provide `DitaProject` to collect topics, maps, images, and key definitions, then write them with a main DITA map. Its constructor takes the
project title first and the output map filename (without `.ditamap`) second. Register each topic with a path relative to the topics directory,
then add its navigation reference to the main map:

```groovy
import org.maurodata.dita.DitaProject
import org.maurodata.dita.elements.langref.base.Topic

Topic topic = Topic.build(id: "myFirstTopic") {
    title "My first topic"
    body {
        p "Here is some text."
    }
}

DitaProject project = new DitaProject("My First DITA Project", "myFirstDitaProject")
project.registerTopic("", topic)
project.mainMap.topicRef {
    keyRef "myFirstTopic"
}

def mainMapFile = project.writeToDirectory("build/dita-project")
```

`registerTopic` registers the topic and creates its internal key definition. It does not add a navigation entry to the main map automatically;
the `topicRef` above adds that entry. The returned path points to the generated main map. This example writes:

```text
build/dita-project/
├── myFirstDitaProject.ditamap
├── links/
│   ├── externalLinks.ditamap
│   ├── internalImageLinks.ditamap
│   ├── internalMapLinks.ditamap
│   └── internalTopicLinks.ditamap
└── topics/
    └── myFirstTopic.dita
```

For larger projects, use these registration methods:

- `registerTopic(path, topic, customFilename)` writes topics beneath `topics/`; `path` is relative to that directory, and the optional filename
  is a basename without the `.dita` extension.
- `registerMap(path, map, customFilename)` writes maps beneath `maps/` with the same path and filename rules.
- `registerImage(path, id, format, bytes)` writes an image beneath `images/`; `path` includes its filename, such as
  `logos/logo.png`.
- `addExternalKey(key, url)` adds an external key definition. Use the key from DITA content with a `keyref`.

The project creates key-definition maps for registered topics, maps, images, and external keys, then references those maps from the main map.
It does not automatically add topic navigation entries. Set `useTopicsFolder` to `false` to write topics at the project root instead.
`writeToZip()` returns the complete project as a `ByteArrayOutputStream`; `writeToDirectory()` writes it to a directory and returns the main map
path.

To package the source DITA project as a ZIP file, use the static processor helper:

```groovy
import java.nio.file.Files
import java.nio.file.Paths
import org.maurodata.dita.processor.DitaProcessor

Files.createDirectories(Paths.get("build"))
DitaProcessor.generateDitaMapZipToPath(project, Paths.get("build/dita-project.zip"))
```

The archive includes the DITA map, topics, keys, and registered resources; it does not run a publishing transformation.

## Publishing output

`DitaProcessor` is an instance API that uses the DITA-OT bundled with the DSL by default. PDF and DOCX output also require the runtime
dependencies listed on the [Dependencies]({{ site.baseurl }}/dependencies/) page.

```groovy
import org.maurodata.dita.processor.DitaProcessor

DitaProcessor processor = new DitaProcessor()
processor.generatePdfToPath(project, "build/dita-project.pdf")
processor.generateDocxToPath(project, "build/dita-project.docx")
```

To receive the result as bytes instead of writing to a file, call `generatePdf(project)` or `generateDocx(project)`. The generic
`generateTransType(project, transtype)` and `generateTransTypeToPath(...)` methods support other configured single-file transformations and
accept an optional map of DITA-OT properties. See [Dependencies]({{ site.baseurl }}/dependencies/) for the configured transformation types and
the current limitation on multi-file output.
