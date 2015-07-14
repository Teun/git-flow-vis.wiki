The git-fow-vis library was designed to be hosted inside Atlassian Stash, but I tried to keep all dependencies on Stash functionality pluggable. The library is called with an options objects. The default implementation for all options is suitable for Stash, but by overriding a few of them, you can run the library anywhere you like. In this tutorial, I'll show how to create a static HTML page showing a hardcoded set of commits.

#### Dependencies
For the library to work, certain dependencies must already be loaded into the page (would be nice to use a dependency loader like require.js here, but for now, alas).

    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/2.1.4/jquery.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/d3/3.5.6/d3.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/moment.js/2.10.3/moment.min.js"></script>

These three are fairly common, widely used libraries. They are needed for git-flow-vis to work. 

#### Basics

    <script src="https://cdn.rawgit.com/Teun/git-flow-vis/master/Vis/Web/Scripts/gitflow-visualize.js"></script>

and 

    <div id="drawhere"></div>

The #drawhere div is the container for the whole graph. The content will be added from the script.

    <script>
        $(function () {
            var element = document.getElementById('drawhere');
            var options = {}; // we will expand this later
            GitFlowVisualize.draw(element, options);
        }
    </script>

If you load the page now, it remains completely white and the script will log the following to the console:

    Current URL doesn't look like my stash page


#### Using options

When hosted inside Atlassian Stash, the library knows where to find the appropriate data. But in this case, we'll have to provide that data ourselves. You can do this by adding a `dataCallback` function in the options. Its signature should be like this:

    var options = {
        dataCallback: function (done) { 
        window.setTimeout(function () { 
            done({/* hardcoded data */});
        }, 100);
    };

When the library initializes, it will make a call to this function to indicate that it is ready to receive data from the repository. This can be provided by passing it to the function `done()`. The data should be a structure like this:

    {
        branches: { values: [ /* references to all branches go here */  ] }
        ,tags: { values: [ /* references to all tags go here */ ] }
        ,commits: [ { values: [ /* commits */ ] }, { values: [ /* commits */ ] }]
    }

These structures reflect the responses the are returned from the REST APIs exposed by Stash. The `branches` and `tags` properties are very much alike. They have one property, called `values`, which contains an array. The commits collection however is a bit different. It is an array of objects, where each object has a `values` property with an array of commits. The reason for this structure is that it allows us to do multiple REST requests and pass all of the results to the library in one call. It is OK to have duplicates i these arrays (so a specific commit can occur multiple times, the library will deduplicate).

A commit object looks like this:

    { 
        "id": "c7c09e5378cae08a4c52107ba58c0318577cf557", 
        "displayId": "c7c09e5", 
        "author": { "emailAddress": "github@duynstee.com", "displayName": "Teun Duynstee"}, 
        "authorTimestamp": 1405595690000, 
        "message": "Merge branch 'release/r2'", 
        "parents": [
            { "id": "d3a4299520bc9e5b76ecec831553737982dd1b37", "displayId": "d3a4299" }, 
            { "id": "0aabee3cc5a668e1dffd3c464b18890caf98e6e9", "displayId": "0aabee3" }
        ] 
    } 

A few remarks: 

- the author's email address is also used for displaying an avatar (using gravatar)
- the timestamp is a Unix timestamp in milliseconds 
- the parent references are to other commits. In the example above, there are two parents (this indicates a merge commit)
- if parent commits exist in the data set, they will be drawn as such. If they are not present in the set, the library will try to load the incrementally using `moreDataCallback` (not described here) 

A reference looks like this:

    { "id": "refs/heads/master", "displayId": "master", "latestChangeset": "c7c09e5378cae08a4c52107ba58c0318577cf557"  }

Using these primitives, we can make a small hardcoded stand-alone example using 4 commits, 2 branches and a tag. It looks like this:

![](https://raw.githubusercontent.com/Teun/git-flow-vis/develop/Examples/standalone.png)

As you can see, it needs a bit of styling, which you can do by adding some CSS to the page. Also, the sample contains commits that have parent IDs that are not part of the commit. When we scroll, the library will call `moreDataCallback` to load more commits. This will give a javascript error, so we'd better add a stub for that:

    var moreDataCallback = function (from, done) {
        done(from, null);
    }
    var options = {
        dataCallback: dataCallback,
        moreDataCallback: moreDataCallback
    };


Check out the code here and see the [working example here](https://rawgit.com/Teun/git-flow-vis/master/Examples/standalone.html).  