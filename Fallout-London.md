* Live map: https://joric.github.io/maps/fallout-london/
* GitHub repository: https://github.com/joric/maps/
* Reddit: https://www.reddit.com/r/fallout4london/comments/1en7zm3/jorics_fallout_london_interactive_map
* Supraland Wiki: https://github.com/joric/supraland/wiki
* Fallout Wiki: https://fallout.wiki/wiki/Resource:Joric's_Fallout_London

Report issues here: https://github.com/joric/maps/issues

## The Map

### Keyboard Shortcuts

* Press <kbd>R</kbd> (or click compass) to reset rotation and toggle 2D/3D mode (map rotates with the right mouse button).
* Press <kbd>C</kbd> to center, <kbd>W</kbd>, <kbd>A</kbd>, <kbd>S</kbd>, <kbd>D</kbd> to move, <kbd>Q</kbd> and <kbd>E</kbd> to rotate, <kbd>Z</kbd> and <kbd>X</kbd> to change pitch, <kbd>T</kbd> and <kbd>G</kbd> to scale.
* Press <kbd>1</kbd> ... <kbd>6</kbd> to switch between maps (you don't have to, all markers are available in London).
* Use arrows <kbd>↑</kbd> and <kbd>↓</kbd> to navigate through the text search results.

## The Game

Fallout London is pretty challenging, but I've installed these two mods and it's actually playable now:

* https://www.nexusmods.com/fallout4/mods/47359 "Buffout 4" , fixes crashes
* https://www.nexusmods.com/fallout4/mods/73469 "Long Loading Times Fix", fixes loading time

I've adjusted ini file for the latter, setting everything to true and everything loads in seconds.

**Upd.** Sep 1 2024 People recommend this mod instead (check that you download correct version for 1.10.163): 

* https://www.nexusmods.com/fallout4/mods/44798 (High FPS Physics Fix)

It didn't work for me until I deleted all other mods I collected. It looks pretty on par with the "Long Loading Times Fix" now.
Also fixed the Rusty Faces Issue. Config from Discord: [HighFPSPhysicsFix.ini](https://gist.github.com/joric/b8b15a5cab444a3059fd5f5ed7d7f9c2#file-highfpsphysicsfix-ini). Leave Buffout 4, as it's a part of 1.01 update.

You don't need a mod manager, just copy dll/ini to Data/F4SE/plugins folder and it works.

### Console Commands

Fallout 4 has console commands, allowing to travel (press <kbd>`</kbd>). Markers have RefID, that's enough to teleport to the marker.

* Use `player.moveto <RefID>` to teleport, get items with `player.additem <FormID> <Quantity>` or `player.placeatme`.
* Use `tmm 1` to open markers. Add quest with `addquest <QuestID>`, complete quest with `completequest <QuestID>`.
* Click on any door and type `unlock` to open. If `tcl` (noclip) stops working, deselect the item (click empty space).

To find item by name, use `help "<substring>" 0`, that will show all the info available that you can get from the text search.

* Other commands are `tgm` for god mode, `stgm 10` and `sgtm 1` to skip cutscenes, `set gamehour to 9` for the day time.

It's possible to fly with `tfc`, and `tfc 1` additionally freezes all animations, useful for screenshots. Esc to quit.

## Misc

### Images

* Download BAE (Bethesda Archive Extractor) from https://www.nexusmods.com/fallout4/mods/78/
* Extract the map image (`WorldMap_d.DDS`), it's in the `textures13.ba` (e.g. search in `*textures.ba2` by "pip-boy").
* Use [gentiles.py](https://github.com/joric/maps/blob/main/fallout-london/scripts/gentiles.py) to make tiles: `py gentiles.py -t png -w 512 WorldMap_d.DDS 0-2 ..\tiles\LondonWorld`.

Leaflet uses tile size 256 by default, so set the layer's `tileSize` option to 512 first. Then set layer's `maxNativeZoom` to your tileset.
Basically, if your tile size is 512 and you're using `L.CRS.Simple` then your default coordinate grid is always 512x512, because it's the actual map at zoom level 0. Then you can adjust crs to match the dimensions.

```js
// w, h, x, y are map size and center
let factor = 1 / tileSize;
let dx = tileSize * (0.5 - x / w);
let dy = tileSize * (0.5 - y / w);
let crs = L.CRS.Simple;
crs.transformation = new L.Transformation(factor, dx, (flip_y ? -1 : 1) * factor, dy);
```

The flip_y variable depends on the game, CRS.Simple assumes that Y grows down from the left top corner.

* In the Unreal Engine you get a system where X grows right, Y grows down, so it matches Simple CRS.
* In the Creation Engine (Bethesda) X grows right (from the center), Y grows up, so flip_y is needed.

### Markers

I export Pip-Boy markers directly from the game ESM files, using the [xEdit](https://www.nexusmods.com/fallout4/mods/2737/) tool.

* Copy [Export Markers.fo4pas](https://github.com/joric/maps/blob/main/fallout-london/scripts/Export%20Markers.fo4pas) to xEdit scripts as *.pas, right click on any esm in the tree view, click "Apply Script..."
* Alternatively, you can just click on *.fo4pas file and it launches xEdit and runs export automatically (see [#655](https://github.com/TES5Edit/TES5Edit/issues/655))
* While in xEdit, you can also play with a built-in [Worldspace browser](https://github.com/TES5Edit/TES5Edit/blob/dev-4.1.6/Build/Edit%20Scripts/Worldspace%20browser.pas) script (press Alt+F3 to see markers/locations).

The result is here: [markers.json](https://github.com/joric/maps/blob/main/fallout-london/markers.json) (I also export some of the Worldspace transformations info).

Markers are "placed objects" in the worldspace cells so their object signature is REFR.
They can be found in by collecting references to STAT entries (form ID 00000010). You can browse markers in xEdit in the "Static" and "Map Marker" subtrees in the left panel of the file browser (it's usually the first file). You can click on "References" tab below to see references.

An example using the internal xEdit scripting:

```pas
MapMarkerStat := RecordByFormID(FileByIndex(0), $00000010, False);
for i := 0 to Pred(ReferencedByCount(MapMarkerStat)) do begin
  e := ReferencedByIndex(MapMarkerStat, i);
  id := IntToHex(GetLoadOrderFormID(e), 8);
  icon := GetElementEditValues(e, 'Map Marker\TNAM\Type');
  world := LinksTo(ElementByName(LinksTo(ElementByName(e, 'Cell')), 'Worldspace'));
  x := GetElementNativeValues(e, 'DATA\Position\X');
  // ...
end;
```

The marker coordinates don't quite line up with the Pip-Boy map images, except for the base map. The regions on the base map are all over the place compared to the separate region maps - they're scaled and rotated randomly. The game doesn't help here since it doesn't draw markers in the regions. Long story short, I couldn't find any good way to transform the markers using the game data, so I just tweaked them by hand. Didn't take too long, thankfully.

Generally, custom export is not great. It's way handier to keep all the data on the client side. If you've managed to turn those whole ESMs into JSON, let me know. I've done this before - you can zip up a 200 MB JSON file to about 10 MB and parse it on the client. Works like a charm. Also I am not a big fan of Pascal.

### Items

Items also represent "placed objects", the REFR-instanced objects with their own form ID, with an exception that NPCs are placed using ACHR, not REFR. To find an NPC's reference, click on the NPC and look at the "Referenced By" tab at the bottom. You can Ctrl-click this to go straight to that record.

See record names here: https://en.uesp.net/wiki/Skyrim_Mod:Mod_File_Format

You don't need to go through worldspaces and cells. Instead, go to an item's base record and walk through the "Referenced By" entries. You can go through item base records and their Referenced By records, then filter for placed objects.
```pas
// just to make sure you get the idea that you'd be processing ARMO records, e.g.
if Signature(e) <> 'ARMO' then
  exit;
for i := 0 to Pred(ReferencedByCount(e)) do
begin
  r := ReferencedByIndex(e, i);
  if Signature(r) <> 'REFR' then
    Continue;
  // do work on references
end;
```

It is also possible to query ESM root for the item form ID (file index usually matches load order + 1):

```pas
items := RecordByFormID(FileByIndex(8), $00023736, False); // Stimpack
for i := 0 to Pred(ReferencedByCount(items)) do begin
  e := ReferencedByIndex(items, i);  
  r := LinksTo(ElementBySignature(e, 'NAME'));
  if not Assigned(r) then continue;
  // e is instance, r is base item
end;
```

### Cells

There are two types of cells, exterior cells that has world reference and interior cells that are separate locations that use its own coordinate system. Interior cells have no position in the outside world, they connect through teleports. The 3x3 grid is just an id lookup thing.

Interior cells might be connected to the world in sneaky ways - through a door, a quest, or even through a script. For interior cells, you'll find doors in the Persistent cell child group. So, if you've got the FormID of an interior cell and you want to find the exterior door, you've got to dig through the persistent references of DOOR records for that cell and look for the XTEL subrecord.

I've run into some problems with mapping interior cell coordinates in the outside world. The tricky part is that interior cells don't really belong to the worldspace, even if you try to trace back through the hierarchy and references. The closest thing we've got is this parent location (PNAM) that links to LCTN, but that's not much help either. The item coordinates are all relative to the interior cell, so you've got to figure out how to get to that cell from the outside world. It's a bit of a puzzle.

I haven't quite figured out how to position interior items properly. It's better to export all the doors beforehand and try.
Then you have to apply door positions (and probably rotations too) to the item, starting from the local cell door, and all way up to the outer door.
It implies BFS search with tracking so I don't recommend doing it in Pascal.

### Locations

Map regions (Westminster, etc.) are remapped to London map by hand. Game does not have this info (they are really not just non-uniformly scaled but also rotated) because it uses seaparate maps, but it's much more usable to have everything in one map rather than switch maps. Westminster underground cell (it's very large) may be problematic, see this Reddit post:

* https://www.reddit.com/r/fallout4london/comments/1et1wr2/westminster_working_metro_stations_pipboy_map_and/

1 | 2
---|---
![ehad1ubt8vid1](https://github.com/user-attachments/assets/3586014f-68b7-40a1-9d40-f6b5db742031)|![y6m4elct8vid1](https://github.com/user-attachments/assets/59cc45d9-954b-4291-8ed0-0c325c4c8647)

### Remapping

It's possible to remap markers to real London. The game map is distorted but if we match bounds and move a few markers we could build an improvised warp mesh that moves other markers so it could be pretty accurate.

* Video: https://youtu.be/v26xYROaxyo
* Playground: https://joric.github.io/maps/examples/remap/
* Export script: [Export GeoMarkers.fo4pas](https://github.com/joric/maps/blob/main/examples/data/Export%20GeoMarkers.fo4pas)

[![](http://img.youtube.com/vi/v26xYROaxyo/hqdefault.jpg)](https://youtu.be/v26xYROaxyo)

Remapping is not easy. London is really warped after the nuclear war. E.g. compare Biggin Hill Airport and Bromley Police Station locations in the game and [on the real map](https://maps.app.goo.gl/WVdkzpDFo3jLQsTg8). Though, police stations tend to move.

* It's also tough to place "pindars" (British for military bunkers) on the map, most of them are secret.
* Game distances don't really make a lot of sense, you can actually get anywhere on foot.

Using markers as a warp points with global smoothing/power parameters may be not the best idea.
Also it looks like at least half of the location markers have to be placed by hand.

* Maybe it needs warp "regions" to select and transform group of markers into another shape.
* There are 470 location markers (FormID 0x10) on the map, and even more doors.

### Tools

* **New** It's possible to use JavaScript now, see [export_markers.js](https://gist.github.com/joric/b4d808bdbc64a11877da91295ccb9178) (related issue https://github.com/z-edit/xelib/issues/25). It takes about 20-30 seconds to scan all the files and save all the markers.

* **New** Stumbled upon an interesting tool. Doesn't seem to be mentioned in wiki. The author of Mutagen started Spriggit some time ago - https://mutagen-modding.github.io/Spriggit/ basically it exports EVERYTHING from esm into readable Yaml or Json files, and allows syncing to git. I got about 2 gigs of text from LondonWorldSpace.esm alone. Still has issues https://github.com/Mutagen-Modding/Spriggit/issues/84

Also see the [[Tools]] article.

## References

* https://www.nexusmods.com/fallout4/mods/2737/ (xEdit on Nexus)
* https://github.com/TES5Edit (xEdit on GitHub)
* https://github.com/z-edit/xelib (xEdit wrapper library used by zEdit, allows JavaScript scripting)
* https://mutagen-modding.github.io/Spriggit (exports esm into readable Yaml or JSON files, syncs to Git)
