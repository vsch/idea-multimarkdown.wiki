
- [ ] [[PsiParser Todo List]] Issue #12

- [ ] Proper Color Inheritance Issue #8
    - [ ] Headers from constant (looks fine in dark themes at least)
    - [ ] Escaped symbols can be inherited from valid escape symbols
    - [ ] Also links and images can be inherited from links
    - [ ] HTML parts can be inherited from strings

- [x] Fix spell checking, it is not working.

- [ ] Separate old preview CSS into Colors and Layout as for JavaFX one so it is easier to maintain and customize.


### Features to be included in licensed version:

- [ ] Add header and footer HTML page custom text, with options to replace existing or include above or below existing. So that greater user customizations can be achieved.
- [ ] Add validation of links to anchor links and set class to "absent" for those whose target anchor is missing
- [ ] Add option to have the HTML page served by embedded server, so that firebug-lite can be used for debugging embedded js scripts and have greater inspection capabilities. Implement a server to serve pages out of memory or resource files. Files will be submitted by HTML Preview tabs based on instance and server will return a URL that uniquely identifies the page, css, fonts, etc. to be provided to JavaFx WebView.
- [ ] match GitHub's automatic anchor id's so the #anchor completions will resolve identically to GitHub.

- [ ] Add intention to change relative URL's to full external link URL on GitHub, accounting for location of source and targets being in the main repo or the wiki repo.
- [ ] Add action to copy file's GitHub URL to the clipboard so that absolute links can be easily added. 
- [ ] Add option to use GitHub URL's for link completions. (look into using smart completions for this since in markdown smart completions do not have much use).


### Auto Formatting to do

- [ ] Auto format option for:
    - [ ] `Simulated Hard Wraps` by adding two spaces to the end of lines so that a break is generated on the target parser. Mutually exclusive with paragraph wrapping.
    - [ ] Paragraph wrapping of elements which allow lazy continuation to margin settings, if `Hard Wraps` or `Simulated Hard Wraps` options are not set
    - [ ] `Setext` headers to automatically match the second line length to title:
    
        ```
        Header 1 Text
        ====
        
        Header 2 Text
        ------------------------
        ```

        changed to:
    
        ```
        Header 1 Text
        =============
        
        Header 2 Text
        -------------
        ```

    - [ ] Ordered list renumbering 
    - [ ] List item indentation to match item, sub-item and lazy continuation indentations ie: 
    
        ```
        1. List Item
        Lazy continuation line
           Lazy continuation lines
        
              1. Sub List Item
        ```

        changed to:
        
        ```
        1.  List Item
            Lazy continuation line
            Lazy continuation lines
        
            1.  Sub List Item
        ```

    - [ ] table formatting to align column pipe markers `|` and to align text within columns to column alignment options:
    
    ```
    |Column 1|Column 2|Column 3|
    |:---|:---:|------:|
    |Column 1 Data|Column 2 Data with Options|100.00|
    |Long description|Short description|0.00|
    ```

    changed (with options for column padding and lead/trail pipes in settings) to:
    
    ```
    | Column 1         |          Column 2          | Column 3 |
    |:-----------------|:--------------------------:|---------:|
    | Column 1 Data    | Column 2 Data with Options |   100.00 |
    | Long description |     Short description      |     0.00 |
    ```

#### Markdown source processing on save

These will add ability to modify source on save to generate files with markdown extensions that the target parser cannot handle. The plugin will modify the source on save/reformat so that the file will contain source that will render equivalent results to the extension.

- [ ] Removal of redundant trailing blanks to allow cleanup of trailing blanks where they are not significant to markdown syntax.

- [ ] Automatic `[TOC]` expansion for parsers that don't support the tag. This is automatically updated on save and expanded for the HTML preview and text tabs.

    ```
    <!--<[TOC]>-->
    1. Level 1 heading
        1. Level 2 heading
    2. Another Level 1 heading
    ....
    ```

- [ ] Simulated Abbreviation support for parsers that don't support the abbreviation extension `*[Abbr]: Expanded Abbreviation`. This is automatically updated on save and expanded for the HTML preview and text tabs. The abbreviation definition will be wrapped in an html comment `<!--<*[Abbr]: Expanded Abbreviation>-->` occurrences of the abbreviated text will be replaced by a comment tag followed by an anchor link and collapsed to just the abbreviated text:

    ```
    <!--<[ABBR]>--><a href="#" title="Expanded Abbreviation" style="text-decoration: none">Abbr</a>
    ```

