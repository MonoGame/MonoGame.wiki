**NOTE: This is preliminary documentation of a feature in progress.**

The MonoGame Content Builder (MGCB.exe) is a command line tool for building content on Windows, Mac, and Linux desktop systems.

Typically it is executed indirectly by VisualStudio or MonoDevelop when building content for MonoGame.  Alternatively you can use it directly from the command line for specialized build pipelines or for debugging content processing.

## MGCB Options

### Response File /@
This defines a text command or response file that contains command line switches.

Each switch is specified on a new line.  Comment lines are prefixed with #.  You can specify multiple response files or mix normal command line switches with response files.

An example response file could look like this:

```
# Directories
/outputDir:bin/foo 
/intermediateDir:obj/foo 

/rebuild

# Build a texture
/importer:TextureImporter
/processor:TextureProcessor
/processorParam:ColorKeyEnabled=false
/build:Textures\wood.png
/build:Textures\metal.png
/build:Textures\plastic.png
```


