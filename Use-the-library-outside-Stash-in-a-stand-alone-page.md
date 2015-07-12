--- work in progress ---

The git-fow-vis library was designed to be hosted inside Atlassian Stash, but I tried to keep all dependencies on Stash functionality pluggable. The library is called with an options objects. The default implementation for all options is suitable for Stash, but by overriding a few of them, you can run the library anywhere you like. In this tutorial, I'll show how to create a static HTML page showing a hardcoded set of commits.

