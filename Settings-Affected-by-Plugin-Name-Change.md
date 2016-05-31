Starting with version 1.6.0 the plugin name was changed to Markdown Navigator to eliminate
confusion and name conflict with [Fletcher T. Penney's MultiMarkdown] project.

Most of your old settings will be automatically migrated. The following changes to settings and
options were made:

1. Language name has changed to `Markdown` from `MultiMarkdown`.
2. Plugin name has changed to `Markdown Navigator` from `idea-multimarkdown`
3. Local settings file changed to `markdown_navigator.local.xml` from `multimarkdown.local.xml`
4. Shared settings file changed to `markdown_navigator.shared.xml` from
   `multimarkdown.shared.xml`
5. Color attribute key prefix changed to `MARKDOWN_NAVIGATOR.` from `MULTIMARKDOWN.`. Old color
   settings will be migrated to new keys for all schemes on start up. However, the files which
   store the color scheme settings will not be changed until you make a change to any scheme
   causing them to be saved. Unless you are manipulating these files outside the IDE mechanism
   you need not worry about this detail.
6. Live Template group changed to `Markdown` from `MultiMarkdown`. The renaming happens the
   first time you start the IDE with the new plugin. However, for that session you may see two
   `Markdown` groups in Live Templates. You can safely ignore this because only one group will
   be visible the next time you start the IDE.
7. All configuration sections were changed to `Markdown` from `MultiMarkdown`
8. Intention settings are not migrated. If you disabled some intentions in the `MultiMarkdown`
   group you will need to disable them again in the `Markdown` group.

[Fletcher T. Penney's MultiMarkdown]: http://fletcherpenney.net/multimarkdown/

