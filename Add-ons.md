# Add-ons

Add-ons are located in the config directory and the filename must end with 'Addon.dll':

```Text
C:\Users\%username%\AppData\Roaming\mpv\Addons\ExampleAddon\ExampleAddon.dll
```

## Walkthrough creating a simple add-on

- Download and install [Visual Studio Community](https://visualstudio.microsoft.com).
- Create a new project of type **Class Library .NET Framework** and ensure the project name ends with **Addon**.
- Add a reference to **System.ComponentModel.Composition**.
- Add a reference to mpvnet.exe, select the mpvnet reference in the Solution Explorer, open the Properties window and set **Copy Local** to false to prevent mpvnet.exe being copied to the output directory when the project is built.
- Now open the project properties and set the output path in the Build tab, you should have a path like: C:\Users\%username%\AppData\Roaming\mpv\Addons\ExampleAddon\ExampleAddon.dll.
- Also in the project properties choose the option 'Start external program' in the Debug tab and define the path to mpvnet.exe. In the Debug tab you may also define command line arguments like a video file to be played when you start debugging.

You can find sample code here:

<https://github.com/stax76/mpv.net/blob/master/addons/TestAddon/TestAddon.cs>

<https://github.com/stax76/mpv.net/blob/master/addons/CSScriptAddon/CSScriptAddon.vb>

<https://github.com/stax76/mpv.net/blob/master/addons/RatingAddon/RatingAddon.cs>