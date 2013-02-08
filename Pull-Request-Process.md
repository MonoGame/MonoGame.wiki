## Pull Request Process

When a Pull Request is submitted one of the core developers will need to review it to ensure it meets the requirements of the project. There may be some discussion as to the best way to do a particular fix, don't get discouraged by this though, this kind of review makes the project better and helps to stop minor problems creeping in. Try to keep the number of changes in you PR small, the best way to do this is to create a branch in you fork for that particular features you are working on. 

As part of the process the core team will use the mgbot ([MonoGame Build Bot](https://github.com/mgbot)) to test your pull request against the current codebase. This process will merge your changes into a local copy of the main project and build it against all the platforms that we support, this will highlight any build errors that might not be picked up if someone is testing for one particular platform. 

As some point it will also run unit tests against the code and report any regressions. 



## MGBot

We have an automated build system in place which is based on Jenkins, it has a number of plugins which allow it to integrate into github and IRC. 

## GitHub Intrgration

When a new PR is submitted to the project the mgbot will place a comment

**_"Can one of the admins verify this patch?"_**

in the PR. This is to notify the core team members that a new PR is available and that it needs testing. 
One of the core developers will then add a command

**_@mgbot test_**

This tells the build system to a test build of that PR, it might take a while to complete, you will see a yellow banner at the top of the github page while this is in progress. 

![Testing a Pull Request](https://raw.github.com/wiki/mono/MonoGame/Images/PRTesting.png)

If it works and the build is ok this banner will go green like this

![Testing a Pull Request](https://raw.github.com/wiki/mono/MonoGame/Images/PRGood.png)

if not it will go grey. If it does fail a link is available for you to see what caused the issue. 

Once a build is ok and everyone is happy with the PR till will be merged. Sometimes other PR's cause conflicts in other PR's when merged, if this happens you will need to re-sync your fork/branch with the upstream repository and push those changes to your branch (once you fix any issues). This will start the process again. 

## IRC Integration

MGBOT also sits in the [#MonoGame IRC channel](https://github.com/mono/MonoGame/wiki/FAQs#wiki-Where_is_the_IRC_channel) and performs builds on demand. 

To get help on the mgbot you can use

_**!mgbot help**_

This will give you the list of commands available. 

To build the main develop3d job you can issue the command

_**!mgbot build develop3d**_

it will schedule the build and report back the results. 

To build a specific PR you can use

_**!mgbot build BuildPR sha1=origion/pr/<id>/head**_

where <id> is the number of the pull request. 