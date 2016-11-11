**Markdown Navigator** plugin provides **[Markdown] language support for [IntelliJ IDEA],
[RubyMine], [PhpStorm], [WebStorm], [PyCharm], [AppCode], [Android Studio] and [DataGrip].**

**You can download it on the [JetBrains plugin page].**

Previewing and syntax highlighting functionality is available in the Basic open source edition.
Advanced features used for creating and maintaining markdown documents such as split editor,
refactoring, find usages, validation, auto formatting and HTML page customizations only in the
Enhanced licensed version. 15-day free trial licenses are available from [Markdown Navigator]
page on my website.

The aim of this plugin is to be able to generate a preview that it is as close as possible to
how the page will look on GitHub but do it with more IntelliJ OpenAPI intelligence to make
editing and maintaining markdown documents easier. Developing with pleasure is only half the
job. Real projects need to be documented. This plugin wants to extend the pleasure principle to
the inevitable documentation part of the project.

GitHub may recognize variants of Markdown syntax that this plugin will not and vice versa. This
is due to the parser differences and the fact that GitHub has a few syntax modifications that
conflict with original Markdown spec. This plugin uses [pegdown] library by [sirthias] with a
few extensions added to make the rendering of GFM more faithful.

[[Enhanced Features]]

#### Table of Contents

[[Installation]]  
[[Document Format Options]]  
[[Adding a Table of Contents]]  
[[Adding GitHub Wiki to IntelliJ Project]]  
[[Customizing HTML Preview]]  
[[HTML Export]]  
[[Modifying Link Processing]]  
[[Changing Boot JDK]]  
[[Frequently Asked Questions]]  
[[Settings Affected by Plugin Name Change]]

#### Troubleshooting Common Problems

- [[Frequent Source of Problems: More than one Markdown plugin is enabled|Troubleshooting Common Problems#frequent-source-of-problems]]
- [[Markdown Documents Have Light Background Patches|Troubleshooting Common Problems#markdown-documents-have-light-background-patches]]
- [[JavaFX WebView HTML Preview Now Working|Troubleshooting Common Problems#javafx-webview-html-preview-not-working]]
- [[GitHub Links Do Not Work|Troubleshooting Common Problems#github-links-do-not-work]]
- [[IDE Crashes or Hangs After New Version of the Plugin Is Installed|Troubleshooting Common Problems#ide-crashes-or-hangs-after-new-version-of-the-plugin-is-installed]]

#### Screen Shots

![Screen Shot Source Preview Large](raw/master/assets/images/faq/ScreenShot_preview.png)

![Screen Shot Jfx Webview](raw/master/assets/images/faq/ScreenShot_jfx_webview.png)

![Screen Shot Preview Html](raw/master/assets/images/faq/ScreenShot_preview_html.png)

![Screenshot Colors and Fonts](raw/master/assets/images/faq/Screenshot_Colors_and_Fonts.png)

![Screenshot Main Licensed](raw/master/assets/images/faq/Screenshot_Main_licensed.png)

![Screenshot Parser](raw/master/assets/images/faq/Screenshot_Parser_Settings.png)

![Screenshot Stylesheet](raw/master/assets/images/faq/Screenshot_Stylesheet.png)

![Screenshot Html](raw/master/assets/images/faq/Screenshot_Html.png)

[Markdown]: http://daringfireball.net/projects/markdown
[IntelliJ IDEA]: http://www.jetbrains.com/idea
[RubyMine]: http://www.jetbrains.com/ruby
[PhpStorm]: http://www.jetbrains.com/phpstorm
[WebStorm]: http://www.jetbrains.com/webstorm
[PyCharm]: http://www.jetbrains.com/pycharm
[AppCode]: http://www.jetbrains.com/objc
[Android Studio]: http://developer.android.com/sdk/installing/studio.html
[DataGrip]: https://www.jetbrains.com/datagrip
[JetBrains plugin page]: https://plugins.jetbrains.com/plugin?pr=&pluginId=7896
[Markdown Navigator]: http://vladsch.com/product/markdown-navigator
[pegdown]: http://pegdown.org
[sirthias]: https://github.com/sirthias

