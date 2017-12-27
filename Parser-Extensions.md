Markdown Navigator uses the open source [flexmark-java] markdown parser library which comes with
many extensions. Most of these extensions are configurable in the plugin in the parser settings
tab under Languages & Frameworks > Markdown > Parser:

![Screenshot_Parser_Settings](https://github.com/vsch/idea-multimarkdown/raw/master/assets/images/faq/Screenshot_Parser_Settings.png)

### Parser Profile

* GitHub Markdown Documents: Parser options for standard repository GitHub documents
* GitHub Comments: Parser options for GitHub comments in issues and pull requests
* GitHub Wiki Pages: Parser options for GitHub wiki pages
* GitBook Markdown Documents: Parser options for GitBook documents
* CommonMark: Parser options for standard CommonMark, without any extensions
* Custom: custom parser configuration

## Github Extensions

These are GitHub supported extensions which are enabled for GitHub based profiles.

* Auto links
* Anchor links
* Emoji Icons: parses emoji shortcuts of the form `:shortcut:`
* Fenced code blocks
* Strike-through
* Tables
* Task lists
* Wiki links

## Syntax Options

Configures options for parser to modify GitHub extensions.

* ATX header space: when set, requires a space after the opening ATX heading markers `#`.
* Hard wraps: when set, line breaks in markdown source are converted to `<br>` in rendered HTML.
* Relaxed HR syntax: when set, allows thematic breaks without a preceding blank line.
* Lists: options for parsing list item indentations
  * Old GitHub Docs: parsed according to GitHub documents rules before GitHub upgraded to
    CommonMark.
  * CommonMark: parsed by common mark rules
  * Fixed 4: parsed using fixed 4 spaces indentation. This is an option used by pegdown,
    PhpExtras, MultiMarkdown and other fixed indentation parsers.
* Old GitHub loose item rules: when set, pre-commonmark GitHub rules will be used for parsing
  and rendering loose list items.
* GitHub Table rendering: table parsing will be done by GitHub rules. This means only one
  heading row is allowed, no column spans and number of columns in body must match number of
  columns in the heading.
* GitHub wiki links: when set GitHub wiki page rules are used where the wiki link format is
  `[[wiki link text|wiki page ref]]`. When clear then Creole wiki link rules will be used
  `[[wiki page ref|wiki link text]]`.
* HTML block deep parsing: when set then HTML block source will be parsed for HTML content to
  determine when to close the HTML block as is done by pegdown and old GitHub markdown parser.
  When clear commonmark rules are used where the block is only parsed for opening tag and
  continues to a blank line.

## Publishing

Extensions facilitating use of markdown for publishing.

* Abbreviations: adds abbreviation definitions of the form `[*Abbr]: Abbreviation Title Text`
* Aside: adds an aside extension which has the same syntax as block quotes except `|` is used as
  the lead-in character.
* Attributes: parses HTML attributes of the form `{attr=value}`, `{attr='value'}`,
  `{attr="value"}`, `{.class-name}` or `{#element-id}`
* Definitions: adds definitions extension. Syntax is:

  ```markdown
  Definition Term
  : Definition item
  ```

* Break list on two blank lines: when set a new definition list is started on two blank lines
* Enumerated Reference: allows enumerated reference links and text. For example:

  ```
  ![Fig](http://example.com/test.png){#fig:test}  
  [#fig:test]

  ![Fig](http://example.com/test.png){#fig:test2}  
  [#fig:test2]

  | table |
  |-------|
  | data  |
  [[#tbl:test] caption]
  {#tbl:test}

  See [@fig:test2]

  See [@fig:test]

  See [@tbl:test]


  [@fig]: Figure [#].

  [@tbl]: Table [#].
  ```

  is equivalent to the following without having to manually keep track of numbering of
  individual elements:

  ```
  ![Fig](http://example.com/test.png){#fig:test}  
  Figure 1.

  ![Fig](http://example.com/test.png){#fig:test2}  
  Figure 2.

  | table |
  |-------|
  | data  |
  [Table 1. caption]
  {#tbl:test}

  See [Figure 2.](#fig:test2)

  See [Figure 1.](#fig:test)

  See [Table 1.](#tbl:test)

  ```

  :exclamation: Note that attributes extension is needed in order for the references to be
  properly resolved for rendering.
* Footnotes: footnote extension uses `[^footnote]: footnote text` to define the footnote content
  and `[^footnote]` to add a footnote reference in the text.
* Underline: underlines or inserted text extension of the form `++underlined text++`
* Subscript: sub-scripted text extension of the form `~subscript~`
* Superscript: super-scripted text extension of the form `^superscript^`
* Table of Contents: parse table of contents syntax of the form `[TOC]: #`. See
  [[Adding a Table of Contents]]
  * Generate blank line spacer: when enabled adds a blank line after the `[TOC]: #` tag and the
    automatically generated table of contents for maximum markdown processor compatibility.

## Typographic

Typographic characters conversion.

* Quotes: will convert quotes around text to their typographic opening and closing quotes
  * `'this'` to `‘this’`
  * `"this"` to `“this”`
  * `<<this>>` to `«this»`
* Ellipsis, Hyphens, Apostrophes: will convert
  * `...` and `. . .` to `…`
  * `l'ordre` to `l’ordre`
  * `--` to n-dash `–`
  * `---` to m-dash `—`

## Suppress

Used to suppress HTML parsing in markdown. HTML included in markdown will be removed during
parsing

* HTML blocks: suppress HTML blocks
* Inline HTML: suppress inline HTML

## Processor Extensions

Additional extensions

* Jekyll Front Matter: parses Jekyll Front matter block at the start of the document.
* GitBook compatibility mode: changes how links are processed to be compatible with GitBook
  encoding.

[flexmark-java]: https://github.com/vsch/flexmark-java

