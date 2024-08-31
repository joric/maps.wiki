This article is about modding and extraction tools for game engines.

## Unreal Engine

Tools for Unreal Engine.

### pyUE4Parse

* Download: https://github.com/MinshuG/pyUE4Parse

Python library to parse UE files. Used in Supraland maps (see [supraland maps wiki](https://github.com/joric/supraland/wiki)).

### FModel

* Download: https://github.com/4sval/FModel

Allows exporting entire Unreal Engine maps in JSON (takes pretty long and needs a lot of RAM though).

## Creation Engine

Tools for Creation Engine used in Bethesda games.

### xEdit

* Download https://github.com/TES5Edit/TES5Edit
* Documentation: https://tes5edit.github.io
* xEdit on Nexus Mods (bundled with tools): https://www.nexusmods.com/fallout4/mods/2737/

An advanced graphical module editor for Bethesda Games.

### zEdit

* Download: https://github.com/z-edit
* Documentation: https://z-edit.github.io
* Discord: https://discord.gg/GUfRdpT

An integrated development environment for Bethesda Plugin Files. Uses Xelib.

#### Xelib

* Download: https://github.com/z-edit/xelib

Used in zEdit. Native node addon which wraps around XEditLib.dll. Provides an API for interfacing with Bethesda Plugin files.
Allows writing scripts in JavaScript which is much better than generic Pascal used in xEdit.

### Mutagen

* Download: https://github.com/Mutagen-Modding
* Documentation: https://mutagen-modding.github.io/Mutagen/
* Discord: https://discord.gg/53KMEsW

A .NET library for analyzing, creating, and manipulating Bethesda mods

#### Synthesis

* Download: https://github.com/Mutagen-Modding/Synthesis

A patcher pipeline framework and GUI for Mutagen

#### Spriggit

* Download: https://github.com/Mutagen-Modding/Spriggit

A tool to facilitate converting Bethesda plugin files to a text based format that can be stored in Git.