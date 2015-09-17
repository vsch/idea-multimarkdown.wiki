
JavaFx WebView preview requires JDK 1.8 that includes `jfxrt.jar` in the jdk's `lib/ext` directory, which is its standard location. 

If `jfxrt.jar` is not found or the plugin cannot create the new editor class due to errors, it will fall back to using the `JEditorPane` with `HTMLEditorKit` preview. It will also check the `Use Old Preview` option in <kbd>Settings > Other Settings > MultiMarkdown</kbd> so that it does not bother with the extra checks next time you open a project.

If you change the boot JDK, see [[Changing Boot JDK]] for instructions, and want the plugin to use the new preview, deselect the `User Old Preview` in <kbd>Settings > Other Settings > MultiMarkdown</kbd>.

![example image](img/settings-use-old-preview.png)
