- [x] add a PSIBuilder compatible parser and implement expected functionality:
- [x] for wiki links
      - [x] missing link reference annotations
      - [x] link code completion for wiki pages
      - [x] goto link target
      - [x] file move/rename to change reference links to new name/location
      - [x] find usages of references
      - [x] annotation of missing link targets
      - [x] quick fixes for: missing targets, links with - instead of space, files with space
            instead of dash, character case mismatch between link and file, unreachable link
            (outside the wiki home directory)
      - [x] inspections
      - [x] wiki to explicit link
      - [x] automatic wiki to explicit link refactoring when the target is moved out of wiki
            link range
- [x] for image links
      - [x] file move/rename to change reference links to new name/location
      - [x] find usages of references
      - [x] link code completion for link to in-project image files
      - [x] alt-text code completion by using the link file name to derive the text (similar to
            wiki link page ref to file name conversion)
      - [x] annotation of missing link targets
      - [x] quick fixes for: missing targets, links to non-image targets
      - [x] inspections
      - [x] absolute/relative address toggle
- [x] for explicit links
      - [x] file move/rename to change reference links to new name/location
      - [x] targets to anchor links of headers should be considered as references  
      - [x] find usages of references both to files and anchor links
      - [x] link code completion for images
      - [x] annotation of missing link targets
      - [x] absolute/relative address toggle
      - [x] explicit to wiki where possible
- [ ] language injections
      - [x] fenced code blocks with language after the fenced code marker
      - [x] fenced code blocks without language after the fenced code marker to take temporary
            language injection
           - [x] language completions
      - [x] html blocks
      - [ ] configuration for fenced code blocks to add prefix/suffix per language and block
            content to setup the right context for the code fragment so it does not generate
            unnecessary syntax errors
      - [ ] configuration to add alias names for languages to make them compatible with server
            highlight processor
      - [x] injection handling of non-fenced verbatim by adding/removing indents in fragment
- [x] for references
      - [x] find usages of references
      - [x] code folding for link references
      - [x] renaming of link references
      - [x] annotation of unused references
      - [x] annotation of missing reference targets
      - [x] code completion of link targets
      - [x] file move/rename to change reference links to new name/location
      - [x] quick fix for missing targets
      - [x] quick fix for unused references
      - [x] change link/image to reference equivalent and vice-versa
- [x] for reference links
      - [x] goto reference
      - [x] find usages of references
      - [x] annotation of missing references
      - [x] code completion of link references
- [x] for reference images
      - [x] goto reference
      - [x] find usages of references
      - [x] annotation of missing references
      - [x] code completion of link references
- [x] for anchor references and Headers
      - [x] code completion
      - [x] refactoring
      - [x] inspections
- [x] for footnotes
      - [x] find usages
      - [x] tooltips for footnote text in source
      - [x] go to definition
      - [x] renaming of link references
      - [x] annotation of unused footnotes
- [x] Live templating on typing .
      - [x] task list items: after a bullet list marker should insert `[ ]` on space or `[x]` on
            x or X.
      - [x] wiki links: should insert `[[]]`, leave the cursor inside and open completions.
      - [x] explicit links: should insert `[]()` leave cursor inside `()`, then move between
            `[]`
      - [x] **NOT NEEDED**. explicit links: whose target starts with `#` should offer link
            completion based on the text in `[]` and the available anchor links in the file.
      - [x] explicit image links, same as above but insert `![]()`
      - [x] references: insert `[]:`, move cursor after `:`, then inside `()`.
      - [x] abbreviations: insert `*[]:`, leave cursor inside brackets, then move cursor after
            `:`.
- [x] document tree structure display
- [x] code completion of tables (insert table of x columns by y rows with blank header and body
      columns)
- [x] code formatting
      - [x] format fix indentations (to multiples of 4 or align with parent where possible)
      - [x] format tables to expand/contract all columns to reflect the column sizes and
            alignment
      - [x] renumber ordered list items to reflect position
      - [x] group/move references to top/bottom of file
- [x] code refactoring
      - [x] convert HTML table to/from Markdown table
