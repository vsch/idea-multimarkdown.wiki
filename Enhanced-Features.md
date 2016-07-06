## Toolbar Actions

![Screen Shot Toolbar](img/ScreenShot_toolbar.png)

| Button                                                                                                               | Action                     | Notes                                                                                                                          |
|----------------------------------------------------------------------------------------------------------------------|----------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| ![Editor Actions Wrap On Typing](../raw/master/resources/icons/editor_actions/Wrap_on_typing%402x.png)               | Toggle wrap on typing      |                                                                                                                                |
| ![Editor Actions Bold](../raw/master/resources/icons/editor_actions/Bold%402x.png)                                   | Toggle bold text           |                                                                                                                                |
| ![Editor Actions Italic](../raw/master/resources/icons/editor_actions/Italic%402x.png)                               | Toggle italic text         |                                                                                                                                |
| ![Editor Actions Strikethrough](../raw/master/resources/icons/editor_actions/Strike_through%402x.png)                | Toggle strike through text |                                                                                                                                |
| ![Editor Actions Code Span](../raw/master/resources/icons/editor_actions/Code_span%402x.png)                         | Toggle code span           |                                                                                                                                |
| ![Icons Editor Actions Link](../raw/master/resources/icons/editor_actions/Link%402x.png)                             | Insert explicit link       |                                                                                                                                |
| ![Editor Actions Quote Remove](../raw/master/resources/icons/editor_actions/Quote_remove%402x.png)                   | Decrease quote level       |                                                                                                                                |
| ![Editor Actions Quote Add](../raw/master/resources/icons/editor_actions/Quote_add%402x.png)                         | Increase quote level       |                                                                                                                                |
| ![Editor Actions Header Level Up](../raw/master/resources/icons/editor_actions/Header_level_up%402x.png)             | Increase header level      |                                                                                                                                |
| ![Editor Actions Header Level Down](../raw/master/resources/icons/editor_actions/Header_level_down%402x.png)         | Decrease header level      |                                                                                                                                |
| ![Editor Actions Header Toggle Type](../raw/master/resources/icons/editor_actions/Header_toggle_type%402x.png)       | Toggle header type         |                                                                                                                                |
| ![Editor Actions List Unindent](../raw/master/resources/icons/editor_actions/List_unindent%402x.png)                 | Un-Indent list item        |                                                                                                                                |
| ![Editor Actions List Indent](../raw/master/resources/icons/editor_actions/List_indent%402x.png)                     | Indent list item           |                                                                                                                                |
| ![Editor Actions List Tight](../raw/master/resources/icons/editor_actions/List_tight%402x.png)                       | Single space list          | Single space all items in a list. Caret placed on one of the list items                                                        |
| ![Editor Actions List Loose](../raw/master/resources/icons/editor_actions/List_loose%402x.png)                       | Double space list          | Double space all items in a list. Caret placed on one of the list items                                                        |
| ![Editor Actions List Bullet Items](../raw/master/resources/icons/editor_actions/List_bullet_items%402x.png)         | Bullet list                | Convert caret item or items in selection  to bullet list items. If all are already bullet items then convert to plain text     |
| ![Editor Actions List Ordered Items](../raw/master/resources/icons/editor_actions/List_ordered_items%402x.png)       | Numbered list              | Convert caret item or items in selection  to numbered list items. If all are already numbered items then convert to plain text |
| ![Editor Actions List Task Items](../raw/master/resources/icons/editor_actions/List_task_items%402x.png)             | Task list                  | Convert caret item or items in selection  to task list items. If all are already task items then convert to plain text         |
| ![Editor Actions List Toggle Item Done](../raw/master/resources/icons/editor_actions/List_toggle_item_done%402x.png) | Toggle task item done      | Toggle done status of caret item or items in selection                                                                         |
| ![Auto Format Table](../raw/master/resources/icons/editor_actions/AutoFormat_table%402x.png)                         | Toggle auto-format table   | Toggle format table as you type mode.                                                                                          |
| ![Editor Actions Insert Table](../raw/master/resources/icons/editor_actions/Insert_table%402x.png)                   | Insert table               | Inserts a 1x3 table that you can edit to add more rows and columns.                                                            |
| ![Editor Actions Insert Table Row](../raw/master/resources/icons/editor_actions/Insert_table_row%402x.png)           | Insert table row           | Insert a row below the caret. Also done by <kbd>ENTER</kbd>                                                                    |
| ![Editor Actions Insert Table Column](../raw/master/resources/icons/editor_actions/Insert_table_column%402x.png)     | Insert table column        | Insert a column left of the column with caret.                                                                                 |
| ![Delete Table Row](../raw/master/resources/icons/editor_actions/Delete_table_row%402x.png)                          | Delete table row           | Delete the row with the caret. Also done by <kbd>ENTER</kbd>                                                                   |
| ![Delete Table Column](../raw/master/resources/icons/editor_actions/Delete_table_column%402x.png)                    | Delete table column        | Delete the column with the column with caret.                                                                                  |
| ![Editor Actions Reformat Element](../raw/master/resources/icons/editor_actions/Reformat_element%402x.png)           | Reformat current element   | Wrap paragraph or format table                                                                                                 |
| ![Editor Actions Reformat Do](../raw/master/resources/icons/editor_actions/Reformat_document%402x.png)               | Reformat current document  | Apply code style to current document                                                                                           |

## Live Templates

| Element       | Abbreviation    | Expansion                                               |
|---------------|-----------------|---------------------------------------------------------|
| Abbreviation  | `.abbreviation` | `*[]: `                                                 |
| Code fence    | `.codefence`    | \`\`\` ... \`\`\`                                       |
| Emoji         | `.emoji`        | `::`                                                    |
| Explicit link | `.link`         | `[]()`                                                  |
| Footnote      | `.footnote`     | `[^]: `                                                 |
| Footnote Ref  | `.rfootnote`    | `[^]`                                                   |
| Image         | `.image`        | `![]()`                                                 |
| Ref image     | `.rimage`       | `![][]`                                                 |
| Ref link      | `.rlink`        | `[][]`                                                  |
| Reference     | `.reference`    | `[]: `                                                  |
| Table         | `.table`        | <pre><code>`|   |`&#10;`|---|`&#10;`|   |`</code></pre> |
| Task          | `.task`         | `- [ ] `                                                |
| Wiki link     | `.wikilink`     | `[[]]`                                                  |

## As You Type Enhancements 

### Wrap on Typing

With `Wrap on typing` option enabled, typing in a text block will re-format the text block when
a space is typed and the line containing the caret extends beyond the current right margin. The
limitation on when wrapping is done is intended to reduce the overhead and delay when typing.

<kbd><kbd>BACKSPACE</kbd></kbd> will reformat the paragraph every time.

Additionally, typing/backspacing a space or a block quote `>` before the first character of a
paragraph will optionally match the block quote markers and indentation on all the continuation
lines for the paragraph.

Similarly, typing between a list marker and the first character of the paragraph will optionally
indent the continuation lines to line them up with the first position of the text on the first
line.

![Text Wrap](../raw/master/assets/images/TextWrap.gif)

### Auto-format table

With `Auto-format table on typing` enabled will result in the table formatting options being
applied as you edit the table. This does delay the typing but does make it easier to see the
results. When performing extensive edits to a table you can temporarily turn off this options on
the toolbar.

![Table Auto Format](../raw/master/assets/images/TableAutoFormat.gif)

If `Add missing columns` is enabled the typing before the leftmost pipe character will insert a
column into the table before the first column. Typing after the rightmost pipe character will
add a column after the last. If the table rows have un-even column numbers then reformatting a
table via the `Format element` button will also add columns but will do so at a location based
on the column that contains the caret. This way you can control where the missing columns are
inserted. For full control you should use the `Insert table column` button.

Delete empty row/col on backspace will automatically delete a row or column when
<kbd>BACKSPACE</kbd> is performed in an empty row/column. Row deletion has priority over column
deletion.

Insert on <kbd>ENTER</kbd> will add an empty table row below the row that contains the caret.

![Table Add Missing](../raw/master/assets/images/TableAddMissing.gif)

### Bold, Italic, Strikethrough 

Automatic closing of bold, italic and strikethrough markers can be turned on in <kbd>Editor >
Code Style > Markdown</kbd>. Enabling each option will add a closing character. If however you
type a space after the initial character then the added closing one will be removed.

![Assets Smart Edit](../raw/master/assets/images/SmartEdit.gif)

### Updating Table Of Contents

Table of contents for your document can be generated for standard markdown parsers that do not
support a table of contents element. 

The table of contents tag was chosen to appear as an unused reference definition that will not
render on plain vanilla markdown processors. Markdown Navigator automatically updates the
lines after the tag when you format the element or document with Update TOC option enabled in
Code Style > Markdown. 

:warning: Some parsers require a blank line above the first list item, unless the preceding line is a
header. For these parsers you will need to include a title so that the heading is generated.

Enable `TOC` in Languages & Frameworks > Markdown > Parser. In Code Style > Markdown
in the Table of Contents section you can choose among the following default options to use
unless it is given in the `TOC` element: 

- On format document: do not change, update, remove generated toc text.
- Markdown or HTML versions.
- to use only the heading text or include any inline formatting present in the heading. 
- use bullet or number lists. 

The TOC tag has the following format: `[TOC options]: #### "Table of Contents Title"` 

1. `options` consists of space separated list of options:
    
    - `levels=levelList` where level list is a comma separated list of levels or ranges. Default
      is to include heading levels 1 to 3. Examples: 
        - `levels=4` include levels 1,2,3,4 
        - `levels=2-4` include levels 2,3,4 
        - `levels=2-4,5` include levels 2,3,4,5 
        - `levels=1,3` include levels 1,3 
    
    - `html` generate HTML version of the TOC
    
    - `markdown` generate Markdown version of the TOC
    
    - `text` to only include the text component of the heading
    
    - `formatted` to include text and inline formatting
    
    - `bullets` or `unordered` to use a bullet list for the TOC items
    
    - `numeric` or `numbered` or `ordered` to use a numbered list for TOC items
    
    :exclamation: You only need to include enough letters of the option to distinguish it from other
    options. Effectively this means that only the first letter is needed for all options.
    
2. `####` following the `[TOC]:` element specify the header level to use for the heading above
   the table of contents listing. You need to include at least one `#` for the TOC element to be
   recognized.

3. `"Title"` specifies the text for the table of contents heading. If omitted or blank then no
   heading will be generated for the table of contents.

The lines after the `[TOC]: #` tag are updated to reflect the content of the document.

Assuming these headers in the document the table of contents will have the following
content: 

```markdown
# Heading **some bold** 1
## Heading 1.1 _some italic_
### Heading 1.1.1
### Heading 1.1.2  **_some bold italic_**
# Heading 2
### Heading 2.0.1
```

* * *

**Markdown version:**

```markdown
[TOC levels=3]: #### "Table of Contents"  
#### Table of Contents 
- [Heading **some bold** 1](#heading-some-bold-1)
    - [Heading 1.1 _some italic_](#heading-11-some-italic)
        - [Heading 1.1.1](#heading-111)
        - [Heading 1.1.2  **_some bold italic_**](#heading-112--some-bold-italic)
- [Heading 2](#heading-2)
    - [Heading 2.0.1](#heading-201) 
```

#### Table of Contents 
- [Heading **some bold** 1](#heading-some-bold-1)
    - [Heading 1.1 _some italic_](#heading-11-some-italic)
        - [Heading 1.1.1](#heading-111)
        - [Heading 1.1.2  **_some bold italic_**](#heading-112--some-bold-italic)
- [Heading 2](#heading-2)
    - [Heading 2.0.1](#heading-201) 

* * *

**HTML version:**

```markdown
[TOC levels=3]: #### "Table of Contents"  
<div><h4>Table of Contents</h4>
  <ul>
    <li><a href="#heading-some-bold-1">Heading some bold 1</a>
    <ul>
      <li><a href="#heading-111">Heading 1.1.1</a></li>
      <li><a href="#heading-112--some-bold-italic">Heading 1.1.2  some bold italic</a>
    </ul></li>
    <li><a href="#heading-2">Heading 2</a>
    <ul>
      <li><a href="#heading-201">Heading 2.0.1</a></li>
    </ul></li>
  </ul>
</div>
```


<div><h4>Table of Contents</h4>
  <ul>
    <li><a href="#heading-some-bold-1">Heading some bold 1</a>
    <ul>
      <li><a href="#heading-111">Heading 1.1.1</a></li>
      <li><a href="#heading-112--some-bold-italic">Heading 1.1.2  some bold italic</a>
    </ul></li>
    <li><a href="#heading-2">Heading 2</a>
    <ul>
      <li><a href="#heading-201">Heading 2.0.1</a></li>
    </ul></li>
  </ul>
</div>



