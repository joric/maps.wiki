* Live map: https://joric.github.io/maps/fallout-london/
* Scripts directory: https://github.com/joric/maps/tree/main/fallout-london/scripts

## Images

* The map image (`WorldMap_d.DDS`) is in `textures13.ba` (searched in `*textures.ba2`, by pip-boy).
* Run `py gentiles.py -t png -w 512 WorldMap_d.DDS 0-2 ..\tiles\LondonWorld` to make tiles.

## Markers

I export Pip-Boy markers unchanged, directly from the `LondonWorldSpace.esm` and other esm files, using the [xEdit](https://www.nexusmods.com/fallout4/mods/2737/) tool:
* Copy [Export Markers.fo4pas](https://github.com/joric/maps/blob/main/fallout-london/scripts/Export%20Markers.fo4pas) to scripts directory, rename to `*.pas`, right click on any esm, click `Apply Script...`.
* Alternatively, you can just click on `*.fo4pas` file and it launches xEdit and runs export automatically (see [#655](https://github.com/TES5Edit/TES5Edit/issues/655)).

The result is here: [markers.json](https://github.com/joric/maps/blob/main/fallout-london/markers.json) (I only export Pip-Boy markers and Worldspace info).

Though custom exports are bad, it's much more handy to have all the data on the client. If you managed to convert the entire esm to JSON,
let me know. You can zip 200 MB JSON into about 10 MB, and parse it on the client, I've done that before.

* You can also play with a built-in [Worldspace browser.pas](https://github.com/TES5Edit/TES5Edit/blob/dev-4.1.6/Build/Edit%20Scripts/Worldspace%20browser.pas) script (press Alt+F3 in xEdit to see markers/locations).

Tried adding Westminster makers to the London map, it's still kind of skewed and distorted (not uniformly), so it's separate maps for now.

## References

* https://github.com/TES5Edit (xEdit on github)
* https://www.nexusmods.com/fallout4/mods/2737/ (xEdit on Nexus)
* https://github.com/TES5Edit/TES5Edit/issues/655 (a way to fully automate xEdit)
* https://www.reddit.com/r/fallout4london/comments/1en7zm3/jorics_fallout_london_interactive_map
