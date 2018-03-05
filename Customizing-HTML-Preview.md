Customizing the preview can be done by providing a custom CSS to use for the preview HTML page
and/or adding HTML code into the final preview page so you can control what you include and
where. No validation is done on the custom CSS or HTML you add so you will have to debug your
customizations. That can be made easier by including the FireBug Lite script in JavaFx preview.
The latter is only compatible with JavaFx WebView.

You can also create different rendering profiles and assign them based on scopes, allowing you
to control rendering profiles on a per file basis. [[Custom Rendering Profiles]] 

Stylesheet customization settings are found in Preferences on OS X and File/Settings on Windows
and Linux, <kbd>Languages & Frameworks > Markdown > Stylesheet</kbd>

![Screen Shot Settings Css](../raw/master/assets/images/faq/Screenshot_Stylesheet.png)

#### Scripts

If you have JavaFX browser based preview then these can be enabled to be included in the page
for the following effects:

* `Details tag opener`: will put all `<details>` tags into their `open` state. Useful when
  working on documents that contain these to allow seeing their content in the preview. Without
  this script the tags will revert to their closed state every time you modify the document and
  the preview is updated.
* `HighlightJS`: used for syntax highlighting fenced code and indented code elements without
  line numbers.
* `Prism.js`: used for syntax highlighting fenced code and indented code elements with line
  numbers. Note that experience has shown that it can affect rendering performance of JavaFX
  browser and with it the typing response in the editor.
* `FireBug Lite`: gives inspection capabilities to preview.
* `GitHub Collapse Markdown`: will convert all headers to collapsible sections based on header
  hierarchy. Currently marked as experimental because open/closed state information for headers
  is not persisted across preview updates causing all headers to start in their open state. In a
  future version open/closed state will be persisted making this script useful for working on
  large documents.

### HTML Generation

HTML customization settings are found in Markdown Navigator preferences in HTML Generator
section. It has several text editor boxes which let you insert custom HTML code in a particular
point in the generated HTML. The location of the insertion is shown in the form to make it
easier to decipher.

![Screen Shot Settings Html](../raw/master/assets/images/faq/Screenshot_Html.png)

The customization process and effort will depend on whether you are customizing
[Swing HTMLEditorKit Preview tab] or the new [JavaFX WebView Preview tab].

### JavaFX WebView Preview

The javaFX based preview tab is easier to customize because WebView is more compliant to current
HTML and CSS standards. It also includes JavaScript so the customization spectrum is much wider.

Since the JavaFX based preview is highly compatible with a browser, the most comfortable way to
tweak the CSS is to select the `Show HTML Text used for rendering` preview option
![html modified icon]. This will allow you to copy the generated HTML text to an HTML file and
use the browser for previewing. When you are satisfied with the results you can copy the final
Custom CSS text into the Custom CSS Text field or save it to a file and use the Custom CSS URL
to load your file.

[Adobe Brackets] editor will allow you to preview live changes, edit css attributes right in the
HTML page. It will also show you live preview of selector changes in the CSS which makes it
easier to debug your CSS.

#### JavaFX WebView debugging with Google Chrome Dev Tools 

Starting with version 2.5.0, enhanced plugin has [JavaFx WebView Debugger] for Google Chrome Dev
Tools integrated into the preview window for comfortable JavaFX WebView debugging of scripts,
HTML and CSS.

##### Disclaimer

:warning: WebView debugging with Chrome Dev Tools is implemented using the undocumented WebView 
debugger interface which has been known to cause application crashes under some conditions. Its
stability is highly dependent on the OS and JDK version used in your system. To try out the
debugging of JavaFX WebView on your system, outside the IDE environment you can use the
[Web View Debug Sample] jar file and get a preview of the debugging experience.

**Note** Default system JDK may differ from the one used by the IDE, which can be configured
separately and can use a bundled JDK implementation.
 
:warning: To eliminate the risk of loosing unsaved work, it is recommended that Preview
debugging be first tried in a separate IDE instance to make sure it is stable on your system.
When WebView crashes it tends to take the whole application with it. No warnings, no messages,
no goodbyes.

##### Enabling Debugging

To enable debugging you need to enable debugging in Languages & Frameworks > Markdown > Debug:

![debug-settings](img/debug-settings.png)

* Enable JavaFX Preview Script Debugging: enable to see the debug related buttons in the preview toolbar.
* JavaFX Preview Resource URL: url to use for page and resources used by the preview. Without
  debugging, the page content is passed to WebView as a string. For debugging a URL is needed to
  allow access to scripts and stylesheets. Use `file://` based URL and point it to a directory
  where a copy of the preview resources and generated HTML pages are located.
  
  If you have a web server on localhost then you can also use a public sub-directory for this
  purpose.
* Use page serial query param: WebView caches remote resources and uses the cached version for
  all subsequent rendering. When the resource content changes these will not be reflected in the
  page. To make WebView reload the resource a query parameter is appended to its URL and
  incremented every time a file change is detected. This only works for files which are
  monitored by the IDE. Effectively they need to be in a directory marked as source, test or
  resource roots.
* JavaFX Preview Resource Dir: directory in the file system corresponding to the resource URL
  directory above.
* JavaFX Preview Debugger Port: configures which port to use for the web-socket server used with
  Chrome Dev Tools connection

Once debugging is enabled in settings, you can use the Debug On button:
![debug-on-button](img/debug-on-button.png) to start/stop web socket server for individual
markdown documents. If you need to debug start up scripts in the document body, you can use the
reload and pause button ![debug-reload-pause](img/debug-reload-pause.png) to pause execution on
the first executable script in the body of the page.

Start server action will copy the Debug URL for Chrome Dev Tools to the clipboard. Open Google
Chrome and paste this URL into the address bar. It also pops-up a notification balloon with an
action to `Launch Chrome Browser`:

![debug-on-balloon](img/debug-on-balloon.png)

Launching Chrome Browser will launch the default browser which is configured in the IDE and 
bring up the instruction page:

> #### Debug URL was copied to the clipboard.
> 
> #### Paste it into the address bar and hit <kbd>ENTER</kbd> to debug
> 
> **If you get "This site can't be reached" error**
> 
> 
> * Delete the trailing **`/?#`** of the URL and Hit <kbd>ENTER</kbd>
> * You should see the debugging tools initialized.
> * Now paste the full URL into the address bar and hit <kbd>ENTER</kbd>
> 
> This is only required to be done once, until you quit Chrome.
> 
> Only the first debug session cannot use **`/?...`** query parameters after the `ws` parameter.

**NOTE** Occasionally, WebView debugger and Chrome Dev Tools do get out of sync and the only way
to restore harmony is to re-open the markdown file to get a new WebView instance and
re-establish a new connection to Dev Tools.

**NOTE** Sometimes the shutdown process of the web-socket server fails to release the port and
attempts to start it again will result in `Server address is in use` error. 

![debug-start-failed](img/debug-start-failed.png)

Use the links in the
Notification balloon to increment/decrement the port and retry the operation rather than wait
for the address to be released.

[Javafx Web View Debugger Readme]: https://github.com/vsch/Javafx-WebView-Debugger/blob/master/README.md
[Web View Debug Sample]: https://github.com/vsch/WebViewDebugSample
[JavaFx WebView Debugger]: https://github.com/vsch/Javafx-WebView-Debugger
[Markdown Navigator]: http://vladsch.com/product/markdown-navigator 
[WebViewDebugSample.jar]: https://github.com/vsch/WebViewDebugSample/raw/master/WebViewDebugSample.jar

### Swing HTMLEditorKit Preview

Customizing Swing HTMLEditorKit preview is more difficult. Many common and expected attributes
are not supported and the only workaround that I found was to post process the generated HTML
before passing it for rendering. That said, colors in the old preview can be easily customized.

This preview is not compatible with any browser. Browsers will render what Swing preview renders
without much effort and usually identical results. The reverse will not hold and the only way to
preview accurate results is to apply your changes and see what they look like in the preview.

The easiest way to customize the style sheet for Swing browser is to export HTML of a sample
markdown file and enable `Split Preview for HTML Documents` in Markdown settings and use Swing
as the preview browser you will be able to see a preview of the current HTML and styles
contained in the document. You can tweak the style and see if you get the desired results in the
preview.

:warning: Swing preview parses the document for `<link href="">` that include `.css` files and
loads them into the EditorKit as stylesheets. If none are found in then it is assumed that
default stylesheets provided by the plugin should be used. If you do not want this you should
include a link to an empty css file.

[Adobe Brackets]: http://brackets.io/
[JavaFX WebView Preview tab]: #javafx-webview-preview
[Swing HTMLEditorKit Preview tab]: #swing-htmleditorkit-preview
[html modified icon]: ../raw/master/resources/icons/layout/Html_modified%402x.png

