[[Tutorials|Back to Tutorials Page]]
== Introduction ==

This page gives an introduction for how to get started with MonoGame on Linux. The following steps are covered:

# Getting and installing the required packages
# Setting up an application with MonoGame (stable)
# Downloading an compiling the latest source files for MonoGame (develop3d)
# Setting up an application with MonoGame (develop3d)
# Updating the source files

These steps are demonstrated on a Linux Mint 13 machine. While they will be very similar on any other Ubuntu based OS, there may be more significant differences with other distributions of Linux.

== Required Packages ==
The following packages are needed for setting up a MonoGame application with the current version of MonoGame
* monodevelop
* monogame on Arch Linux AUR (monodevelop-monogame on Mint 13)
In addition, for compiling the latest sources, we will also be using
* monodevelop-versioncontrol

The easiest way to install these packages is by using your package manager. This will also ensure that any required dependencies are installed along with them. If you are not using your package manager to download and install MonoGame, note that you will also require OpenTK which can be downloaded directly from the official website at http://www.opentk.com

In order to install the required packages:

    sudo apt-get install libmonogame-cil-dev monodevelop-monogame

We are now ready to start MonoDevelop and create our first application with MonoGame.

== Creating a MonoGame Application (stable version) ==

#Launch MonoDevelop either from your Mint/Ubuntu menu or by typing <tt>monodevelop</tt> into a terminal.
#Create a new project, or ''solution'', by choosing ''File -> New -> Solution'' from the drop-down menus.
#If you have used your package manager for installation, you will find that there already is a template available for MonoGame solutions under Linux: ''C# -> MonoGame -> MonoGame Linux Application''.
#Select a suitable name and location for your solution, press ''Forward'', and choose ''OK'' on the following dialogue.

You now have a working solution already set up with the required references for a MonoGame application to work. In principle you can compile and run the application as is. However, you may want to set

<code>graphics.IsFullScreen = false</code>

while familiarising yourself with the IDE.

To launch the application, press ''F5'' or select ''Run -> Start Debugging''.

== Getting and Building the Latest Sources (develop3d) ==

We will be using the Version Control plugin of MonoDevelop as a convenient way to download the latest MonoGame sources.

#From the drop-down menu select ''Version Control -> Checkout''.
#Enter the path to the MonoGame git repository into the ''Url'' field (<tt>git://github.com/mono/MonoGame.git</tt>) and choose a target directory for the files to be checked out into. Press ''OK''.
#Open a terminal and cd to the directory where you've cloned the MonoGame repository.
#To genereate the MonoDevelop project/solution simply type <tt>mono Protobuild.exe</tt>.
#Open the MonoGame Linux solution of MonoGame by choosing ''File -> Open'' and selecting the <tt>MonoGame.Framework.Linux.sln</tt> in the target location specified by you during checkout.
#Set the ''Active Configuration'' drop-down box from <tt>Debug|x86</tt> to <tt>Release|x86</tt> and build the complete solution by hitting ''F8'' or selecting ''Build -> Build All''.
#If there are no errors, you have successfully built the MonoGame <tt>.dll</tt> files. You can now go on and include them in your project. How this step works is described in the next part. 

== Creating a MonoGame Application (develop3d version) ==

Creating a MonoGame solution using the current develop3d version works almost the same way as creating one that is using the stable version. The only difference is that we exchange the <tt>.dll</tt> files that are used with those of the develop3d version which we have compiled in the previous step.

# Create a new solution from the ''MonoGame Linux Application'' template as [[Tutorials:Getting-Started-Guide-Linux#wiki-Creating_a_MonoGame_Application_stable_version|shown previously]].
# In order to exchange the <tt>.dll</tt> files, we need to adjust the respective references to these files. To do so, right-click on the ''References'' item in the solution tree and select ''Edit References'', or choose ''Project -> Edit References'' from the drop-down menu.
# Delete the following items from the list
#* MonoGame.Framework.Linux
#* Lidgren.Network
#* Tao.Sdl 
# Replace them with the ones we compiled previously by choosing the ''.Net Assembly'' tab, browsing into your <tt>MonoGame.Framework/bin/Release/</tt> folder and adding the <tt>.dll</tt> files found therein.

Your solution is now using the <tt>.dll</tt> files from the develop3d version of MonoGame.

== Keeping the Sources Up-to-date ==

You can use the Version Control plugin of MonoDevelop to keep up-to-date with the latest changes in the develop3d version of MonoGame. 

#Open the <tt>MonoGame.Framework.Linux.sln</tt>
#Choose ''Version Control -> Update Solution'' from the drop-down menu. Doing so will update the solution to the latest one available from the repository.
#In order for your own application to use that latest version, build the MonoGame solution once more.

Updating the references in your application is not necessary, as MonoDevelop will find the new <tt>.dll</tt> files in the same place as before.



[[Tutorials|Back to Tutorials Page]]