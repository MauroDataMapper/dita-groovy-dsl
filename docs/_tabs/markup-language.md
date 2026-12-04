---
title: Markup
icon: fas fa-code
order: 2
---

## Example

We designed the DSL to make generating DITA content concise. Here is a simple topic example:

```groovy
import org.maurodata.dita.elements.langref.base.Topic
import org.maurodata.dita.enums.Scope

Topic topic = Topic.build(id: "my_first_dita_topic") {
    title "Hello, World!"
    shortdesc "This is an example DITA topic, with some very simple content"
    body {
        p "A paragraph of DITA content."
    }
    relatedLinks {
        link(format: "html", href: "https://www.docbook.org/", scope: Scope.EXTERNAL) {
            linktext "DocBook"
        }
    }
}
```
Calling `topic.toXmlString()` returns the following XML:

```xml
<topic id='my_first_dita_topic'>
  <title>Hello, World!</title>
  <shortdesc>This is an example DITA topic, with some very simple content</shortdesc>
  <body>
    <p>A paragraph of DITA content.</p>
  </body>
  <related-links>
    <link href='https://www.docbook.org/' format='html' scope='external'>
      <linktext>DocBook</linktext>
    </link>
  </related-links>
</topic>
```

The generated API differs from a general-purpose Groovy markup builder in several ways:

- Element methods follow the DITA content model; for example, `link` is available inside `relatedLinks`.
- Attributes are available on the element types that define them. `format` is a string (for example, `"html"`), while `scope` uses the `Scope` enum.
- Generated element APIs provide typed builders and IDE assistance for constructing DITA structures.

## More Details

The following code fragments assume imports for `P` and `B` from `org.maurodata.dita.elements.langref.base`.

Each element has a static `build()` method that takes an optional map of attributes and a closure defining its content. Within the closure,
child nodes can be built in the same way; these two fragments create equivalent paragraphs:

```groovy
P exampleParagraph = P.build() {
    b {
        txt "Some bold text here"
    }
}
```
and
```groovy
B exampleBold = B.build() {
    txt "Some bold text here"
}

P exampleParagraph = P.build() {
    b exampleBold
}
```

Add text content with `txt()`. The `_()` and `str()` methods are synonyms, so these definitions are equivalent:

```groovy
P.build {
    txt "Hello, World!"
}
```

```groovy
P.build {
    _ "Hello, World!"
}
```

```groovy
P.build {
    str "Hello, World!"
}
```

DITA nodes that accept text also have a constructor that takes a single string. For example, this definition:

```groovy
P.build {
    b "Hello, World!"
}
```

is shorthand for:

```groovy
P.build {
    b {
        txt "Hello, World!" 
    } 
}
```

To include XML that has already been formatted, use `ditaContent()`. It accepts XML as a string and inserts it
*unescaped*, unlike the escaped text added with `txt()`:

```groovy
P.build {
    ditaContent "<b>Hello, World!</b>"
}
```
the resulting XML is:

```xml
<p>
  <b>Hello, World!</b>
</p>
```
This is inserted as raw XML without escaping or checking it for well-formedness or DITA validity. Only pass trusted, well-formed XML.


## Validation

Elements that implement validation expose `validate()`, which returns a list of error messages. For example:

```groovy
P.build { }.validate()
```

Validation is currently limited: most attribute checks are placeholders and return no errors. It does not validate the DITA content model or
required child elements, so use DITA-OT or an XML/DITA schema validator when full validation is needed.
