In order for the links in the preview tab to resolve to corresponding files on GitHub the file must be under a git vcs root.

Multiple vcs roots are supported. A file is considered under the vcs root that is above it in the directory hierarchy. Files with status `UNKNOWN`, `IGNORED` and `ADDED` are considered not to have remote counterparts.  

The plugin reads the .git/config file searching for the remote origin URL. If one is found then this url is used to resolve files under this root. If the .git/config file is found but has no remote then no GitHub link resolution will be performed since these files don't have remote counterparts.

git sub-modules can also be located in the main project .git directory with a .git file in the sub-module's root directory containing the redirect for the sub-module under the parent .git directory. The plugin will read the .git file that contains a redirect for a sub-module and attempt to find the remote url in the config file there.

If you have setup the remote URL in the .git/config without a .git extension, the plugin will not recognize this repository as having a remote. Just make sure that your remote url in the .git/config or sub-module config file has a url with a .git extension and http: or https: protocol prefix.

For all files that don't have remote counterparts the links will resolve to local files. This includes files that were added but not yet committed.

Relative links from GitHub markdown documents in main the repository to wiki pages should be prefixed with `../../wiki` because the documents in the root of the main repository are located at `/blob/branch` and wiki pages are in `/wiki`. The same applies to issues, pulls, graphs, pulse. Relative links will resolve to the same pages as they would on GitHub using the same relative links.   

If you are clicking on a link that you expect to have a remote but a local file opens then the file does not resolve to a remote as far as the plugin is concerned. It could be because the remote origin has no URL that is an http: or https: protocol or it lacks a .git extension. Also the file should have been committed at least once so that it looses its `ADDED` status.   


