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

If working from a git repo go to the _ProjectTemplates\VisualStudio11.MonoGame.2.5\VS11MGWindowsMetroTemplate_ folder and zip the contents of that folder.  It is important that the zip when unzipped only includes the content and not the folder itself.

Copy the zip to your _Documents\Visual Studio 11\Templates\ProjectTemplates\Visual C#_ folder and restart VisualStudio11.

## Create A New Project
Open VisualStudio11 and create a new "MonoGame Metro Application For Windows" C# project.

If you're working from a local clone of the MonoGame repository then be sure to add the _MonoGame.Framework/MonoGame.Framework.Windows8.csproj_ to your solution so that it can be built and referenced from your game project.

You should now be able to build and run the new game app.