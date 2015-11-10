Customizing the preview can be done by providing a custom CSS to use for the preview HTML page.

The customization process and effort will depend on whether you are customizing the old, [Swing HTMLEditorKit Preview tab](#swing-htmleditorkit-preview-tab) or the new [JavaFX WebView Preview tab](#javafx-webview-preview-tab).

### JavaFX WebView Preview tab

The javaFX based preview tab is easier to customize because WebView is more compliant to the HTML, CSS and it includes JavaScript. Additionally, the CSS was split into: colors, layout and . You can include any, all or none of these in your custom CSS. If you include all then you will have full control over the presentation. If you include none then you override just a attributes. 

Go to <kbd>Preferences > Other Settings > MultiMarkdown > CSS Options</kbd> and select the 'Use Custom CSS' checkbox. 

To load internal CSS copy to customize: Select the combination of Includes Colors, Includes Layout, Includes Hljs CSS and click on the `Load Internal CSS` button. The current color scheme selection (combo box or list for older IDEs) will determine which internal CSS is loaded. If the setting is `Application UI` then your application appearance scheme will determine the loaded CSS.  

Additionally, if your custom CSS does not include full colors or full highlight.js CSS then the current color scheme selection will determine which stylesheets get loaded along with your customizations.

Modify the CSS and apply or click OK.

Since the JavaFX based preview is highly compatible with a browser, the most comfortable way to tweak the CSS is to enable the `Show HTML Text` option in settings and the `Show Modified Text` option. This will allow you to copy the generated HTML text to an HTML file and use the browser for previewing. When you are satisfied with the results you can copy the final Custom CSS text into the Custom CSS Editor field in settings and apply.  

You can also use [Adobe Brackets](http://brackets.io/) editor which will allow you to preview live changes, edit css attributes right in the HTML page. It will also show you live preview of selector changes in the CSS which makes it easier to debug your CSS.

### Swing HTMLEditorKit Preview tab

Customizing the swing HTMLEditorKit preview tab can be done is more difficult. Many common and expected attributes are not supported and the only workaround that I found was to post process the generated HTML before passing it to the control for rendering. That said, colors in the old preview can be easily customized.

Go to <kbd>Preferences > Other Settings > MultiMarkdown > CSS Options</kbd> and select the 'Use Custom CSS' checkbox. 

To load internal CSS copy to customize: click on the `Load Internal CSS` button. The current color scheme selection (combo box or list for older IDEs) will determine which internal CSS is loaded. If the setting is `Application UI` then your application appearance scheme will determine the loaded CSS.    

This preview tab is not compatible with any browser and the only way to preview accurate results is to apply your changes and see what they look like.
