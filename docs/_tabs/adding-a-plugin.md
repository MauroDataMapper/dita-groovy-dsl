---
title: Plugins
icon: fas fa-puzzle-piece
order: 5
---

# Adding a plugin to the DSL

This guide covers adding a DITA-OT plugin to the DSL build. For a plugin needed by only one application, install it into a separate DITA-OT and
point `DitaProcessor` at that installation to avoid rebuilding the DSL.

We recommend using the DITA-OT CLI to add a plugin because it applies the required plugin configuration. Alternatively, you can install from
the plugin's source repository.

## DITA OT CLI

Install the [DITA-OT](https://www.dita-ot.org/dev/topics/installing-client.html). A Homebrew installation may place its base directory at
`/usr/local/Cellar/dita-ot/3.7.1/libexec/`; the location varies by DITA-OT version and system.

1. Identify the plugin to install from https://www.dita-ot.org/plugins
2. Install the plugin using the provided command `dita --install <plugin>`
3. Navigate to your dita installation base directory
4. Copy the installed plugin's directory from the `<base_dir>/plugins` to `src/main/resources/dita-ot-3.7/plugins`
5. Compare `<base_dir>/config/org.dita.dost.platform/plugin.properties` to `src/main/resources/org.dita.dost.platform/plugin.properties` 
   and add/update any lines relevant to the new plugin. At the very least the following will need adding/updating
   1. print_transtypes > update
   2. transtypes >  update
   3. plugin.<plugin>.dir=plugins/<plugin>
6. Compare `<base_dir>/plugins/org.dita.base/build.xml` to `src/main/resources/dita-ot-3.7/plugins/org.dita.base/build.xml`
   and add/update any lines relevant to the new plugin. At the very least the following will need adding/updating/
   1. `import` element to import the plugin's build.xml
   2. `property` element for the plugin's `dir`
7. If the plugin has a `lib` directory you need to determine the correct gradle jar dependency versions and add each to `dependencies.gradle` as a `runtimeOnly`
   dependency. 
   If the jar cannot be found at https://search.maven.org/ then it will need to be deployed to https://jenkins.cs.ox.ac.uk/ui/repos/tree/General/libs-release-local.
   Please make sure the jar is appropriately published in the correct group, artifact name and version.
8. Clean up the plugin directory of all jar files and any other obviously unnecessary files to ensure the DSL jar size remains as small as possible.

## Direct download/clone of Github Repo

If you install from a GitHub source archive instead, place the extracted plugin under
`src/main/resources/dita-ot-3.7/plugins`. You will also need to make the corresponding changes to:
* `src/main/resources/dita-ot-3.7/plugins/org.dita.base/build.xml`
* `src/main/resources/org.dita.dost.platform/plugin.properties`

## Use a plugin from an existing DITA-OT installation

To use a plugin without bundling it in the DSL, install and integrate it with a DITA-OT distribution using that distribution's normal plugin
installation process. Then pass the installation's root directory to the `DitaProcessor` constructor. The plugin must already be installed in
that DITA-OT directory; plugins are not installed dynamically.

```groovy
import org.maurodata.dita.processor.DitaProcessor

DitaProcessor processor = new DitaProcessor("/path/to/dita-ot")
```

The default `DitaProcessor()` constructor uses the DITA-OT bundled with the DSL. The path constructor loads a separate toolkit, for example
one with custom plugins or a different plugin configuration. With a `DitaProject` already created, call
`processor.generateTransType(project, "your-transtype")` to run a transformation supported by that installation. The processor currently
supports transformations that produce a single output file; use DITA-OT directly for multi-file output such as a multi-topic HTML site.
