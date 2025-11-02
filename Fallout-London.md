* **New!** the map has moved to http://joric.github.io/folon (the maps repository is going scripts only, also easier to track issues).

The map was updated to Fallout London 1.03 (2025-09-30).

* Live map: https://joric.github.io/folon/
* Report issues here: https://github.com/joric/folon/issues

## The Map

* Link by name (you can use underscores and/or spaces): https://joric.github.io/maps/fallout-london/#Arthur_Mountbatten
* You can also use reference or form ID (load order prefix is optional): https://joric.github.io/maps/fallout-london/#2C1EDC
* You can link to search results (click "search results" to copy): https://joric.github.io/maps/fallout-london/#search/Arthur
* You can Ctrl-click or middle-click on a quest or on the inventory item to go directly to its [Fallout Wiki page](https://fallout.wiki/wiki/Mod:Fallout_London/There_You_Are).
 
### Keyboard Shortcuts

* Press <kbd>R</kbd> (or click compass) to reset rotation and toggle 2D/3D mode (rotate the map with the right mouse button).
* Press <kbd>C</kbd> to center, <kbd>W</kbd>, <kbd>A</kbd>, <kbd>S</kbd>, <kbd>D</kbd> to move, <kbd>Q</kbd> and <kbd>E</kbd> to rotate, <kbd>Z</kbd> and <kbd>X</kbd> to change pitch, <kbd>T</kbd> and <kbd>G</kbd> to scale.
* Press <kbd>1</kbd> ... <kbd>6</kbd> to switch between maps (you don't have to, all markers are available in London).
* Use arrows <kbd>↑</kbd> and <kbd>↓</kbd> to navigate through the text search results.

## The Game

### Console Commands

Fallout 4 has console commands, allowing to travel (press <kbd>`</kbd> in the game to open console).

* Use `tgm` for god mode, `sgtm <multiplier>` to fast forward cutscenes, `set gamehour to <hour>` to set day time.
* Teleport to any marker (or the item) with `player.moveto <RefID>` (click crosshair icon in the popup to copy RefID).
* If RefID doesn't work when you're trying to jump to the item, get close to the location, so the item spawns first.
* Get items with `player.additem <FormID> <Quantity>` or `player.placeatme <FormID>` (click # icon to copy FormID).
* Add quest with `startquest <QuestID>`, finish with `completequest <QuestID>`, set stage with `setstage <QuestID> <int>`.
* Click on any door in the console mode and type `unlock` to open. Use `disable` to remove items blocking the door.
* Use `tcl` for noclip. If it stops working, deselect the item (click empty space or type `prid` to reset target).
* It's possible to fly with `tfc`, and `tfc 1` additionally freezes all animations, useful for screenshots. Esc to quit.
* To find item by name, use `help "<substring>" 0`, that will show all the info that you can get from the text search.
* To add perks use `player.setlevel <number>`, then you can add actual perks (e.g. Hacker) in the Pip-Boy menu.
* Use `tmm 1` to open all markers on the game map.

### Mods

Don't need a mod manager, copy dll/ini to Data/F4SE/plugins folder and they work. Make sure you get mods for 1.10.163.

I've benchmarked a bunch of mods that speed up the game. This test runs on a "hot" SSD (i.e. it's the best result):

* Load Westminster using [Long Loading Times Fix](https://www.nexusmods.com/fallout4/mods/73469) with [this](https://gist.github.com/joric/f4a33bb0f104f53b17d99bd89363a1a8) config (from me): 7 seconds. Has Rusty Faces issue.
* Load Westminster using [High FPS Physics Fix](https://www.nexusmods.com/fallout4/mods/44798) with [this](https://gist.github.com/joric/b8b15a5cab444a3059fd5f5ed7d7f9c2) config (from Discord): 27 seconds. Also see [Reddit](https://www.reddit.com/r/fallout4london/comments/1egx2hc/ultimate_solution_for_fast_loading_not_using_fast/).
* Load Westminster using [Buffout 4](https://www.nexusmods.com/fallout4/mods/47359) only (comes with the game since 1.01 update): 54 seconds.

It's also recommended to disable weapon debris (you can do it in the graphics settings of the Fallout 4 launcher).

## Development

To install updates, go to https://www.gog.com/en/game/fallout_london, download GOG Galaxy, "install" the game (it's not the game but rather another installer) into temporary directory (e.g. "E:\Games\Fallout London"), then run the game from GOG Galaxy launcher and click update, the game installs into Fallout 4 directory, e.g. "E:\Games\Fallout 4 GOTY"), then run the game from the launcher as usual.

### TL;DR

* To export markers: copy (symlink) [Export Markers.fo4pas](https://github.com/joric/maps/blob/main/fallout-london/scripts/Export%20Markers.fo4pas) to the [[FO4Edit|Tools#xedit]] scripts directory, **make sure the symlink (or copy) has .pas extension**. Run FO4Edit, Press Ctrl+Shift+D. It exports `../markers.json` (relative to `FO4Edit.exe`).
* To add new marker entities, search for item id in FO4Edit, learn the export script source on how to add items.
* To find entities in the game, use `player.moveto <ref_id>` to teleport, open console, click item, see id.

### Images

* Download BAE (Bethesda Archive Extractor) from https://www.nexusmods.com/fallout4/mods/78/
* Extract the map image (`WorldMap_d.DDS`), it's in the `textures13.ba` (e.g. search in `*textures.ba2` by "pip-boy").
* Use [gentiles.py](https://github.com/joric/maps/blob/main/fallout-london/scripts/gentiles.py) to make tiles: `py gentiles.py -t png -w 512 WorldMap_d.DDS 0-2 ..\tiles\LondonWorld`.

### Markers

There are about 500 static map markers (Form ID 0x10). I've placed them all under the "Markers" group to toggle with a click.

I export Pip-Boy markers directly from the game ESM files, using the [xEdit](https://www.nexusmods.com/fallout4/mods/2737/) tool.
There are other tools (see the [[Tools]] article), but xEdit is the most advanced so far. The downside is it uses Pascal scripting and nobody likes Pascal.

* Copy [Export Markers.fo4pas](https://github.com/joric/maps/blob/main/fallout-london/scripts/Export%20Markers.fo4pas) to xEdit scripts as *.pas, right click on any esm in the tree view, click "Apply Script..."
* Alternatively, you can just click on *.fo4pas file and it launches xEdit and runs export automatically (see [#655](https://github.com/TES5Edit/TES5Edit/issues/655))
* While in xEdit, you can also play with a built-in [Worldspace browser](https://github.com/TES5Edit/TES5Edit/blob/dev-4.1.6/Build/Edit%20Scripts/Worldspace%20browser.pas) script (press Alt+F3 to see markers/locations).

The result is here: [markers.json](https://github.com/joric/maps/blob/main/fallout-london/markers.json) (I also export some of the Worldspace transformations info).

Markers are "placed objects" in the worldspace cells so their object signature is REFR.
They can be found in by collecting references to "Map Marker" entries, they have Form ID 0x10 and "STAT" signature ("Static" subtree), click on the "References" tab to see all references in xEdit.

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

### Items

Items are "placed objects", they have REFR signature and a reference to the base form ID, with an exception that NPCs are placed using ACHR, not REFR. To find an NPC's reference, click on the NPC and look at the "Referenced By" tab at the bottom. You can Ctrl-click to go straight to the record.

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

It is also possible to query a collection of references by the item form ID (file index usually matches load order):

```pas
item := RecordByFormID(FileByIndex(8), $00023736, False); // Stimpack
for i := 0 to Pred(ReferencedByCount(item)) do begin
  e := ReferencedByIndex(items, i);  
  r := LinksTo(ElementBySignature(e, 'NAME'));
  if not Assigned(r) then continue;
  // e is instance, r is base item
end;
```

#### Magazines

There may be a discrepancy between the Editor ID numeration and perk names. There are no issue numbers in the game, they are not showing anywhere in the inventory or on the cover. The only tangible thing is the perk name, and sometimes the Editor ID doesn't match the perk name. Though perk names don't seem to show anywhere in the inventory list either.

Property | Dan Rage in Hackney | Dan Rage in London
---|---|---
Image | ![dan rage in hackney](https://github.com/user-attachments/assets/a010b6da-9903-4c30-bcff-a57643c4f9e4) | ![dan rage in london](https://github.com/user-attachments/assets/72ee19d8-79ef-43bb-812a-9bd366e6be40)
RefID | [072DA509](https://joric.github.io/maps/fallout-london/#072DA509) | [072DBCF8](https://joric.github.io/maps/fallout-london/#072DBCF8)
EditorID | PerkMagAstoundinglyAwesomeTales13 | PerkMagAstoundinglyAwesomeTales12
Perk ID | 00169698 | 00169696
Perk Name | Dan Rage 10 | Dan Rage 13 
Perk&nbsp;Description | Gain +5 Radiation Resistance. | Do +5% damage against Ghouls.

Apparently there's an UI mod (such as [DEF_UI](https://www.nexusmods.com/fallout4/mods/10654)) that shows Editor ID numeration (PerkMagAstoundinglyAwesomeTales10) on hover instead of a perk name (Dan Rage 5, Gain +5 Poison Resistance) ([Reddit](https://www.reddit.com/r/fallout4london/comments/1eu40xb/another_day_another_search_for_magazines/lvbo0bu/)).

Vanilla Game (1.02) | Modded Game (UI Mod)
---|---
![vanilla](https://github.com/user-attachments/assets/6090711a-c700-4260-bb2b-b96436722180)|![PerkMagAwesomeTales10](https://github.com/user-attachments/assets/28ebe7f0-70cd-45e0-9315-7ba39fd84e0f)


Editor ID cannot be used as an issue number, it's an internal enum (see perk 00169695 in xEdit, use WinningOverride in scripts):

![image](https://github.com/user-attachments/assets/cf5665a9-df48-4055-b090-db53f5f6924f)

You can build your own magazine rack (Furniture - Shelves - Magazine Rack) as on the pictures ([Reddit](https://www.reddit.com/r/Fallout/comments/3sno4q/you_can_build_your_own_magazine_rack_and_fill_it/)).

#### Keys

Note that xEdit creates references for the keys mentioned in the XLOC (Lock Data) of the corresponding door.
The map scans game items and collects all REFR records for the items, so the door and the key may appear as two separate markers at the same coordinates.

It may cause various issues with the Ref ID duplication.
E.g. "HMS Dredge Key" (072F0C99) and "Door" (0006FF48) have the same REFR (07284C7A).

To resolve that, the export script moves referenced keys to the door inventory (since [2f12d030](https://github.com/joric/maps/commit/2f12d030a26dcac1a34a028f46d01dc0e61ca6ff)). If there's a separate key item (not an XLOC one), it stays on the map. If there's no key on the map, it's probably in a door inventory and spawned in a quest. 

Latest version also adds locked doors that require keys but have no teleport (XTEL) properties, basically gates (since [1358f1d1](https://github.com/joric/maps/commit/1358f1d1428a323f610da5d75beae66f318daf10)).

#### Vinyls

There's no marker for Vinyl 0711DD97 ("Don't want to set the world on fire") in Camden. It's a quest reward, you pick up the quest from Audra (072409E3) in Cyberfox ([Reddit](https://www.reddit.com/r/fallout4london/comments/1en7zm3/jorics_fallout_london_interactive_map/ltro62v/)). It doesn't appear in REFR items, looks like its respawn is completely scripted:

* QUST:072B6591 - Objective #3 (Check on Audra) - QSTA (Target) - Alias 000 (Audra)
* Aliases - Alias #0 - ALUA (Unique actor) - Audra (072409E3)
* VMAD - Script Fragments - Script - Script Data - Properties - MISC:0711DD97 (Vinyl Record)

Currently there is no way to place scripted items on the map. They are not in the NPCs inventory either.
The latest update shows scripted items as "fragments" in the end of the quest objectives list.

### Activators

There are a lot of ACTI (activator) items, such as call boxes, terminals, taxis, etc. Yes, there's a taxi system in Westminster:

* https://www.reddit.com/r/fallout4london/comments/1f18dkv/theres_working_taxis_in_westminster/

### NPCs

The export script currently collects all NPCs that have 1 or more quests and all named NPCs. If NPC is not referenced in a quest,
it is displayed as a "walking" icon (since [7d8c290c](https://github.com/joric/maps/commit/7d8c290c4cefff423adb382b5b1c88c7d0f559e5)).

### Quests

Quests have 'QUST' signature. Usually an item is directly referenced by the quest. The export script collects all NPCs that have quests and also collects quests for all currently exported items, using references provided by xEdit.

Direct references don't always work, i.e. in the "Chimney Swept" quest (072BA809) we need either a Peacock Feather (072EE8BA) that has direct reference, or a particular type of Oil. You can unequip your weapon in a Pip-Boy and punch the nearest peacock (Mr. Wobbles) to get a feather.
If we look in the Oil (001BF732) references, there is no QUST but there is an INFO record (072EE89A), that has a bunch "IF" statements for oil items and a Dialog field referring to DIAL (072EE80B) that finally refers to QUST. A screenshot of the INFO entry (072EE89A) from xEdit:

![image](https://github.com/user-attachments/assets/a2d16fc8-afdd-4eb7-a87f-1f4ae1ccb03e)

Processing all those references could be tricky. The map collects script "fragments" that refer to quest items
and adds related quests to the item popup, e.g. "Jail Key" is a fragment of "L'appel du Vide" quest (since [8b3c5d2e](https://github.com/joric/maps/commit/8b3c5d2eb8265dd857bb1c5a3eae2b3a254656e7)).

In "Lay of the land" (QUST 0729B7E4) the main issue is that quest depends on Smythe's Calling Card ([0729B95C](https://joric.github.io/maps/fallout-london/#0729B95C)) that falls through the grating die to physics glitch.
Picking up the card sets quest stage to 40 (there's a script in the card item).
Looking for the quest name in search reveals the card and helps to figure out what we need to continue the quest ([Reddit](https://www.reddit.com/r/fallout4london/comments/1eczz5e/lay_of_the_land_quest_how_do_i_explore_the_crash/)).

### Regions

The map regions, like Westminster or Camden on the London map, don't quite line up with the dedicated Westminster or Camden maps - they're unevenly stretched, clipped, and rotated at odd angles. The game doesn't help here since it doesn't draw markers in the regions. However, it's much more convenient to have everything on one map instead of switching between different maps, so I remapped those world areas onto the London map by hand (each region now has its own offset, scale and rotation). This transform is applied after the world transform that is in the worldspace data (WRLD signature).

Westminster World | Westminster "Region"
---|---
![wmap](https://github.com/user-attachments/assets/7a985fdf-706e-4738-a196-14ecde739064)|![wreg](https://github.com/user-attachments/assets/6dfbdf2e-5c86-4ebb-8360-b6c8c9061daf)

### Cells

The cell is a separate location in the Creation Engine, usually completely isolated from the outside world. There are two types:

* Exterior cells, that have world reference (they just use world coordinates for items).
* Interior cells, that are separate locations using their own coordinate system.

Interior cells have no position on the map, they can be anywhere and only accessible by teleportation. The 3x3 grid in the cell properties has no relation to physical coordinates. The block/sub-block hierarchy is just to speed up the lookup table. The block/sub-block is decided based on the form id of the cell.

Interior cells might be connected to the world in sneaky ways - through a door, a trigger volume, or even through a script. If you've got the FormID of an interior cell and you want to find the exterior door, you've got to dig through the persistent references of DOOR records for that cell and look for the XTEL (teleportation) subrecord.

The trigger volumes that trigger teleports are called AutoLoadDoor (and yes, it is also a DOOR). Look for the "Automatic" flag in FNAM of the door base object. An example door that connects caves in Fallout London cave area is 0715548C.

I haven't quite figured out how to position interior items properly. It's better to export all the doors beforehand and try.
Then you have to apply door positions (and rotations too) to the item, starting from the local cell door, and all way up to the outer door.
It implies BFS search with cutoff and tracking so I don't recommend doing it in xEdit.

Because interior cells are connected to the world only through teleports, they don't necessarily match physically.
Westminster underground cell (it's very large) may be especially problematic, see this Reddit post:

* https://www.reddit.com/r/fallout4london/comments/1et1wr2/westminster_working_metro_stations_pipboy_map_and/

Pipboy map | Actual metro cell view from top
---|---
![ehad1ubt8vid1](https://github.com/user-attachments/assets/3586014f-68b7-40a1-9d40-f6b5db742031)|![y6m4elct8vid1](https://github.com/user-attachments/assets/59cc45d9-954b-4291-8ed0-0c325c4c8647)

Exported data is accurate, all transformations are done on the client. Basically I just do a bit of 2d rotation relative to the exterior door. It works well with Archie for example. Sometimes items are scattered further than the outer buildings, despite there's no scaling. I guess this is just how space in fallout works. Interior cells could be larger from the inside. 

### Progress Tracker

The map saves your local settings in the local data. You can also export settings in JSON using the "save" link. If it doesn't work for some reason, you can open your browser console and copy the site settings from there (Application - Local storage).

## Remapping

It's very hard to remap markers to the real London. The game map is distorted but if we match bounds and move a few markers we could build an improvised warp mesh that moves other markers.

* Video: https://youtu.be/v26xYROaxyo
* Playground: https://joric.github.io/maps/examples/remap/
* Export script: [Export GeoMarkers.fo4pas](https://github.com/joric/maps/blob/main/examples/data/Export%20GeoMarkers.fo4pas)

[![](http://img.youtube.com/vi/v26xYROaxyo/hqdefault.jpg)](https://youtu.be/v26xYROaxyo)

London is really warped after the nuclear war. E.g. compare Biggin Hill Airport and Bromley Police Station locations in the game and [on the real map](https://maps.app.goo.gl/WVdkzpDFo3jLQsTg8). Though, police stations tend to move.

* It's also tough to place "pindars" (British for military bunkers) on the map, most of them are secret.
* Game distances don't really make a lot of sense, you can actually get anywhere on foot.

Using markers as a warp points with global smoothing/power parameters may be not the best idea.
Also it looks like at least half of the location markers have to be placed by hand.

* Maybe it needs warp "regions" to select and transform group of markers into another shape.
* There are about 500 location markers (FormID 0x10) on the map, and even more doors.

## Community Maps

Discord user @fayewyld made a bunch of useful maps. They are kind of large for this wiki (4096x4096 pngs), so they are a bit compressed (use context menu to open images in a new tab). You can get original files in Discord (server is [Team FOLON](https://discord.gg/YxX9PxVX5B)).

<details>
<summary>Large images (click to expand)</summary>

![SPOILER_Game_Map_With_Markings_v16_PNG](https://github.com/user-attachments/assets/5153bd87-b62e-4ce8-bdb9-9d9fab4214ec)
<br>_Game map with markings v16_ ([Discord](https://discord.com/channels/471697060589207572/1234891241184038973/1298470556420804628))

![Game_Map_v17_-_TRANSIT_LINES_PNG](https://github.com/user-attachments/assets/b5282c78-e3f6-4819-a74b-2b8b5cb24dce)
<br>_Transit Lines v17_ ([Discord](https://discord.com/channels/471697060589207572/1234891241184038973/1298682662541725766))

![Temp_Camden_Example_PNG_2](https://github.com/user-attachments/assets/9b2ded60-c614-499d-a4a6-47aa555b1793)
<br>_Camden map comparison_ ([Discord](https://discord.com/channels/471697060589207572/1234891241184038973/1292498524252012716))

</details>

There's also a Google Earth remapping project ([Google Earth](https://earth.google.com/earth/d/1F_bsSUlEwrGgzOnrYTBRa3OITGUuyoST?usp=sharing)) ([Discord](https://discord.com/channels/471697060589207572/1234891241184038973/1298705444952608819)).

![2024-10-23_14_00_09-Google_Earth_Mozilla_Firefox](https://github.com/user-attachments/assets/99715ccb-5298-4021-b0d1-c2ce904d8b16)
<br>_Camelot's one of the ones I managed to hard confirm! It's the Royal Ballet School/White Lodge in the center of Richmond Park._

Also someone updated an earlier Google map that has the other fallout games to include the FOLON ([Google Maps](https://www.google.com/maps/d/viewer?mid=1GP3QtQFvcDiezEVWJ-VnteAULXs&ll=50.314282430363896%2C-6.951493374725468&z=8)).

## Tools

See the [[Tools]] article.

## References

* Fallout London map: https://joric.github.io/maps/fallout-london
* https://www.reddit.com/r/fallout4london/comments/1en7zm3/jorics_fallout_london_interactive_map (Reddit)
* https://en.uesp.net/wiki/Skyrim_Mod:Mod_File_Format (Bethesda file format documentation)
* https://tes5edit.github.io/docs/13-Scripting-Functions.html (xEdit scripting documentation)
* https://github.com/joric/supraland/wiki (Joric's Supraland Wiki)
* https://www.reddit.com/r/stalker/comments/1hd6me2/stalker_2_map_in_full_64k_resolution/