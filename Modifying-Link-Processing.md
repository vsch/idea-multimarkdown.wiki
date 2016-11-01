In the enhanced edition you can define link transformation for non-GitHub link processing logic
by replacing the markdown link text prior to resolving the target.

Similarly, to allow completions and other plugin assisted link addresses to reflect the
non-GitHub link processing for the file, you can define transformation from GitHub to non-GitHub
link text.

By using scope based rendering you can customize how links are processed based on IDE defined
scopes.

![Screenshot Link Map Settings](../raw/master/assets/images/faq/Screenshot_LinkMap_Settings.png) 

#### Markdown link resolution 

The first table lists patterns applied to markdown link address text before trying to resolve
the target file. These patterns will be searched in the the order provided and the first match
will be applied.

#### Markdown link generation 

The second table lists patterns applied to link address text before applying it to a markdown
link address. This happens during completions, intentions and annotation quick fixes. These
patterns will be searched in the the order provided and the first match will be applied. 

