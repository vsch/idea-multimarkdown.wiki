
## Elements

### No-Op Elements

* AnchorLinkNode
* RootNode 

### Unanchored

- [ ] move to bottom
- [ ] sort alphabetically
- [ ] remove unused

* AbbreviationNode
* ReferenceNode 
* FootnoteNode 

### Block Elements

- [ ] reflow to margins
- [ ] indent lazy continuations
- [ ] preserve line breaks 
- [ ] max blank lines before
- [ ] max blank lines after
- [ ] keep indent spaces on blank lines 

* FootnoteNode 
* HtmlBlockNode 
* ParaNode 

### Indenting Elements

* VerbatimNode / Code Fence 
    * Lead/Trail Marker
    * Language
    * Indent
    * Content
* BlockQuoteNode 
    * Lead Marker
    * Trailing Space
    * Indent
    * Following Blocks
* BulletListNode
    * ListItemNode 
        * Blank Line Between List Items (marks loose item)
        * Lead Marker
        * After Marker Space
        * Continuation Indent
        * Indent
        * First Text Block
        * Following Blocks 
* OrderedListNode 
    * ListItemNode 
        * Blank Line Between List Items (marks loose item)
        * Item Marker, #.
        * After Marker Space
        * Continuation Indent
        * Indent
        * First Text Block
        * Following Blocks 
* DefinitionListNode 
    * DefinitionNode (One Line Text)
        * DefinitionTermNode(s) 
            * Lead Indent
            * Lead Marker
            * Trailing Indent
            * Continuation Indent
            * First Text Block
            * Following Blocks
            * Blank Line Between Definition Terms
        * Blank Line Between Definitions

### Block Line Elements

* HeaderNode 
    * Atx Header
        * [ ] space after lead marker
        * [ ] add trailing markers
        * One Line Text
        * [ ] Convert to Setext
    * Setext Header
        * One Line Text
        * One Line Marker Text
        * Equalize marker to header
        * Convert to Atx
   
* TocNode 

### In-Line Elements

* AutoLinkNode 
    * [ ] wrap in <>/remove <>/leave as is
* CodeNode
* FootnoteRefNode 
    * [ ] space before/no space before/as is
    * [ ] space after/no space after/as is
* ExpImageNode 
    * [ ] convert to reference/leave as is
* ExpLinkNode 
    * [ ] convert to reference/convert to wiki/leave as is
* InlineHtmlNode 
* MailLinkNode 
    * [ ] wrap in <>/remove <>/leave as is
* QuotedNode 
* RefImageNode 
    * [ ] remove redundant implicit reference marker []
    * [ ] add implicit reference marker []
    * [ ] convert to explicit
* RefLinkNode 
    * [ ] remove redundant implicit reference marker []
    * [ ] add implicit reference marker []
    * [ ] convert to explicit
* SpecialTextNode 
* StrikeNode 
    * [ ] close open strike sequence at end of line
* StrongEmphSuperNode 
    * Italic
        * [ ] always use _/always use */leave as is
    * Bold
        * [ ] always use _/always use */leave as is
* WikiLinkNode
    * [ ] always add text/remove redundant text/leave as is
* TextNode

[test]: ../raw/master/assets/images/capabilities_sm.png

### Table Elements

* TableNode 
    * TableCaptionNode 
    * TableBodyNode 
    * TableCellNode 
    * TableColumnNode 
    * TableHeaderNode 
    * TableRowNode 
    
    * [ ] Lead Pipe
    * [ ] Trailing Pipe
    * [ ] Space Around Pipes in Columns
    * [ ] Equalize Columns
    * [ ] Justify Columns
    * [ ] Preserve Column Spans (Consecutive ||)
    

