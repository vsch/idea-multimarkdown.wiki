
JavaFx WebView preview requires JDK 1.8 that includes `jfxrt.jar` in the JDK's `lib/ext` directory, which is its standard location. 

If `jfxrt.jar` is not found or the plugin cannot create the new editor class due to errors, it will fall back to using the `JEditorPane` with `HTMLEditorKit` preview. It will also check the `Use Old Preview` option in <kbd>Preferences > Other Settings > MultiMarkdown</kbd> so that it does not bother with the extra checks next time you open a project.

### `Use Old Preview` checkbox is checked, and disabled in settings

Version 1.1.7 of the plugin and later, the `Use Old Preview` is disabled if the creation of the new preview tab failed. It will remain disabled until the IntelliJ IDE build number changes or the Boot JDK changes, to prevent enabling the new preview with configurations that previously failed. 

If you change the boot JDK, see [[Changing Boot JDK]] for instructions, and want the plugin to use the new preview, deselect the `User Old Preview` in <kbd>Preferences > Other Settings > MultiMarkdown</kbd>.

![example image](img/settings-use-old-preview.png)
