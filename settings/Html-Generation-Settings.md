HTML customization settings are found in Markdown Navigator preferences in HTML Generator
section.

![Screen Shot Settings Html](../raw/master/assets/images/faq/Screenshot_Html.png)

* Image Handling
  * `Embed Images`, when selected embeds images as base64 encoded data
  * `Embed Remote Images`, when selected embeds remote image URLs, otherwise only local images
  * `Add query suffix to URI when image changes`, when selected adds an integer query param
    which is incremented when an image file in the project changes. Needed by JavaFX WebView
    browser to overcome it caching an image and not updating it when the file changes.

  :information_source: Versions prior to 3.0.xxx.79, only had options for `plantuml` and `math`
  fenced code block rendering. Later versions have options configured in
  [[Fenced Code Settings]]

  * <a id='plantuml-rendering'></a>`PlantUML Rendering`:
    * `Embedded Library` render diagram to temporary file using
      [plantuml.jar](http://plantuml.com/download)
    * `gravizo.com PNG` use link to Gravizo PNG rendering `https://g.gravizo.com/g?`
    * `gravizo.com SVG` use link to Gravizo SVG rendering `https://g.gravizo.com/svg?`
  * <a id='math-rendering'></a>`Math Rendering`:
    * `Katex` render diagrams using Katex JavaScript in the preview browser
    * `codecogs.com PNG` use link to CodeCogs PNG rendering
      `https://latex.codecogs.com/png.latex?`
    * `codecogs.com SVG` use link to CodeCogs SVG rendering
      `https://latex.codecogs.com/svg.latex?`
* Page Handling
  * `Add <!DOCTYPE html>`, when selected adds tag to top of document. :warning: Katex scripts
    require this tag or they will not work.
  * `Add page header`, when selected adds page box with file name
  * `Embed Stylesheet URL Content`, when selected embeds stylesheets instead of linking to them
  * `No <p> tags, use <br> to separate paragraphs`, when selected, text will not be wrapped in
    `<p>` tags and `<br>` will be used for paragraph separation.
* Text editor boxes let you insert custom HTML code for a particular point in the generated
  HTML. The location of the insertion is shown in the form to make it easier to see where the
  text will be inserted in the HTML document.

The customization process and effort will depend on whether you are customizing
[Swing HTMLEditorKit Preview], or the new [JavaFX WebView Preview].

## Fenced Code Diagram Rendering

Markdown Navigator Enhanced supports rendering diagram for contents of fenced code blocks based
on the info string (language) of the fenced code block. Since version `3.0.xxx.79`, fenced code
rendering configuration is managed in [[Fenced Code Settings]]

Fenced code blocks can be rendered as an image with the diagram text encoded in the URL.
Intentions to convert from fenced code to a markdown image element with an encoded URL and
vice-versa are also supported.

[JavaFX WebView Preview]: Customizing-HTML-Preview#javafx-webview-preview
[Swing HTMLEditorKit Preview]: Customizing-HTML-Preview#swing-htmleditorkit-preview
[ActDiag]: https://github.com/blockdiag/actdiag
[BlockDiag]: https://github.com/blockdiag/blockdiag
[C4 with PlantUML]: https://github.com/RicardoNiepel/C4-PlantUML
[Ditaa]: http://ditaa.sourceforge.net/
[Erd]: https://github.com/BurntSushi/erd
[GraphViz]: https://www.graphviz.org/
[Mermaid]: https://github.com/knsv/mermaid
[Nomnoml]: https://github.com/skanaar/nomnoml
[NwDiag]: https://github.com/blockdiag/nwdiag
[PlantUML]: https://github.com/plantuml/plantuml
[SeqDiag]: https://github.com/blockdiag/seqdiag
[Svgbob]: https://github.com/ivanceras/svgbob
[UMlet]: https://github.com/umlet/umlet
[Vega]: https://github.com/vega/vega
[Vega-Lite]: https://github.com/vega/vega-lite
[WaveDrom]: https://github.com/wavedrom/wavedrom

