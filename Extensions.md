Extensions are located in the config folder and the filename must end with 'Extension.dll':

```Text
<config folder>\Extensions\ExampleExtension\ExampleExtension.dll
```

## Walkthrough creating an extension

- Download and install [Visual Studio Community](https://visualstudio.microsoft.com).
- Create a new project of type **Class Library .NET Framework** and ensure the project name ends with **Extension**.
- Add a reference to **System.ComponentModel.Composition**.
- Add a reference to mpvnet.exe, select the mpvnet reference in the Solution Explorer, open the Properties window and set **Copy Local** to false to prevent mpvnet.exe being copied to the output directory when the project is built.
- Now open the project properties and set the output path in the Build tab, you should have a path like: C:\Users\\%username%\AppData\Roaming\mpv\Extensions\ExampleExtension\ExampleExtension.dll.
- Also in the project properties choose the option 'Start external program' in the Debug tab and define the path to mpvnet.exe. In the Debug tab you may also define command line arguments like a video file to be played when you start debugging.

You can find sample code here:

<https://github.com/stax76/mpv.net/blob/master/extensions/TestExtension/TestExtension.cs>

<https://github.com/stax76/mpv.net/blob/master/extensions/CSScriptExtension/CSScriptExtension.vb>

<https://github.com/stax76/mpv.net/blob/master/extensions/RatingExtension/RatingExtension.cs>