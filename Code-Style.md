To ensure the future maintainability and easy modification of the project, we have aimed to achieve a consistent and professional style across the codebase. Our guidelines vary depending on the language of each file, so are split into subsections below.

## C# Style

The majority of the OccupOS codebase is written in C#. We prefer to use a style similar to that of example code released by Microsoft (i.e. the MSDN C# documentation).
The majority of our team use StyleCop; a fantastic tool for enforcing C# styles rules compatible with all major versions of Visual Studio. Our global Settings.StyleCop file (found inside the top-level directory) provides definitions for each of our C# rules alongside the default helper rules. StyleCop should automatically pick up and use our settings if you have the tool installed.

### Indentation
All indentation should be done with 4 spaces; tab characters should not be used.
Bracing
Opening and closing braces should always be on their own lines; that is, they should appear on the lines before and after the enclosed statement. For example:
class MyType
{
    /* … implementation … */
}

The one exception is when a statement is sufficiently short to fit on one line (less than 80 characters), for example:
public void MyMethod() { throw new NotImplementedException(); }

### Comments
Comments must provide significant value to the attached code; the explanation of basic functionality should be left to the code itself.

### Documentation
Methods should provide XML documentation if possible.

### File Organisation
We have opted to remove all #regions from our codebase for the time being. With small classes and a little organisation, we feel that they are not necessary.

### Other
For all other situations, we follow the official C# coding conventions, publicly available on [MSDN](http://msdn.microsoft.com/en-us/library/vstudio/ff926074.aspx).