
## Elements

### No-Op Elements

* AnchorLinkNode
* RootNode 

### Unanchored

* AbbreviationNode
* ReferenceNode 
* FootnoteNode 

### Block Elements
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
        * Lead Marker
        * Trailing Marker Space
        * One Line Text
        * Convert to Setext
    * Setext Header
        * One Line Text
        * One Line Marker Text
        * Equalize
        * Convert to Atx
   
* TocNode 

### In-Line Elements

* AutoLinkNode 
    * [ ] always wrap in <>
    * [ ] always remove <>
* CodeNode
* FootnoteRefNode 
    * [ ] space before
    * [ ] no space before
    * [ ] space after
    * [ ] no space after
* ExpImageNode 
    * [ ] convert to reference
* ExpLinkNode 
    * [ ] convert to reference
* InlineHtmlNode 
* MailLinkNode 
    * [ ] always wrap in <>
    * [ ] always remove <>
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
        * [ ] always use _
        * [ ] always use *
    * Bold
* WikiLinkNode
    * [ ] always add text
    * [ ] remove redundant text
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
    

