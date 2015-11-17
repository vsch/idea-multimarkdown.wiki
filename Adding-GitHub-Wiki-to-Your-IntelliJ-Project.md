
GitHub wiki pages can be added as a sub-module of the main project and you will then be able to maintain the wiki in the IDE and use the MultiMarkdown plugin for editing and previewing.

The IntelliJ IDE's commit and push will update your GitHub Wiki Pages. 

It also makes it easy to add images into your wiki repository which is not as comfortable as adding images to GitHub issues where you can just drag and drop them from your computer.

## Instructions 

1. If you don't already have a GitHub wiki for your project (this you do on GitHub):
    1. Enable wiki's in the project settings by clicking the settings tab ![settings tab image](img/github-settings-tab.png)
    2. Create the wiki by clicking on the wiki tab ![wiki tab image](img/github-wiki-tab.png) in your repository.
    3. Save the page.
    
2. Clone the wiki to a subdirectory of your project. The wiki URL is your project URL's with `.wiki.git` at the end. For example idea-markdown URL is <https://github.com/vsch/idea-multimarkdown> its wiki git repository is at `https://github.com/vsch/idea-multimarkdown.wiki.git`. I cloned it to the `idea-multimarkdown.wiki` subdirectory of the main project so that I can maintain these pages in the IDE using the plugin, while working on the plugin's source. 

    Name the subdirectory with a `.wiki` suffix. MultiMarkdown uses this marker to treat all Markdown files below as GitHub wiki pages and not regular Markdown files.  

3. You will now see the the wiki sub-module in your project. 
4. Add the wiki as a VCS sub-module to your IntelliJ IDE by going to <kbd>Preferences > Version Control</kbd>. IntelliJ is aptly named and it already detected an **Unregistered VCS Root** of the wiki subdirectory. Just click on the item for your wiki and then the <kbd>+</kbd> button at the bottom of the pane as in the image below:

    ![vcs-settings-add-submodule.png](img/vcs-settings-add-submodule.png) 
    
5. Make sure you have `GitHub syntax` check box selected in <kbd>Preferences > Other Settings > MultiMarkdown > Markdown Extensions</kbd>. GitHub's wiki links, with optional link text, have link text come before the link address in wiki links, which is reversed from Creole wiki link syntax. GitHub syntax is either `[[Link Text and Address]]` or `[[Link Text|Link Address]]`.

## Maintaining wiki in the IDE
             
You can now rename files, drop images from your desktop and add these images to your wiki. When you commit your changes your GitHub wiki will be updated. Any changes made on the GitHub site will need to be pulled into the wiki on your repository.            

In the plugin HTML Preview tab clicking on a Wiki Link for a file in your project will open the markdown file in the IDE so you can edit it or view it on the preview tab.

Links that are missing or incorrect, `[[Missing Page Link]]` will show up in the HTML Preview tab in red. Like this: [[Missing Page Link]]. They will also highlight as Unknown Symbol in the markdown text file. For example: ![missing-link.png](img/missing-link.png).          

### GitHub wiki link caveats

GitHub Wiki links with optional link text are the reverse of Creole's `[[Link text|Link address]]`. You can also append an anchor reference to the end of the link address via the `#`. If you get the order wrong an the link text resolves to a page then a quick fix will be offered to swap the text and address parts.

GitHub wiki link addresses cannot contain `/`, more accurately `/` will be changed to `-` in the rendered HTML href attribute. This means that you cannot put sub-directory references into the wiki links. All links resolve strictly by page name, even if these pages are located in sub-directories. This means that all your wiki pages must have unique names in order to be resolvable. Pages with duplicate names will resolve, as far as I can tell, to the first page, alphabetically sorted by relative path from the wiki home directory. This behaviour is duplicated by the plugin for GitHub wiki pages.

When you have duplicate matching pages you will get a warning annotation with some quick fixes to rename conflicting duplicate targets.

### Adding Images 

I found the easiest way to add images is to take a screenshot, then drag-drop-copy (by holding down (<kbd>Ctrl</kbd> or <kbd>⌘</kbd> depending on your OS) into the wiki sub-module right in the IDE and rename the file in the `Copy File` dialog that pops-up. 

Don't use the drag-drop-move from your desktop because the IDE will complain that the file is outside the project, which it is. Copy it instead, using drag-drop-copy if you want, and add it to source control. 

You can organize your images by creating an `img` sub-directory, for example, under your wiki folder in the IDE and moving all your images into it. Refer to these images from the wiki pages via the img markdown syntax `![alt text](img/image-file-name.png)`. Having the images in a separate directory will clean up the main wiki folder.

To refer to the image files in your wiki folder use the img markdown syntax. For example, for an image file named `image-file-name.png` located in `img` directory the link would be `![alt text](img/image-file-name.png)`. 

**NOTE** For the `Home` page you will need to include the full GitHub URL to images in your wiki. The `Home` page will not show any images that have a relative path, at least until GitHub fixes the bug. This means you need to use `http://` or `https://` prefix for all images on the home page. 

#### Moving images and updating references

If you want to move existing images from the root wiki folder then use the IDE's change in files feature and use Regular expression to rename all your image references. **Automatic changes to references for the moved images is only available in the enhanced version of the plugin**, which requires purchasing a license or getting a 30-day free trial. [idea-multimarkdown enhanced](http://vladsch.com/product/multimarkdown)  

To change all image references from the root wiki folder to the `img` sub-folder:

1. Select the wiki root folder of your project by clicking on it 
2. Use the menu <kbd>Edit > Find > Replace in path...</kbd> or the shortcut for this operation
3. Type `(\!\[.*\]\()([^: /]+)(\)` for `Text to find:` text box, only images whose link does not contain spaces ` `, colons `:` or slashes `/` will be changed. 
4. Type `$1img/$2$3` for `Replace with:` text box.  
5. Set other options as per image below and hit <kbd>Find</kbd>. 

![Replace in path dialog](img/rename-img-references.png)

### File Naming Convensions 

#### Page, Link address and text

The page title is the file name with dashes `-` changed to spaces and the `.md` extension removed. It is automatically added by GitHub so you should not have an H1 header on the page. The plugin at the moment does not do this but it soon will.  

You create links that refer to other pages by using the Wiki Link format: `[[Page Name]]`. GitHub converts this to a link to the HTML page of the markdown wiki page, with spaces changed to `-`. The plugin will automatically convert it to a markdown file reference, also with spaced changed to `-`.    

To reference anchor links in pages just add the # after the page name `[[Page Name#anchor-name]]` if you want the link text to be different from the page link add it after `|` in the wiki link, `[[Page Link Text|Page Name]]` or if it has an anchor `[[Page Link Text|Page Name#anchor-name]]`

Anchors are created automatically with spaces and non-alphanumeric characters changed `-` with consecutive dashes changed to a single one and all characters lowercase. GitHub is more fancy with its anchor naming and changes all non-alpha characters to -, keeping duplicates, and appending a numeric sequence to anchors that would otherwise be identical. matching GitHub's anchor generation is on the todo list. 

#### Custom Footer

If you want a custom footer for your wiki pages then create `_Footer.md` file in the root folder of your wiki and GitHub will use it as the custom footer for every page.

#### Custom Sidebar

If you want a custom sidebar for your wiki pages then create `_Sidebar.md` file in the root folder of your wiki and GitHub will use it as the custom sidebar for every page.

