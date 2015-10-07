
- [ ] [[PsiParser Todo List]] Issue #12

- [ ] Proper Color Inheritance Issue #8
    - [ ] Headers from constant (looks fine in dark themes at least)
    - [ ] Escaped symbols can be inherited from valid escape symbols 
    - [ ] Also links and images can be inherited from links
    - [ ] HTML parts can be inherited from strings
    
- [ ] Fix spell checking, it is not working.     
    
- [ ] Separate old preview CSS into Colors and Layout as for JavaFX one so it is easier to maintain and customize. 


#### Features to be included in licensed version:

- [ ] Add header and footer HTML page custom text, with options to replace existing or include above or below existing. So that greater user customizations can be achieved.

- [ ] Add validation of a links to anchor links and set class to "absent" for those whose target anchor is missing  

- [ ] Add option to have the HTML page served by embedded server, so that firebug-lite can be used for debugging embedded js scripts and have greater inspection capabilities. Implement a server to serve pages out of memory or resource files. Files will be submitted by HTML Preview tabs based on instance and server will return a URL that uniquely identifies the page, css, fonts, etc. to be provided to JavaFx WebView.

- [ ] match GitHub's automatic anchor generation

Far off into the future features:

- [ ] For wiki pages show completion % and progress bar in the title based on how many of the contained task items are commplete. 

