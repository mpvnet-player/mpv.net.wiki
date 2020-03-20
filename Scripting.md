Here is a list of example scripts written in C#, Python, JavaScript and PowerShell.

Scripts are placed in:

```
<config folder>\scripts
```
The config folder can be opened with the context menu at:
```
Settings > Open Config Folder
```
### Links

mpv Lua and JavaScript documentation: <https://mpv.io/manual/master/#lua-scripting>

mpv user scripts: <https://github.com/mpv-player/mpv/wiki/User-Scripts>

### Performance

Only JavaScript and Lua scripts are initialized before media files are loaded, all other script and extension engines are loaded afterwards, IronPython takes 2-3 seconds for initialization.

Supported Languages
-------------------

- [C#](#c)

# C#

File extension: cs

C# scripting in mpv.net is implemented with a C# extension and [CS-Script](https://www.cs-script.net/).

Script code can be written within a C# [extension](Extensions), that way full code completion and debugger support is available. Once the code was developed and debugged, the code can be moved from the extension to a standalone script.

### Adding a key binding
```C#
using System.Reflection;

using mpvnet;

class Script
{
    // constructor for initialization work
    public Script()
    {
        string content = "ctrl+a script-message my-message-1 my-argument-1";
        string sectionName = Assembly.GetExecutingAssembly().GetName().Name;
        mp.commandv("define-section", sectionName, content, "force");
        mp.commandv("enable-section", sectionName);
        mp.ClientMessage += ClientMessage;
    }

    void ClientMessage(string[] args)
    {
        switch (args[0])
        {
            case "my-message-1":
                Msg.Show(args[1]);
                break;
        }
    }
}
```
### Draw text on the screen
```C#
// Draws text on the screen when the full screen property changes.

using mpvnet;

class Script
{
    // constructor for initialization work
    public Script()
    {
        var fs = mp.get_property_string("fullscreen");
        mp.commandv("show-text", "fullscreen: " + fs);
        mp.observe_property_bool("fullscreen", FullscreenChange);
    }

    void FullscreenChange(bool val)
    {
        mp.commandv("show-text", "fullscreen: " + val.ToString());
    }
}
```
### Update context menu
```C#
// shows how to add track info dynamically to the context menu.

using mpvnet;
using System.ComponentModel;
using System.Linq;

class Script
{
    MainForm MainForm;

    // constructor for initialization work
    public Script()
    {
        MainForm = mpvnet.MainForm.Instance;
        MainForm.ContextMenu.Opening += ContextMenu_Opening;
    }

    void ContextMenu_Opening(object sender, CancelEventArgs e)
    {
        // please note that you have to edit the input.conf
        // file and add an 'Edition' menu item there
        MenuItem menuItem = MainForm.FindMenuItem("Edition");
        if (menuItem == null) return;
        menuItem.DropDownItems.Clear();
        var editionTracks = mp.MediaTracks.Where(track => track.Type == "e");

        foreach (MediaTrack track in editionTracks)
        {
            MenuItem mi = new MenuItem(track.Text);
            mi.Action = () => { mp.commandv("set", "edition", track.ID.ToString()); };
            mi.Checked = MainForm.MpvEdition == track.ID;
            menuItem.DropDownItems.Add(mi);
        }
    }
}
```
### Pause when minimize
```C#
// pauses playback when window is minimized and resumes afterwards

using System;
using System.Windows.Forms;

using mpvnet;

class Script
{
    MainForm Form;

    bool WasPlaying;
    bool WasPaused;

    public Script()
    {
        Form = MainForm.Instance;
        Form.Resize += Form_Resize;
    }

    private void Form_Resize(object sender, EventArgs e)
    {
        if (Form.WindowState == FormWindowState.Minimized)
        {
            WasPlaying = mp.get_property_string("pause") == "no";

            if (WasPlaying)
            {
                mp.command("set pause yes");
                WasPaused = true;
            }
        }
        else
        {
            if (WasPaused)
            {
                mp.command("set pause no");
                WasPaused = false;
            }
        }
    }
}
```
# Python

File extension: py

Python scripting in mpv.net is implemented with [IronPython](https://ironpython.net/) 2.7.9, Python 3 is not supported.

IronPython can use both the Python standard library and the .NET class library as shown in the scripts below.

Please note that it takes 2-3 seconds before IronPython is ready to execute a script.

### Select the current video in Windows File Explorer
```Python
# this script selects the current video in Windows File Explorer

# in input.conf add: <key> script-message select-file-in-explorer

from System.Diagnostics import Process

def ClientMessage(args):
    if args[0] == "select-file-in-explorer":
        Process.Start("explorer.exe", '/select,"' + mp.get_property_string("path") + '"')

# assign to ClientMessage event in order to receive messages
mp.ClientMessage += ClientMessage
```
### Display the position and duration while seeking
```Python
# when seeking displays position and
# duration like so: 70:00 / 80:00
# which is different from mpv which
# uses 01:10:00 / 01:20:00

import math

def seek():
    pos = mp.get_property_number("time-pos")
    dur = mp.get_property_number("duration")

    if pos > dur:
        pos = dur

    mp.commandv('show-text', format(pos) + " / " + format(dur))

def format(f):
    sec = round(f)
    
    if sec < 0:
        sec = 0
    
    pos_min_floor = math.floor(sec / 60)
    sec_rest = sec - pos_min_floor * 60
    return add_zero(pos_min_floor) + ":" + add_zero(sec_rest)

def add_zero(val):
    val = round(val)
    return "" + str(int(val)) if (val > 9) else "0" + str(int(val))

mp.register_event("seek", seek) # or use: mp.Seek += seek
```

### Standard and .NET library

A script that uses both the .NET library and the Python standard library which can be downloaded from the IronPython website:

<https://github.com/IronLanguages/ironpython2/releases/download/ipy-2.7.9/IronPython.StdLib.2.7.9.zip>

```Python
import sys
sys.path.append(r'path to the Python standard library')
import os
import clr
clr.AddReference('System.Windows.Forms')
from System.Windows.Forms import *

MessageBox.Show(os.name)
```

# JavaScript

JavaScript and Lua scripting is provided by libmpv, there is no debugger available. mpv.net can be started from a PowerShell terminal, script errors and debug print messages will be printed in the terminal.

manual: <https://mpv.io/manual/master/#javascript>

File extension: js

### Display the position and duration while seeking
```JavaScript
// when seeking displays position and
// duration like so: 70:00 / 80:00
// which is different from mpv which
// uses 01:10:00 / 01:20:00

function add_zero(val)
{
    val = Math.round(val);
    return val > 9 ? "" + val : "0" + val;
}

function format(val)
{
    var sec = Math.round(val);

    if (sec < 0)
        sec = 0;

    pos_min_floor = Math.floor(sec / 60);
    sec_rest = sec - pos_min_floor * 60;
    return add_zero(pos_min_floor) + ":" + add_zero(sec_rest);
}

function on_seek(_)
{
    mp.commandv("show-text",
                format(mp.get_property_number("time-pos")) + " / " +
                format(mp.get_property_number("duration")));
}

mp.register_event("seek", on_seek);
```
### OSC always on for audio files
```JavaScript
// this script sets the OSC to be always on for audio files and auto for non audio files

function OnFileLoaded() {
    var path = mp.get_property("path");
    var ext = path.split('.').pop();

    switch (ext)
    {
        case "mp3":
        case "m4a":
        case "opus":
        case "ogg":
        case "flac":
            if (visibility != "always") {
                mp.commandv("script-message", "osc-visibility", "always");
                visibility = "always";
            }
            break;
        default:
            if (visibility != "auto") {
                mp.commandv("script-message", "osc-visibility", "auto");
                visibility = "auto";
            }
            break;
    }
}

var visibility = "auto";
mp.register_event("file-loaded", OnFileLoaded);
```
### Show playlist

The following script is part of mpv.net's distribution, it's located in startup\scripts.

```JavaScript
// this script shows the playlist

function showPlaylist() {
    // set font size
    mp.set_property_number("osd-font-size", 40);

    // show playlist for 5 seconds
    mp.command("show-text ${playlist} 5000");

    // restore original font size in 6 seconds
    setTimeout(resetFontSize, 6000);
}

// restore original font size
function resetFontSize() {
    mp.set_property_number("osd-font-size", size);
}

// save original font size
var size = mp.get_property_number("osd-font-size");

// input.conf: key script-binding show-playlist
mp.add_key_binding(null, "show-playlist", showPlaylist);
```

# PowerShell

File extension: ps1

Events can be assigned to by using a script filename that matches the event name, scripts with filenames that don't match an event name are executed on startup. A list of available events can be found in the file [mp.cs](https://github.com/stax76/mpv.net/blob/master/mpv.net/mpv/mp.cs).

mpv.net can be attached to a PowerShell terminal by running the command:

`mpvnet --really-quiet movie.mkv`

really-quiet prevents the default mpv status display like the current playback position from being printed.

To add mpv.net to the Path environment variable use:

Tools > Setup > Add mpv.net to Path environment variable

To prevent PowerShell output from being printed to an attached PowerShell terminal add the following lines to your PowerShell script:

```
$Output.WriteStandard = $False;
$Output.WriteError = $False;
```

## Display position when seeking
```PowerShell
# When saved as Seek.ps1 the script displays the position every time seeking is performed.

$position = [mp]::get_property_number("time-pos");
[mp]::commandv("show-text", $position.ToString() + " seconds")
```
## Respond to key input and show open file dialog
```PowerShell
# Shows the open file dialog to open a file.

# When saved as ClientMessage.ps1 the script is hooked up to the ClientMessage event.
# In input.conf add: <key> script-message load-without-folder

# exit if the script message does not equal 'load-without-folder'
if ($args[0] -ne "load-without-folder") { exit }

$dialog = New-Object System.Windows.Forms.OpenFileDialog

if ($dialog.ShowDialog() -ne "OK") {
    $dialog.Dispose()
    exit
}

[mp]::Load($d.FileNames, $false, $false);
$d.Dispose()
```

## Show a message box
```PowerShell
[Msg]::Show("Hello World")
```