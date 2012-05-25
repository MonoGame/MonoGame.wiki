## Setup MonoGame3
### Install Packages
**There are currently no installation packages for MonoGame 3.x**

### Github
If you plan to contribute back to MonoGame you should work from a fork of the _develop3d_ repository:

  https://github.com/mono/MonoGame/tree/develop3d

You will find the [instructions here](http://help.github.com/fork-a-repo/) on how to fork a repo and clone a local copy.

Be sure to do a _git submodule init_ to your local repo to get the 3rd-party libs.

## Add Project Templates
If you used an install package the templates for VisualStudio were added for you.

Install the VS11 template from the ProjectTemplates folder.

## Create A New Project
Open VisualStudio11 and create a new "MonoGame Metro Application For Windows" C# project.

If you're working from a local clone of the MonoGame repository then be sure to add the _MonoGame.Framework/MonoGame.Framework.Windows8.csproj_ to your solution so that it can be built and referenced from your game project.

You should not be able to build and run.