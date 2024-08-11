* Live map: https://joric.github.io/maps/fallout-london/
* GitHub repository: https://github.com/joric/maps/
* Scripts directory: https://github.com/joric/maps/tree/main/fallout-london/scripts/
* Reddit: https://www.reddit.com/r/fallout4london/comments/1en7zm3/jorics_fallout_london_interactive_map
* Discord: https://discord.gg/falloutwiki

## Images

* The map image (`WorldMap_d.DDS`) is in `textures13.ba` (searched in `*textures.ba2`, by pip-boy).
* Run `py gentiles.py -t png -w 512 WorldMap_d.DDS 0-2 ..\tiles\LondonWorld` to make tiles.

## Markers

I export Pip-Boy markers unchanged, directly from the `LondonWorldSpace.esm` and other esm files, using the [xEdit](https://www.nexusmods.com/fallout4/mods/2737/) tool:
* Copy [Export Markers.fo4pas](https://github.com/joric/maps/blob/main/fallout-london/scripts/Export%20Markers.fo4pas) to scripts directory, rename to `*.pas`, right click on any esm, click `Apply Script...`
* Alternatively, you can just click on `*.fo4pas` file and it launches xEdit and runs export automatically (see [#655](https://github.com/TES5Edit/TES5Edit/issues/655))
* While in xEdit, you can also play with a built-in [Worldspace browser](https://github.com/TES5Edit/TES5Edit/blob/dev-4.1.6/Build/Edit%20Scripts/Worldspace%20browser.pas) script (press Alt+F3 to see markers/locations).

The result is here: [markers.json](https://github.com/joric/maps/blob/main/fallout-london/markers.json) (I only export Pip-Boy markers and Worldspace info).

Markers are "placed objects" in the worldspace cells so their object signature is REFR.
They can be found by collecting references to STAT entries (form ID $00000010). You can browse markers in xEdit by selecting "Static" - "Map Marker" in the file content browser and then clicking on the "Referenced By" tab below.

I've noticed the marker coordinates don't quite line up with the Pip-Boy map images, except for the base map. The regions on the base map are all over the place compared to the separate region maps - they're scaled and rotated randomly. The game doesn't help here since it doesn't draw markers in the regions. Long story short, I couldn't find any good way to transform the markers using the game data, so I just tweaked them by hand. Didn't take too long, thankfully.

As for custom export, it's not great. It's way handier to keep all the data on the client side. By the way, if you've managed to turn those whole ESMs into JSON, let me know! I've done this before - you can zip up a 200 MB JSON file to about 10 MB and parse it on the client. Works like a charm.

## Items

Items are usually placed objects, i.e. REFR instanced objects with their own form ID. NPCs are placed by ACHR, not REFR. Click on the NPC, look at the "reference" tab at the bottom, it will show where the ACHR is. You can Ctrl-click on it to go right to the record in question.

There is no reason to iterate over worldspaces and cells. if you go to an item's base record, you'll see a Referenced By tab. you can iterate over item base records, and each of their Referenced By records, and filter for placed objects.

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

It is also possible to query ESM root for the item form ID (file index matches load order):

```pas
items := RecordByFormID(FileByIndex(7), $00023736, False); // Stimpack
for i := 0 to Pred(ReferencedByCount(items)) do begin
  e := ReferencedByIndex(items, i);  
  r := LinksTo(ElementBySignature(e, 'NAME'));
  if not Assigned(r) then continue;
  // e is instance, r is base item
end;
```

I've run into some problems with item coordinates in the outside world. The tricky part is that interior cells don't really belong to the worldspace, even if you try to trace back through the hierarchy and references. The closest thing we've got is this parent location (PNAM) that links to LCTN, but that's not much help either. The item coordinates are all relative to the interior cell, so you've got to figure out how to get to that cell from the outside world. It's a bit of a puzzle.

Now, interior cells might be connected to the world in sneaky ways - through a door, a quest, or even a script. Here's a fun fact: all door references are always persistent. For interior cells, you'll find them in the Persistent cell child group. So, if you've got the FormID of an interior cell and you want to find the exterior door, you've got to dig through the persistent references of DOOR records for that cell and keep an eye out for the XTEL subrecord.

## Navigation

Open world markers don't have any info besides their own coordinates in a top level cell. But you can navigate between them.

* For the open world markers, you can use `player.moveto <marker formID>`, e.g. `player.moveto 0719DC17` (crashed plane).
* For the items in the interior cells, you can use `CenterOnCell <cell editorID>`, e.g. `coc FOLINTEastminsterPilgrim`.

The `player.moveto` command essentially centers the player on the object (use instance id for the items, not the base id).

## References

* https://github.com/TES5Edit (xEdit on GitHub)
* https://www.nexusmods.com/fallout4/mods/2737/ (xEdit on Nexus)
* https://github.com/TES5Edit/TES5Edit/issues/655 (a way to fully automate xEdit)
