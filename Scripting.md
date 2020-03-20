Supported Languages
-------------------

- [C#](#c)
- [Python](#python)
- [Lua](#lua)
- [JavaScript](#javascript)
- [PowerShell](#powershell)

# C#

File Type: `cs`

Location: `<config folder>\scripts-cs`

C# scripting in mpv.net is implemented with a C# extension and [CS-Script](https://www.cs-script.net/).

Script code can be written within a C# [extension](Extensions), that way full code completion and debugger support is available. Once the code was developed and debugged, the code can be moved from the extension to a lightweight standalone script.

The C# scripting host is like all extensions not initialized before media files are loaded.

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

File Type: `py`

Location: `<config folder>\scripts-py`

Python scripting in mpv.net is implemented with [IronPython](https://ironpython.net/) 2.7.9, Python 3 is not supported.

IronPython can use both the Python standard library and the .NET class library as shown in the scripts below.

The IronPython script host has a long startup time of 2-3 seconds. I don't know if there is debugger support.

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

# Lua

File Type: `lua`

Location: `<config folder>\scripts`

Lua scripting is provided by libmpv, there is no debugger available. mpv.net can be started from a PowerShell terminal, 
script errors and debug messages are printed on the terminal.

Lua scripts are loaded before the first media file loads.

[mpv Lua documentation](https://mpv.io/manual/master/#lua-scripting)

[mpv user scripts](https://github.com/mpv-player/mpv/wiki/User-Scripts)

# JavaScript

File Type: `js`

Location: `<config folder>\scripts`

JavaScript scripting is provided by libmpv, there is no debugger available. mpv.net can be started from a PowerShell terminal, script errors and debug messages are printed on the terminal.

JavaScripts are loaded before the first media file loads.

[mpv JavaScript documentation](https://mpv.io/manual/master/#javascript)

[mpv user scripts](https://github.com/mpv-player/mpv/wiki/User-Scripts)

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

File Type: `ps1`

Location: `<config folder>\scripts-ps`

mpv.net can be started from a PowerShell terminal, script output, errors and debug messages are printed on the terminal.

## Display position in window title bar when seeking
```PowerShell
$job = Register-ObjectEvent -InputObject ([mpvnet.mp]) -EventName Seek -Action {
    [MainForm]::Instance.Text = [mp]::get_property_number("time-pos")
}

$ScriptHost.RedirectEventJobStreams($job)
```

## Display position on OSD when seeking

```PowerShell
$position = [mp]::get_property_number("time-pos");
[mp]::commandv("show-text", $position.ToString() + " seconds")
```
## Respond to key input and show open file dialog
```PowerShell
# Shows the open file dialog to open a file.

# In input.conf add: <key> script-message load-without-folder

$job = Register-ObjectEvent -InputObject ([mpvnet.mp]) -EventName ClientMessage -Action {
    # exit if message does not equal 'load-without-folder'
    if ($args.Length -ne 1 -or $args[0] -ne 'load-without-folder')
    {
        exit
    }

    $dialog = New-Object Windows.Forms.OpenFileDialog

    if ($dialog.ShowDialog() -ne "OK") {
        $dialog.Dispose()
        exit
    }

    [mp]::Load($dialog.FileNames, $false, $false);
    $dialog.Dispose()
}

$ScriptHost.RedirectEventJobStreams($job)
```

## Show a message box
```PowerShell
[Msg]::Show("Hello World")
```