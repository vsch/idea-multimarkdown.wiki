Have a button for `Paste Jira as Markdown` and `Copy Markdown as Jira`

Add auto detection that the pasted text is Jira and offer auto conversion.

Here is what I am considering for conversion (two way conversion):

1. Headers (`h1.`, ... `h6.`)
2. Text effects:
    - `*strong*` to `**strong**`
    - `_emphasis_` to `*emphasis*` or `_emphasis_`
    - `-deleted-` to `~~strikeout~~`
    - `{{monospaced}}` to <code>\`code\`</code>
    - `bq.` to `> block quote`
3. Elements
    - `{quote}` to `> block quote`
    - `----` to thematic break ie. HRule `---`
    - the `--` and `---` don't need conversion since `Smarts` extension does it automatically
    - Links `[url]` and `[label|url]` to `[]()`
    - anchors `{anchor:anchorName}` are a problem, not converted for now
    - Images `!url!` and `!url|ignored!` to `![]()`
4. Lists    
    - all nested bullet and numbered list
5. Tables
    - `||header||...||` to `|header|...|` and `|----|-...-|`
    - `|column|...|` as is
6. Other block elements
    - `{noformat}` to verbatim indented code
    - `{code:lang|ignored}...{code}` `{code:title=File.ext|ignored}...{code}` to code fence with
      language determined by the extension of the file used in the `title=` or just the lang
      part.
7. Special characters
    - escape special Jira characters: `{`, `}`
    - optionally convert graphical emoticons to Emoji shortcuts where possible. Left as is where
      no conversion exists.

        ![Jira emoticons](https://github.com/vsch/idea-multimarkdown/raw/master/assets/images/faq/jira/Jira_emoticons.png)

        | Jira | Emoji Icon           | Emoji Shortcut         | Jira      | Emoji Icon                | Emoji Shortcut              |
        |------|----------------------|------------------------|-----------|---------------------------|-----------------------------|
        | :)   | :smile:              | `:smile:`              | (+)       | :heavy_plus_sign:         | `:heavy_plus_sign:`         |
        | :(   | :frowning:           | `:frowning:`           | (-)       | :heavy_minus_sign:        | `:heavy_minus_sign:`        |
        | :P   | :stuck_out_tongue:   | `:stuck_out_tongue:`   | (?)       | :question:                | `:question:`                |
        | :D   | :grinning:           | `:grinning:`           | (on)      | :bulb:                    | `:bulb:`                    |
        | ;)   | :wink:               | `:wink:`               | (off)     | ::                        | `::`                        |
        | (y)  | :thumbsup:           | `:thumbsup:`           | (\*)      | :star:                    | `:star:`                    |
        | (n)  | :thumbsdown:         | `:thumbsdown:`         | (\*r)     | ::                        | `::`                        |
        | (i)  | :information_source: | `:information_source:` | (\*g)     | ::                        | `::`                        |
        | (/)  | :white_check_mark:   | `:white_check_mark:`   | (\*b)     | ::                        | `::`                        |
        | (x)  | :x:                  | `:x:`                  | (\*y)     | :star:                    | `:star:`                    |
        | (!)  | :warning:            | `:warning:`            | (flag)    | :triangular_flag_on_post: | `:triangular_flag_on_post:` |
        |      |                      |                        | (flagoff) | :crossed_flags:           | `:crossed_flags:`           |

If you have a better mapping for emoji or have other suggestions post them here so I can add
them to the ToDo list.
