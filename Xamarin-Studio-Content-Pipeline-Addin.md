For those of you not working on a Windows machine, or not those not wanting to install XNA Game Studio. There is now an Addin for Xamarin Studio/MonoDevelop which will allow you to build certain content types on Windows and Mac. 

NOTE: You will need to latest MononDevelop 4.x for this to work on linux. Older versions are not supported because we rely on some of the newer features of MonoDevelop.

## Installing the Addin

Make sure you are running the latest stable Xamarin Studio (or MonoDevelop from Git)

1. Download the appropriate Addin for your operating system 
    * Mac - [MonoDevelop.MonoGameContent_3.0.0.mpack](http://build.monogame.net/job/develop-mac/lastSuccessfulBuild/artifact/IDE/MonoDevelop/MonoDevelop.MonoGameContent_3.0.0.mpack)
    * Windows - [MonoDevelop.MonoGameContent_3.0.0.mpack](http://build.monogame.net/job/develop-win/lastSuccessfulBuild/artifact/IDE/MonoDevelop/Windows/MonoDevelop.MonoGameContent_3.0.0.mpack)
    * Linux - [MonoDevelop.MonoGameContent_3.0.0.mpack](http://build.monogame.net/job/develop-win/lastSuccessfulBuild/artifact/IDE/MonoDevelop/Linux/MonoDevelop.MonoGameContent_3.0.0.mpack)

2. In Xamarin Studio/MonoDevelop
   * On Mac, click Xamarin Studio->Add-in Manager
   * On Windows click Tools->Add-in Manager
   * On Linux click Tools->Add-in Manager

3. On the first page click the "Install from File" button and select the .mpack you downloaded in step 1.
4. Close the Dialog and Restart Xamarin Studio/MonoDevelop

Now you should see a "MonoGame Content" project is available. Just create a new project  :)

## Using the Content Pipeline

At the moment the Addin only compiles the following content

* Textures
* SpriteFonts

For other content you will need to use XNA. In addition the ability to add a Content project to a MonoGame project is **NOT** yet supported. So for now the best way to work is to **link** to the .xnb files produced by the Content Project. 

In order to target a specific platform you will need to change the MonoGame Build options. You can do this by Right Clicking on the Content project and selecting Options. You will see the MonoGame Build tab in the list of available tabs. 

The MonoGame Platform drop down contains all the platforms that are available, you will need to select the platform you are working on for the pipeline to generate the correctly formatted content. For example for iOS textures are compressed using PVRTC rather than DXT, this allows those textures to be loaded directly into the GPU, this saves on load time and GPU memory. 

The platform selection is "per configuration" so you can add multiple configs for each platform. That said allot of platforms share the same formats so its possible to double up and reuse assets between platforms that match.

### Texture Support

The following Image formats are supported on all platforms

* png
* bmp

When compiling a texture the there are a few properties that you can set to change on the TextureProcessor. The most important one is the TextureFormat, this has 3 possible values Color, DXTCompressed, Compressed. The default is Compressed. When this option is set the pipeline will automatically attempt to compress the texture using a format specific to the platform you are compiling for. As mentioned earlier in the case of iOS this format is PVRTC, however there are some restrictions on its use. In the case of PVRTC textures **MUST** be power of 2 and square (i.e width == height). If the pipeline cannot compress the texture it will fall back to Color. 

Another property is ResizeToPowerOfTwo, if this is set to true your texture will be automatically resized to be a power of 2. The following grid will give you an idea of which compression formats are used on each platform. 

<table>
    <tr>
        <th>Platform</th>
        <th>Texture Compression</th>
        <th>Power of 2 required</th>
        <th>width == height</th>
    </tr>
   <tr>
      <td>iOS</td>
      <td>PVRTC</td>
      <td>yes</td>
      <td>yes</td>
   </td>
   <tr>
      <td>Windows 8</td>
      <td>DXT</td>
      <td>yes</td>
      <td>no</td>
   </td>
   <tr>
      <td>Windows Phone 8</td>
      <td>DXT</td>
      <td>yes</td>
      <td>no</td>
   </td>
   <tr>
      <td>Windows (DirectX)</td>
      <td>DXT</td>
      <td>yes</td>
      <td>no</td>
   </td>
   <tr>
      <td>Windows (OpenGL)</td>
      <td>DXT</td>
      <td>yes</td>
      <td>no</td>
   </td>
   <tr>
      <td>Linux</td>
      <td>DXT</td>
      <td>yes</td>
      <td>no</td>
   </td>
   <tr>
      <td>MacOS</td>
      <td>DXT</td>
      <td>yes</td>
      <td>no</td>
   </td>
   <tr>
      <td>Android</td>
      <td>DXT</td>
      <td>yes</td>
      <td>no</td>
   </td>
</table>

## SpriteFont Support

Font support works in a similar way to XNA on Windows, in that it will take the FontName from the file and look that font up in the System Fonts, to use this functionality you will need to install the font. However this will probably not work on a Mac. So we have also included a fallback, you can place the font file in the same directory as the .spritefont and the processor will attempt to locate that font from the FontName in the the .spritefont file. So if you are using Arial, the processor will look for an Arial.ttf in the same directory as the .spritefont and use that. If you want to use this functionality you will need to use the Font filename without the extension rather than its 'display' name. A good example of this is 'Arial Bold' who's font filename is arailb.ttf, to use Arial Bold on a mac you would need to use 'arialb' as the FontName in the .spritefont and place the matching .ttf file in the same directory as the .spritefont (or in /Library/Fonts).

Supported font formats are as follows

* .ttf
* .otf

In fact any font type supported by FreeType should work, however the Addin is limited to only picking up known working font types. The font processor will pack the glyphs into the smallest possible area just a XNA does, so no space is wasted.