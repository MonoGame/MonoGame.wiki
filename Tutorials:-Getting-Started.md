[[Back to Tutorials Page|Tutorials]]

## Introduction

Since the 3.0 release of MonoGame it is a lot easier to get started if you don't want to get the source code and mess around with Git. 

The required software depends on the operating system you are using, so we'll go though the required software for each development OS we support.

### Windows

To develop on a Windows box you will need at a minimum

* Visual Studio 2010 Express or better or MonoDevelop/Xamarin Studio
* MonoGame 3.0.1
* OpenAL

If your version of Visual Studio supports the NuGet package manager and you don't want to install MonoGame and OpenAL, you can add them to your project as packages instead.

As of version 3.0.1, MonoGame has not fully implemented the XNA content pipeline. So, if you want to compile content into .xnb format or you want to use custom shaders, you will need to install XNA 4.0 Game Studio. You can compile content into .xnb format using the Windows Phone SDKs instead of XNA, but the Windows Phone SDKs do not support custom shaders.

If you want to target Windows RT or Windows Phone 8 you will need

* Visual Studio 2012 for Windows 8 or Better
* Windows Phone 8 SDK

### Mac OS

To develop on a Mac you will need

* MonoDevelop
* Xamarin Studio
* MonoMac

If you are targeting Android or iOS you will need 

* MonoTouch from Xamarin
* Mono for Android from Xamarin

For iOS development there is currently a requirement that all .xnb textures be put through our content processor so you will need a Windows Box to do that. The Team is working on a cross platform content pipeline but it is not ready for release yet.

### Linux

If you are a Linux developer you will be pleased to know that we do support Linux, but at the moment our testing is limited to Ubuntu. If you are using a different distribution then you will need to translate any Ubuntu specific commands into the appropriate ones for your distribution. 

* MonoDevelop

For more information, see [[Getting Started on Linux|Tutorials: Getting Started on Linux]].

[[Back to Tutorials Page|Tutorials]]