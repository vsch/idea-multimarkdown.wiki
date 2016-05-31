![Screenshot Code Style](../raw/master/assets/Faq/Screenshot_CodeStyle.png)

## General Options

![Screen Shot Style General](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_General.png)

- `Use character font width` option when selected will use character's font width in wrapping
  and table column alignment. Otherwise, all characters are assumed to be fixed width.

- `Continuation Lines` specifies the indentation to use on continuation lines.  
  ![Screen Shot Style Continuation Lines](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_ContinuationLines.png)
    - `Align left text edge` will indent continuation lines so that they align with the text of
      the first line.
    - `None` continuation lines will start at the first column
    - `Indent` continuation lines will line up with the indentation level of the text block
    - `Indent +1 level` continuation lines will line up with the indentation level of the text
      block +4 spaces.
    - `Indent +2 levels` continuation lines will line up with the indentation level of the text
      block +8 spaces.

- `Keep blank lines` maximum blank lines to keep in the document
- `Wrap on typing`  
  ![Screenshot Code Style Wrap On Typing](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_WrapOptions.png)
    - `Default` use the IDE setting for wrap on typing
    - `No Wrap` do not wrap on typing
    - `Wrap` wrap on typing and BACKSPACE

## Text Formatting    

![Screen Shot Style Text](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_Text.png)

- `Wrap text` when selected text will be wrapped to margins
- `Keep Hard Breaks` when selected Markdown hard breaks, which are two or more spaces before an
  end of line will be preserved. Otherwise, they will be ignored and removed from the document.
- `Keep at start of line` selects when image and link elements should be placed at the start of
  line when wrapping text.
  ![Screen Shot Style Jekyll Templates](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_JekyllTemplates.png)
    - `None` let these elements wrap normally
    - `Jekyll templates` keep element at start of line when the file has Jekyll front matter
      section
    - `All files` keep elements at start of line in all files.
- `Smart Edit` selects which characters should automatically create a closing copy on typing.
  The closing copy will be removed if a space is typed.
    - `Asterisks`
    - `Underscores`
    - `Tilde`

## Arrange Elements

![Screen Shot Style Arrange](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_Arrange.png)

Select how you want to arrange elements whose placement in the document does not affect the
final rendering of HTML: abbreviations, footnotes and references. In all cases the ordering of
the elements of the same type, relative to each other is preserved.  
![Screen Shot Style Placement](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_Placement.png)

- `No Change` leave the elements where they are
- `Document Top` move all elements to the top of the document
- `Group With First` group all elements with the first such element in the document
- `Group With Last` group all elements with the first such element in the document
- `Document Bottom` move all elements to the bottom of the document

## Header Options

![Screen Shot Style Headers](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_Headers.png)

### Atx Headers

- `Space after marker`   
  ![Screen Shot Style Discretionary Text](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_DiscretionaryText.png)
    - `No Change` leave as is
    - `Add` add space after `#`
    - `Remove` remove space after `#`. To allow headers without the space after the `#` you need
      to have the `Atx Header Space` parser option disabled
- `Trailing Markers`  
  ![Screen Shot Style Atx Trailing Markers](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_AtxTrailingMarkers.png)
    - `No Change` leave as is
    - `Add` always add matching trailing `#` at end of header text
    - `Equalize`, if trailing `#` are present then equalize their number to the header's leading
      `#`'s
    - `Remove`, always remove trailing `#`
- `on edit` if selected the `Trailing Markers` option will be applied when the header text is
  modified by typing or BACKSPACE
- `on ENTER` if selected the `Trailing Markers` option will be applied when ENTER key is used

## Block Quote Options

![Screen Shot Style Block Quotes](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_BlockQuotes.png)

- `First Line Markers` selects the format to use for first line markers  
  ![Screen Shot Style Bq First Line Markers](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_BQFirstLineMarkers.png)
    - `No Change` leave as is
    - `Compact` for nested block quotes eliminate space after `>` where possible: e.g. `>>>block
      quoted text`
    - `Compact with Space` for nested block quotes eliminate space between `>` but leave a space
      after the last `>`: e.g. `>>> block quoted text`
    - `Spaced` always place a space after every `>`. e.g. `> > > block quoted text`

- `Continuation Line Markers` selects the format to use for continuation lines of the block
  quoted text   
  ![Screen Shot Style BQ Cont Markers](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_BQContMarkers.png)
    - `Add As First` use same option as the first line markers
    - `Compact` for nested block quotes eliminate space after `>` where possible: e.g. `>>>block
      quoted text`
    - `Compact with Space` for nested block quotes eliminate space between `>` but leave a space
      after the last `>`: e.g. `>>> block quoted text`
    - `Spaced` always place a space after every `>`. e.g. `> > > block quoted text`
    - `Remove` remove block quote prefix from the continuation lines of a block

## Definition Options

![Screen Shot Style Definitions](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_Definitions.png)

Markdown Navigator recognizes both `:` and `~` as a definition prefix. You can change the format
in the document by selecting the desired prefix   
![master assets faq codestyle screen shot style definition markers](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_DefinitionMarkers.png)

- `Any` leave as is
- `:` change all definition prefixes to `:`
- `~` change all definition prefixes to `~`

## List Item Options

![Screen Shot Style List Items](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_ListItems.png)

- `Align first line text` when selected the item text block will have its left edge of text
  aligned with the starting position of the text for the item, regardless of the `Continuation
  Lines` option in General Options set for all text blocks.
- `Align child blocks to item left text edge` if selected child text blocks and other elements
  of a list item will be indented to align with the left edge of the item's text, when markdown
  synax allows the extra leading spaces.
- `Renumber ordered list items` when selected ordered list items will be renumbered to reflect
  their ordinal position within the parent list.
- `Right align numeric items` when selected ordered list items will be right aligned withing the
  parent list. 
- `Task Item Case` specifies the case to use for the closed task items:  
  ![Screen Shot Style Task Item Case](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_TaskItemCase.png)
- `add on ENTER` if selected will add an empty item when ENTER key is used
- `add loose item on ENTER` if selected will add an empty item when ENTER key is used on a blank
  line that has a list item above it.
- `Remove empty on BACKSPACE` when selected will remove the list item prefix when BACKSPACE is
  used right before or anywhere inside the item prefix marker.
- `Remove empty on ENTER` when selected an empty list item will be removed when ENTER is used on
  the line containing the item.

## Code Fence and Verbatim Options

![Screen Shot Style Verbatim](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_Verbatim.png)

- Code Fence Marker options allow you to select what characters to use for the markers and the
  minimum number of these characters.   
  ![Codestyle Screen Shot Style Code Fence Markers](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_CodeFenceMarkers.png) 
- Code Fence `Match closing marker to opening marker` when selected will make the closing marker
  use the same characters as the opening marker
- Code Fence `Minimize Code Indent` when selected will remove extra indentation from the
  contents of the code fence
- Verbatim `Minimize Code Indent` when selected will remove extra indentation from the contents
  of the verbatim block

## Table Options

![Screen Shot Style Tables](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_Tables.png)

- `Auto-format on typing` when selected will format table when typing or using BACKSPACE inside table
- `Auto-format on editing separator line` when selected will auto-format table when the
  separator line is modified by typing or using BACKSPACE 
- `Leading and trailing pipes` when selected leading and trailing `|` characters are added to
  the table row. Note that this option can only be turned off if `Auto-format on typing` is
  disabled. 
- `Add Missing Columns` when selected will fill out missing columns so that all rows have equal
  number of columnns. 
- `Space around |` when selected will put spaces around column separator and lead/trailing `|`
- `Left Align Marker`, option on how to treat the optional left alignment marker  
![Screen Shot Style Discretionary Text](../raw/master/assets/images/faq/codestyle/ScreenShot_Style_DiscretionaryText.png) 
    - `No Change` leave as is
    - `Add` add if it is missing and the column is left aligned  
    - `Remove` remove if the column is left aligned 
- `Align columns` when selected will use spaces to pad columns to equal width on every row
- `Apply column alignment` when selected will apply column alignment to column text
- `Trim cell text` when selected will trim table cell text. Only enabled if `Align columns` is
  disabled. 
- `On ENTER` `add row` when enabled will add an empty row when ENTER is used within a table
- `On BACKSPACE delete empty`
    - 'row' when enabled using BACKSPACE in an empty row or one that becomes empty after the
      BACKSPACE operation will delete the row
    - 'column' when enabled using BACKSPACE in an empty column or one that becomes empty after
      the BACKSPACE operation will delete the column
    
    :exclamation: Deleting a row has priority over deleting a column. If in a single BACKSPACE
    operation both the row and column are empty or become empty then the Row will be deleted.
