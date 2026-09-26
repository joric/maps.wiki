This article is about modding and extraction tools for game engines such as Unreal Engine, Unity Engine, and Creation Engine.

## My Tools

Also see https://github.com/joric/maptools

### CUE4Parse.CLI

I maked these. Ought to be useful stuff. Works with UE4/5 assets.

* https://github.com/joric/CUE4Parse.CLI/wiki
* https://github.com/joric/CUE4Parse-Python/wiki

### Regions

Uses rasterio and mapshaper. Converts an indexed (no antialiasing) raster polygon map into GeoJSON regions.

* https://github.com/joric/maptools/blob/main/regions/regions.py

### Gentiles

Added some stuff, currently obsolete, just use `vips dzsave`, it's much faster.

* https://github.com/joric/maptools/blob/main/tiles/gentiles.py

## Unreal Engine

Tools for Unreal Engine. I use FModel and pyUE4Parse where possible (doesn't support InvocationLists).

* Also see a big collection of UE tools here: https://github.com/Buckminsterfullerene02/UE-Modding-Tools

### FModel

* https://github.com/4sval/FModel

Allows exporting entire Unreal Engine maps in JSON (takes a long time and needs a lot of RAM though).
A 150Mb JSON packs into 6-8Mb and can be parsed on the client (e.g. using gzip or zip library for multi-file archives).
Used in the unpublished version of the Supraland map. There was about 3-5 second delay to unpack the archive so it was not very snappy.

### pyUE4Parse

* https://github.com/MinshuG/pyUE4Parse

Python library to parse UE files. Used in released [Joric's Supraland](https://github.com/joric/supraland/wiki/Scripts) maps.
It's a little bit less complete than FModel, see [#22](https://github.com/MinshuG/pyUE4Parse/issues/22).

### Zentools

* https://github.com/LongerWarrior/ZenTools/releases

Usage: `ZenTools.exe ExtractPackages "<input dir>" "<output dir>" -AES=0x... -ZenPackageVersion=Initial`

### UE4SS

The ultimate scripting tool for everything. Also see [SupraTools](https://github.com/joric/SupraTools/wiki) wiki.

* https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental-latest

## Unity

Unity tools. I use uTinyRipper where AssetRipper fails. Also see [Windlands 2](https://github.com/joric/windlands/wiki/) wiki.

### AssetRipper

* https://github.com/AssetRipper/AssetRipper/ (can export the whole Unity game as Unity project for editing)
* https://sourceforge.net/projects/utinyripper/ (the project AssetRipper originated from, does not crash)
* https://assetripper.github.io/AssetRipper/articles/Downloads.html (nightly releases)
* https://github.com/AssetRipper/AssetRipper/releases/tag/0.2.1.1 (last prebuilt version with console)
* https://github.com/MeikoMei16/AssetRipper-CLI (non-official CLI version)

Your best bet to export map is to export full unity project, then use export scripts in unity editor.

### AssetStudio

Allows browsing game resources and extracting files with CLI

* https://github.com/perfare/assetstudio (archived)
* https://github.com/Razviar/assetstudio (modern)

### ES3

There are tools that allow decoding Unity save files in es3 format, e.g. [Blue Prince save files](https://www.cheathappens.com/show_board2.asp?headID=159152&titleID=81546&onPage=2), i.e. EasySave3 format. They appear to be AES-encrypted JSON files. You can dump AES password with [MelonLoader](https://youtu.be/g-sC2k0OM-I).

* https://github.com/alextusinean/es3-editor, https://es3.tusinean.ro/ (NodeJS-based, but server-side only)
* https://github.com/BEMZ01/LethalCompanySaveEditor (Python, also GUI tool for Windows)

### Unity Explorer

Unity plugin for mods akin to UE4SS. You need BepInEx or something else to run the mod. Make sure you use compatible versions, i.e. [BepInEx_win_x64_5.4.23.3.zip](https://github.com/BepInEx/BepInEx/releases/download/v5.4.23.3/BepInEx_win_x64_5.4.23.3.zip) and [UnityExplorer.BepInEx5.Mono.zip](https://github.com/sinai-dev/UnityExplorer/releases/download/4.8.2/UnityExplorer.BepInEx5.Mono.zip). Trying to use BepInEx 5 with Unity Explorer 6 is a common pitfall. Unzip BepInEx into game folder and unzip Unity Explorer into its plugins folder. Run the game, UI should appear. From there you can use UnityExplorer Freecam to fly, etc.

* https://github.com/BepInEx/BepInEx
* https://github.com/sinai-dev/UnityExplorer

## Creation Engine

Tools for Creation Engine used in Bethesda games (Skyrim, Fallout 4, Fallout London). I use xEdit with Pascal scripting.

### F4SE

Fallout 4 Script Extender (https://f4se.silverlock.org/). Includes command line utilities to help with file extraction.

* https://f4se.silverlock.org/beta/fallout4_tools_0003.7z (contains `ba2extract.exe` and `scriptdump.exe`)

### BAE

Bethesda Archive extractor by hexabit. Does NOT have command line support, besides ba2 input files, it just opens GUI.

* https://www.nexusmods.com/fallout4/mods/78 (source code: https://github.com/matortheeternal/bae/)

### JPEGX

JPEXS Free Flash Decompiler. Used to extract SVG icons from Pip-Boy SWF interface.

* https://github.com/jindrapetrik/jpexs-decompiler
* https://github.com/jindrapetrik/jpexs-decompiler/wiki/Commandline-arguments

### xEdit

* https://github.com/TES5Edit/TES5Edit (Fallout 4 version is called [FO4Edit](https://www.nexusmods.com/fallout4/mods/2737))
* https://tes5edit.github.io (Documentation)
* https://www.nexusmods.com/fallout4/mods/2737/ (xEdit on Nexus Mods, bundled with tools)

An advanced graphical module editor for Bethesda Games. Written in Delphi and uses Pascal scripting.

* https://github.com/matortheeternal/TES5EditScripts (mator's xEdit scripts collection)

### zEdit

* https://github.com/z-edit
* https://z-edit.github.io (Documentation)
* https://discord.gg/GUfRdpT (Discord)

An integrated development environment for Bethesda Plugin Files. Uses Xelib and JavaScript scripting.

#### Xelib

It's possible to use standalone JavaScript for Creation Engine maps, using [xelib](https://github.com/z-edit/xelib), see [export_markers.js](https://gist.github.com/joric/b4d808bdbc64a11877da91295ccb9178) (related issue [#25](https://github.com/z-edit/xelib/issues/25)). It takes about 40 seconds to scan all REFR records and save the markers. Building reference table takes longer (~2 minutes), and xelib can't yet save and load reference info as xEdit.

* https://github.com/z-edit/xelib

Used in zEdit. Native node addon which wraps around XEditLib.dll. Provides an API for interfacing with Bethesda Plugin files.
Easy install (just `npm i z-edit/xelib`).

* Example script that exports markers: [export_markers.js](https://gist.github.com/joric/b4d808bdbc64a11877da91295ccb9178)
* Script that exports everything (but it crashes with OOM): [zEdit - Serialize AllRecords.js](https://gist.github.com/joric/7ebb9c72f48658d92592f3636480346e#file-zedit-serialize-allrecords-js)
* Script that export objects into CSV file: [Export Names.js](https://gist.github.com/joric/5f54b4eb144b566d021c988f9197ee31#file-export-names-js)

### Esper

* https://github.com/matortheeternal/esper/

Bethesda Plugin file parser written in C#.

### Mutagen

* https://github.com/Mutagen-Modding
* https://mutagen-modding.github.io/Mutagen/ (Documentation)
* https://discord.gg/53KMEsW (Discord)

A .NET library for analyzing, creating, and manipulating Bethesda mods

#### Synthesis

* https://github.com/Mutagen-Modding/Synthesis

A patcher pipeline framework and GUI for Mutagen

#### Spriggit

The author of Mutagen started [Spriggit](https://mutagen-modding.github.io/Spriggit/) some time ago. Basically it exports EVERYTHING from esm into readable Yaml or Json files, and allows syncing to git (it's about 2 gb or JSON files or 600M of YAML files). There was an issue with Fallout London that is now fixed, see [#84](https://github.com/Mutagen-Modding/Spriggit/issues/84).

* https://github.com/Mutagen-Modding/Spriggit

A tool to facilitate converting Bethesda plugin files to a text based format that can be stored in Git.

