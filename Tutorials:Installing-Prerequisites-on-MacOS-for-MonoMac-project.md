These are the installation steps you have to take if you want to port over your Windows XNA Game to MacOS using MonoGame + MonoMac

1. Download the complete XCode developer toolset for Mac, Iphone and Ipad. The best place to get it is from
https://developer.apple.com/downloads/index.action
<br/>-In the downloads search bar, all the way on the left, type in XCode, then download the .dmg file for the latest version of XCode toolset which at this time is XCode 4.1 for Lion (3.1 gigs) and XCode 4.1 for Snow Leopard (4.6 gigs). This will ensure you have all the tools necessary, like Icon Composer and PackageMaker, to complete your project.
<br/>-Double click the .dmg file once it's been downloaded and install with all default settings.

2. Go to http://monodevelop.com/
<br/>-From main page click on Download button->Choose MacOSX
<br/>-At the time of this writing the lastest stable version is MonoDevelop 2.8.2 so download that package (.dmg file) and if you see any other required packages, which as of right now is Mono 2.10.5 + GTK#, click on the download link, you will be taken to a new page.
<br/>-"Select Platform:" MacOSX
<br/>-"Download Mono for MacOSX:" Click on the SDK link and download that .dmg file

3. Install the MonoFramework by double clicking on the .dmg file which right now is 
MonoFramework-MDK-2.10.6_1.macos10.xamarin.x86.dmg
<br/>-This launches installer, leave all default values, keep hitting Continue button then finally Install button, close when done.

4. Install MonoDevelop by double clicking it's .dmg file which right now is MonoDevelop-2.8.2.dmg
<br/>-Drag MonoDevelop icon into applications. Hit replace if upgrading from an older version. Wait till it's finished processing then close that window.

5. Install the MonoMac plug in, by running MonoDevelop from Applications
<br/>-MonoDevelop Menu Item->Add-In Manager->Gallery Tab
<br/>-Make sure "All Repositories" is selected
<br/>-Expand "Mac Development"
<br/>-Highlight "MonoMac Development"
<br/>-Hit "Install"
<br/>-When it's installed, restart MonoDevelop
<br/>-To confirm that it's installed go to File->New->Solution->C#->MonoMac and you should see 3 MonoMac templates
<br/>-Close MonoDevelop

6. Download the MonoGame framework that you will eventually add to your project:
<br/>-Go to https://github.com/mono/MonoGame 
<br/>-All the way on the right it says "Current Branch:" make sure it says "master", if not, there is a dropdown box that should allow you to choose that. 
<br/>-There is a "Zip" button near the top, click on this and download it and unzip it