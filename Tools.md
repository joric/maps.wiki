This article is about modding and extraction tools for game engines.

## Unreal Engine

Tools for Unreal Engine.

### pyUE4Parse

* https://github.com/MinshuG/pyUE4Parse

Python library to parse UE files. Used in Supraland maps: https://github.com/joric/supraland/wiki

### FModel

* https://github.com/4sval/FModel

Allows exporting entire Unreal Engine maps as JSON (pretty slow and needs a lot of RAM though).

## Creation Engine

Tools for Creation Engine used in Bethesda games.

### xEdit

* https://github.com/TES5Edit/TES5Edit

An advanced graphical module editor for Bethesda Games.

* Documentation: https://tes5edit.github.io/docs/

### zEdit

* https://github.com/z-edit

An integrated development environment for Bethesda Plugin Files. Uses Xelib.

#### Xelib

* https://github.com/z-edit/xelib

Native node addon which wraps around XEditLib.dll. Provides an API for interfacing with Bethesda Plugin files.
Allows writing scripts in JavaScript which is much better than generic Pascal used in xEdit.

### Mutagen

* https://github.com/Mutagen-Modding

A .NET library for analyzing, creating, and manipulating Bethesda mods

Documentation: https://mutagen-modding.github.io/Mutagen/

#### Synthesis

* https://github.com/Mutagen-Modding/Synthesis

A patcher pipeline framework and GUI for Mutagen

#### Spriggit

* https://github.com/Mutagen-Modding/Spriggit

A tool to facilitate converting Bethesda plugin files to a text based format that can be stored in Git