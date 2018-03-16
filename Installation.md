### Requirements

The plugin will work on a JetBrains product with minimum build of 143.2370, which is IDEA
15.0.6.

:warning: **Markdown plugins conflict with each other**. If you have more than one markdown
plugin installed then you need to make sure that **only one is enabled at a time**. The only
exception to this is **[GFM]** which provides a preview rendered by chromium browser engine and
markdown to HTML converted by GitHub. It does not provide any language based features that
create the conflict between other markdown plugins.

### Installation Procedure

You can install the plugin two different ways:

1. download the plugin from [IntelliJ Markdown Navigator plugin] page and install it from disk
   via Preferences \> Plugins and clicking on <kbd>Install plugin from disk... </kbd>

2. Go to Preferences \> Plugins and clicking on Browse Repositories...
   1. Select Markdown Navigator from the list of plugins. You can type 'markdown' into the
      search field to limit the list of plugins.
   2. In the right hand information panel click the install button
      ![Plugin Install Button](img/plugin-install-button.png).

3. Starting with versions 2018 of the IDE, JetBrains provided "Markdown Support" plugin is part
   of the IDE and cannot be uninstalled. It needs to be disabled, otherwise they will interfere
   with each other's operation.

4. Restart the IDE

5. You should see the Markdown Navigator document icon
   ![Markdown Document Icon](../raw/master/resources/icons/application/multimarkdown%402x.png)
   or the wiki page icon
   ![Wiki Page icon](../raw/master/resources/icons/application/wikimarkdown%402x.png) on all
   Markdown files in your project.

#### Choose Your Preview Type

Two HTML Preview options are available under Preferences on OS X and File/Settings on Windows
and Linux, <kbd>Languages & Settings \> Markdown</kbd>: Swing and JavaFx WebView based.

1. Swing based renderer is lightning fast, will run under JDK as early as 1.6 but its
   limitations make it impossible to get close to GitHub look and some of its elements look
   jagged on retina displays. That said, it will show the result but not exactly like GitHub.

2. JavaFx WebView based renderer is close to browser HTML, CSS and JavaScript implementation,
   retina aware. It does require that your IDE's boot JDK is 1.8.0u40 or later and it is more
   resource demanding. It does look good.

:warning: If you are running on JDK earlier than 1.8 you will need to change the boot JDK to get
JavaFX preview. Please refer to the [[Changing Boot JDK]] instructions. The latest IDEs, with
product numbers featuring year 2016 do not need additional steps to enable JavaFX preview.

:exclamation: If you installed the plugin but are experiencing problems getting the JavaFX
preview working please see the [JavaFX WebView HTML Preview Not Working] troubleshooting guide.

### Configuring the Plugin

Being a feature rich plugin, Markdown Navigator has many configuration options to customize its
behavior for your use. You can find the various configuration options by category and related
functionality in Preferences on OS X and settings on Windows/Linux under <kbd>Languages &
Frameworks \> Markdown</kbd> section. Please review a brief description of configuration
categories in the [Configuration Settings](#configuration-settings) section.

#### Entering Your License Code

If you have an Markdown Navigator license then you should enter it into the **License
Information** text box or use the <kbd>Load License from vladsch.com</kbd> button to open a
dialog box that will allow you to enter your licensee e-mail and name then proceed to download
it from the vladsch.com server.

![Screenshot License Fetch](../raw/master/assets/images/faq/Screenshot_License_fetch.png)

:exclamation: You can set a license password on your license by logging into your
[vladsch.com](https://vladsch.com/user) account setting the password for your license in the
license list. If you have not set a license password then you should leave the password text box
empty.

#### Choosing an Update Channel

Default settings will use the official, stable plugin release channel. If you want to get
updates before they are officially releases you can select the _Patch Release_ option in the
`Check updates for:` drop down list box. Latest bug fix and development releases can be
accessed via _Early Access Program_ option.

#### Selecting Rendering Browser

Default renderer is Swing which works on all IDE, JDK and OS combinations. If JavaFX WebView is
available, you will be prompted to switch to it or to disable the notification. To manually
switch the rendering browser use the _Rendering Browser_ drop down list box in `Preview`
settings and select JavaFX WebView.

#### Configuration Settings

The screen image shows all the sections in preferences or settings, depending on your platform,
that contain Markdown Navigator configuration items, with other sections removed from the image
for brevity:

![Screenshot Main Unlicensed](../raw/master/assets/images/faq/Screenshot_Main_unlicensed.png)

1. Keymap - Assign shortcuts to plugin actions
2. Code Folding - Fold by default settings
3. Colors & Fonts \> Markdown - syntax highlighting color settings
4. [[Code Style \> Markdown|Document Format Settings]] - wrap on typing, right margin, smart
   edit settings and element formatting styles.
5. Live Templates - Markdown template group contains the default live templates included in the
   plugin
6. Intentions - Markdown group contains the intention actions provided by the plugin. Individual
   intentions can be disabled here.
7. Languages & Frameworks \> Markdown - contains the main settings for the update channel
   selection, preview, [[application-settings|Application Settings]] and licensing divided into
   subsections:
   1. [[Preview|Preview Settings]] - Preview browser and options.
   2. [[Parser|Parser Settings]] - Markdown parser extensions and option
   3. [[Stylesheet|Stylesheet Settings]] - Preview stylesheet options and customizations.
   4. [[HTML Generation|Html Generation Settings]] - Preview HTML generation customizations.
   5. [[HTML Export|Html Export Settings]] - Optional exporting of generated HTML.
   6. [[Link Map|Link Map Settings]] - Link modification for non-GitHub link resolution.
   7. [[Rendering|Rendering Profiles Settings]] - Scope based rendering configuration.
   8. [[Profiles|Rendering Profiles Settings]] - Rendering profiles for use in scope based
      rendering.
   9. [[Debug|Debug Settings]] - JavaFx Debug settings and other debugging and development
      options.
   10. [[Notice|Notices Settings]] - Copyright notices for libraries and code used by the
       plugin.

[GFM]: https://plugins.jetbrains.com/plugin/7701?pr=
[IntelliJ Markdown Navigator plugin]: https://plugins.jetbrains.com/plugin?pr=&pluginId=7896
[JavaFX WebView HTML Preview Not Working]: Troubleshooting-Common-Problems#javafx-webview-html-preview-not-working

