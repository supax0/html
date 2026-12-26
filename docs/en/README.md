<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# html

**Reading and changing HTML pages with Arabic and English names**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

The package holds the official source of lexbor, unmodified, and SultanC compiles it with the program, so neither the library nor a C compiler has to be installed. Every name of its interface has an Arabic name next to its original one, and the package adds no functions on top.

## Features

- lexbor 3.0.1
- Parsing by the HTML standard, pages with missing or wrong tags included
- Parsing a page whole, in pieces as they arrive, or only a fragment
- Searching by id, tag, class, attribute and CSS selectors
- Changing the tree, attributes and text, then writing it as HTML, compact or indented
- Finding the encoding of a page from its beginning
- 292 names of the interface, each in its own spelling and in Arabic

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add html
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `html.document` | `إتش_تي_إم_إل.مستندات` | Creating and reading a document, its parts, and new nodes for it |
| `html.parser` | `إتش_تي_إم_إل.محلل` | A parser used for more than one document |
| `html.node` | `إتش_تي_إم_إل.عقد` | Moving through the tree, searching and changing it |
| `html.element` | `إتش_تي_إم_إل.عناصر` | Names of elements, searching below them, their inner HTML |
| `html.attribute` | `إتش_تي_إم_إل.سمات` | The attributes of an element |
| `html.text` | `إتش_تي_إم_إل.نصوص` | Text, comments and the document type |
| `html.collection` | `إتش_تي_إم_إل.مجموعات` | The list a search fills |
| `html.selectors` | `إتش_تي_إم_إل.محددات` | Searching by CSS selectors |
| `html.serialize` | `إتش_تي_إم_إل.سلسلة` | Writing nodes as HTML |
| `html.encoding` | `إتش_تي_إم_إل.ترميز` | The encoding a page names |
| `html.status` | `إتش_تي_إم_إل.حالات` | The results of the functions |
| `html.names` | `إتش_تي_إم_إل.أسماء` | All names of the headers of lexbor |
| `html.source` | `إتش_تي_إم_إل.مصدر` | The C files themselves |

## Notes

- Supported systems: Linux and macOS, on x86-64 and ARM64.
- The files of the library are its official ones, unchanged. Functions the modules do not name are in the `names` module under their own names.
- The functions are the C functions themselves: they are called inside `unsafe` and follow the ownership and error rules of [lexbor's documentation](https://lexbor.com/docs).
- The library reads text in UTF-8. The `encoding` module only finds the name of an encoding; converting is up to the program.
- The library does not run the scripts of a page and does not load its links.
- The library parses pages and does not sanitize them: HTML from an untrusted source does not become safe to show by parsing it and writing it again.

## License

[MIT](../../LICENSE) for the package. lexbor is under the Apache License 2.0; the texts are in [src/lexbor/LICENSE](../../src/lexbor/LICENSE) and [src/lexbor/NOTICE](../../src/lexbor/NOTICE).
