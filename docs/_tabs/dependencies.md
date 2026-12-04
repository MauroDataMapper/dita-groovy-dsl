---
title: Dependencies
icon: fas fa-cubes
order: 4
---

## Runtime dependencies

We declare runtime dependencies for the full `org.maurodata:dita-groovy-dsl` publication, including the bundled DITA-OT plugins. Gradle and Maven
consumers should normally receive these transitively; there is no need to copy the declarations below into an application. These details are
for maintainers building the DSL from source or managing a custom or reduced classpath. PDF publishing with the bundled FOP renderer and
Markdown input support are the main features that require additional plugin libraries.

## Output formats

The bundled DITA-OT configuration lists these transformation types. `DitaProcessor.generatePdf()` and `generateDocx()` select `pdf2` and
`docx`, respectively. `generateTransType(project, transtype)` supports other types that produce a single output file.

| Output | DITA-OT transformation type |
| --- | --- |
| HTML5 | `html5` |
| XHTML | `xhtml` |
| Eclipse Help | `eclipsehelp` |
| HTML Help | `htmlhelp` |
| PDF | `pdf`, `pdf2` |
| Microsoft Word | `docx` |
| DITA output | `dita` |
| Markdown | `markdown`, `markdown_github`, `markdown_gitbook` |

The transformation types above are configured in this repository, but that does not guarantee every external formatter or platform-specific
tool is available in every runtime environment. The FOP dependencies below support the bundled FOP-based `pdf2` transformation. Other PDF implementations may
require separately licensed formatter software.

`DitaProcessor` currently reads the result only when a transform creates exactly one output file. Multi-file transforms, such as HTML5 for a
multi-topic map, are not returned as a directory or archive. In that case, an error is logged; byte-returning methods return an empty array,
and path methods write an empty file. Use DITA-OT directly for those outputs.

### org.dita.pdf2.fop

The following runtime dependencies support the bundled FOP-based PDF transformation. Find current upstream declarations
[in DITA-OT](https://github.com/dita-ot/dita-ot/blob/develop/src/main/plugins/org.dita.pdf2.fop/build.gradle).

```groovy
runtimeOnly(group: 'org.apache.xmlgraphics', name: 'fop', version: '2.6') {
    exclude group: 'xalan'
    exclude group: 'ant'
    exclude group: 'javax.servlet'
}
runtimeOnly(group: 'org.apache.xmlgraphics', name: 'batik-all', version: '1.14') {
    exclude group: 'xalan'
}
runtimeOnly group: 'xml-apis', name: 'xml-apis-ext', version: '1.3.04'
runtimeOnly group: 'org.slf4j', name: 'jcl-over-slf4j', version: '1.7.30'
runtimeOnly(group: 'org.apache.xmlgraphics', name: 'fop-pdf-images', version: '2.6') {
    exclude group: 'xalan'
}
runtimeOnly group: 'org.apache.pdfbox', name: 'pdfbox', version: '2.0.24'
```

### org.lwdita

The following runtime dependencies support the bundled lightweight DITA plugin for Markdown-family input. Find current upstream declarations
[in the plugin repository](https://github.com/jelovirt/org.lwdita/blob/master/build.gradle).

```groovy
runtimeOnly group: 'nu.validator.htmlparser', name: 'htmlparser', version: '1.4'
runtimeOnly group: 'org.nibor.autolink', name: 'autolink', version: '0.6.0'
runtimeOnly(group: "com.vladsch.flexmark", name: "flexmark-all", version: "0.50.18") {
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-profile-pegdown'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-abbreviation'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-admonition'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-anchorlink'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-aside'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-emoji'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-enumerated-reference'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-attributes'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-autolink'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-definition'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-html2md-converter'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-escaped-character'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-footnotes'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-jira-converter'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-youtrack-converter'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-gfm-issues'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-gfm-strikethrough'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-gfm-tasklist'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-gfm-users'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-macros'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-gitlab'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-jekyll-front-matter'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-jekyll-tag'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-media-tags'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-ins'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-superscript'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-tables'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-toc'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-typographic'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-wikilink'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-yaml-front-matter'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-youtube-embedded'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-ext-xwiki-macros'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-util'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-util-format'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-util-ast'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-util-builder'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-util-dependency'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-util-html'
    exclude group: 'com.vladsch.flexmark', module: 'flexmark-util-options'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-util-sequence'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-util-collection'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-util-data'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-util-misc'
    //        exclude group: 'com.vladsch.flexmark', module: 'flexmark-util-visitor'
}
```
