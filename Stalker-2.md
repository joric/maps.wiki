The PDA tileset is from 1.0.3. Markers were updated to 1.1.4. 

* https://joric.github.io/stalker/ Maptalks OpenGL version (WIP)
* https://github.com/joric/stalker/ Source code

There is no crowdsourcing, all export scripts are in the [scripts](https://github.com/joric/stalker/tree/main/scripts) folder.

## Usage

* Use search to find stuff (searches in current language across all fields).
* Use crosshair icon in the item popup to copy item location and paste it into game console to teleport to the item.
* Click on wikipedia icon in the popup to jump to the [fandom stalker wiki](https://stalker.fandom.com/wiki/) item page.
* Click on list items to copy console commands to execute quest parts related to items.
* Use chain icon to copy backlink map address to clipboard to share with everyone.

## Resources

* Download [FModel](https://fmodel.app/), add undetected game, UE5_1 (you have to set the engine to 5.1, later versions are incompatible).
* Add AES key (Directory - AES): `0x33A604DF49A07FFD4A4C919962161F5C35A134D37EFA98DB37A34F6450D7D386`
* Add mapping (Settings - General - Local Mapping File): [.usmap Mappings file](https://www.nexusmods.com/stalker2heartofchornobyl/mods/116).
* Select all packages (pack, utoc, etc), press "Load". The game directory tree appears in "Folders".
* For binary resources in the object root (e.g. cfg files) select object in the tree, press packages.
* Use "export Raw Data" to save. Exported resources appear in the "Exports" directory by default.
* See https://rentry.org/TravesS2moddingBible for details.

## Localization

The localization asset is `Stalker2/Content/_Stalker_2/Localization/LocalizationDB.uasset` it is in `pakchunk29-Windows.utoc`. Extract it as raw data in FModel, you get .ubulk file. You may need [S2HOC Multi Localization Utility](https://www.nexusmods.com/stalker2heartofchornobyl/mods/540) to convert ubulk file to JSON and vice-versa. (To get the pak name for the asset, load everything in FModel and then search by asset name, it shows the pak. The pak name may change in the future as they just use sequential numbering.)

## Tileset

The PDA map is `Stalker2/Content/GameLite/FPS_Game/UIRemaster/UITextures/PDA/WorldMap/T_WorldMap_UDIM.uasset`. It's a 65536х65536 virtual texture (the data size is over 3GB). It is not an asset FModel can process, you need to extract raw bitmap data and convert it to typical container/format. You can use [[ZenTools|tools#ZenTools]] to extract `T_WorldMap_UDIM.ubulk` from `pakchunk16-Windows.utoc`. The virtual texture is simply a bunch of tiles (in a lossy 6:1 DXT1 format) stiched together (the raw data size would be over 18 GB). I've made a script that can export virtual textures from .ubulk in a custom number of chunks:

* Virtual Texture export script: https://github.com/joric/stalker/blob/main/scripts/vt_simple.py
* Tileset repository wiki (download links): https://github.com/joric/stalker2_tileset/wiki/

### Extras

There are other maps, see: https://github.com/joric/stalker2_tileset/wiki#extras

* extras/wb: `Stalker2/Content/_Stalker_2/maps/WorldMap/T_GLOBAL_MAP_BASE.uasset` (12951x12951 -> 16384x16384, jpg)
* extras/ld: `Stalker2/Content/_Stalker_2/maps/WorldMap/T_WorldMap_LDScheme.uasset` (4096x4096, png)
* extras/s1: https://www.nexusmods.com/stalker2heartofchornobyl/images/212 (8599x7452 -> 8192x8192, png)

"LD" in T_WorldMap_LDScheme.uasset possibly means "Low Detail". Or "Longer Days". Or "Last Day". Not sure.

## Regions

Regions were autotraced from `T_Regions_Map.uasset` to SVG https://joric.github.io/stalker/scripts/T_Regions_Map.svg, edited to match `T_GLOBAL_MAP_BASE.uasset` and exported to geojson with [svg2geojson](https://github.com/Phrogz/svg2geojson).
Geometry size is 8192x8192, it's virtually impossible to edit 100k+ units large SVG's, you'd have to scale it on the client.

To calculate polygon centroid (NOT the average of polygon bounds) to place a label, leaflet polygons have `.getCenter()`, but the polygon has to be added to the map (I had to add/remove it on loading). To calculate if point is in polygon you can use either mouse events (which are not always usable), or the [Leaflet.PointInPolygon](https://github.com/hayeswise/Leaflet.PointInPolygon) plugin (for leaflet).

The region markers are in `/Stalker2/Content/GameLite/GameData/MarkerPrototypes.cfg`.

Also see `Stalker2/Content/LevelBitmaps/T_Regions_Map.uasset` it's a texture that marks regions.
Every region is different color. It's not very web friendly because it needs pixel access. The png file ([T_Regions_Map.png](https://joric.github.io/stalker/scripts/T_Regions_Map.png)) is just 20 kb though.

## Markers

Stalker 2 uses UE5 blueprints with a proprietary plugin that stores all the metainfo in .cfg files. Most of the marker data is in the .cfg files that are in the `Stalker2/Content/GameLite/GameData/SpawnActorPrototypes` folder.

* The base export script is here: https://github.com/joric/stalker/blob/main/scripts/build_markers.py

For the markers you'd have to scan all .cfg files in GameData and extract spawn coordinates and other properties. I personally just use FModel to export all .cfg files as raw data, then read them from the disk.

I got about 60k markers from .cfg files. It does not include desctuctible objects (ESpawnType::DestructibleObject, e.g. pots), because it would be 120k+ markers. Still lacks reference info such as quests and container spawns.

To identify the markers, draw them all in the square CRS (about 812900 units wide) and compare them to what's happening in the game.

The 812900 is the largest landscape allowed in UE5 (8129x8129, NOT 8192) with 100x scaling, see [UE5 Techincal Guide](https://dev.epicgames.com/documentation/en-us/unreal-engine/landscape-technical-guide-in-unreal-engine).

### OOB Markers

Some markers appear out of bounds. Markers at the top left corner are partially because they are not filtered by level name and they have their own coordinate system. They should be filtered by WorldMap_WP (except some service markers). Markers at the top right are totally legit, there is a test site on the main map.

If you look at `Stalker2/Content/GameLite/GameData/SpawnActorPrototypes` there's plenty of maps: `map_P_TeleportHouse_01`, `Skif_Home Underground_Base`, `StuffTestMap`, etc. Partially they are cutscene footage, partially test maps, some of them must be "interior cells" accessible via triggers.

## Items

There are a lot of markers in MarkerPrototypes, SpawnActorPrototypes and other cfg files but quite a few items are still in umap as blueprints,
so there are two sources of items, CFG files and UMAP files.

### CFG Items

They are exported from CFG files (created by a proprietary GSC plugin). It'a pretty straightforward, you just scan all of them and collect coordinates. You can extract them in bulk as raw data (uasset), there is about 300 megs of CFG files.

* `Exports/Stalker2/Content/GameLite/GameData`
* `Exports/Stalker2/Content/GameLite/DLCGameData`

#### NPCs

Usually spawned as ESpawnType::Obj. Generally, there is a ton of `BP_NPC_*` classes in `WorldMap_WP.json` but their references to .cfg files are yet to find. Sidorovich seem to linked via `// BP_NPC_Sidorovich` comment in `50D530D64ECEC8C5C8499C95EA5BA59B.cfg`, there's a single reference to a blueprint in WorldMap.uasset.

```json
        {
          "Key": "BP_NPC_Sidorovich_3217c273e24247d6",
          "Value": "NavigationDataChunks_L0_X7Y48_DL0"
        },
```

It also has `SpawnedPrototypeSID = Sidorovich` field. It's overlapped with a lot of other markers. The location is precise though, the underground bunker path really goes there and makes an U-turn. If you teleport to his marker's location (`XTeleportTo 443589.238372 654426.936737 -3010.04712`) you'll land precisely on his head.

#### Stashes

Stashes use generators to generate random items. Some things are completely scripted, e.g. the stash on top of the water tower (with SID `7E0BEBD44F766B65C019A1AF34907893`) does not have a generator, it's is filled in `QuestNodePrototypes\SQ01.cfg`:

```cfg
   Conditions : struct.begin
      [0] : struct.begin
         [0] : struct.begin
            ConditionType = EQuestConditionType::ItemInContainer
            ConditionComparance = EConditionComparance::Equal
            TargetItemContainer = 7E0BEBD44F766B65C019A1AF34907893
            ItemPrototypeSID : struct.begin
               VariableType = EGlobalVariableType::String
               VariableValue = RU_X4Scope_1
            struct.end
            ItemsCount : struct.begin
               VariableType = EGlobalVariableType::Int
               VariableValue = 0
            struct.end
         struct.end
      struct.end
```

Generators refer to item prototypes that have their own `LocalizationSID`, e.g. `Stash_Blueprint_M860_Upgrade_1` generator refers to `ItemGeneratorPrototypes.cfg` and `Blueprint_M860_Upgrade_1` that refers to the `BlueprintPrototypes.cfg` record:

```json
    "Blueprint_M860_Upgrade_1": {
      "refkey": "BlueprintTemplate",
      "SID": "Blueprint_M860_Upgrade_1",
      "LocalizationSID": "GunM860_Upgrade_Attachment_Mag",
      "FittingWeaponsSIDs": {
        "[0]": "GunM860_SG"
      }
    },
```

And finally in the string table there are two records related to `GunM860_Upgrade_Attachment_Mag`:

*  "sid_upgrades_GunM860_Upgrade_Attachment_Mag_name": "Magazine Feed"
*  "sid_upgrades_GunM860_Upgrade_Attachment_Mag_description": "The addition of a magazine feed allows for markedly faster reloading."

#### Hubs

Hub is basically a building that closes the doors on attack. There are may be multiple hubs per location (e.g. Zalissya has a main building and a side building). Game map seem to deduplicate those hubs (same location hubs have the same `MarkerSID` but different `SID`), use average coordinates and `CloseDoorRadius` for the hub radius (orange color). They are actually "bases" on the game map but the corresponding markers have the `ESpawnType::Hub` type.

#### Weapons

Use file search (Packages - Search) to find files by name. Most object properties are in the GameLite/GameData directory.

* Item descriptions use `*Prototypes.cfg`, akin to YAML but nested, parse it line by line ([scripts](https://github.com/joric/stalker/tree/main/scripts)).
* Base weapon descriptions are in `Content/GameLite/GameData/ItemPrototypes/WeaponPrototypes.cfg`.
* Weapon shooting patterns use ordinary JSON files, search for ShootingPatterns. Shotgun uses 8 bullet patterns (apparently randomly selected, see [shotgun_pattern.html](https://gist.github.com/joric/c07e9c27dd7ab8067fdd908498eea8b9)).
* There is csv about weapon properties `Exports\Stalker2\Content\GameLite\GameData\xls\WeaponPrototypes.csv`
* Also a csv about faction relations: `Exports\Stalker2\Content\GameLite\GameData\Relations.csv`
* Caliber upgrade, see ChangeCaliber045Effect in UpgradePrototypes.cfg
* Weapon models are mostly in nanite format, there are no hires LODs.

### Blueprint Items

They are exported from Umap files (standard UE5 maps). Extracting items from umap files is a little bit more complicated you export umap binaries as json files (e.g. in FModel). There is about 70 GB map cell data in json.

* `Stalker2/Content/_Stalker_2/maps/_Stalker2_WorldMap`
* `Stalker2/Content/_Stalker_2/maps/_Stalker2_WorldMap/WorldMap_WP/_Generated_`

You can export individual cells (`_Generated_` folder), but you need them all for the complete map anyway.
You can find cell name by Blueprint UAID in `Stalker2/Content/_Stalker_2/maps/_Stalker2_WorldMap/WorldMap_WP.json`.

Umap files contain important items such as `BP_DoorView`, `BP_CodeLock`, and `BP_Cardlock`. You need those to complete the map.
I use Blueprint Guid as sid for Blueprint items (without dashes) if Guid exists, otherwise it falls back to Blueprint UAID.

Blueprint UAID looks like `BP_PlayerStash_C_UAID_00D861D9738D0AC601_1932023010`, it's unique for every blueprint instance.

#### Personal Items

CA_lie_bed contextual action determines a usable bed, but not player's. There are no player's beds or chests coordinates in cfg files.
All those items are blueprint classes in .umap files, namely `BP_Bed_OnBed_C` and `BP_PlayerStash_C`.
There are no references from .cfg files besides "PlayerStash" in `ItemContainerPrototypes.cfg` and multiple "AddToPlayerStash" flags.

E.g. `Stalker2/Content/_Stalker_2/maps/_Stalker2_WorldMap/WorldMap_WP/_Generated_/MainGrid_L0_X6Y38_DL0`:

```json
  {
    "Type": "SkeletalMeshComponent",
    "Name": "SkeletalMeshComponent",
    "Outer": "BP_PlayerStash_C_UAID_00D861D9738D0AC601_1932023010",
    "Class": "UScriptClass'SkeletalMeshComponent'",
    "Template": {
      "ObjectName": "SkeletalMeshComponent'Default__BP_PlayerStash_C:SkeletalMeshComponent'",
      "ObjectPath": "/Game/GameLite/Blueprints/Interactable/ItemContainers/BP_PlayerStash.12"
    },
    "Flags": "RF_Transactional | RF_DefaultSubObject | RF_WasLoaded | RF_LoadCompleted",
    "Properties": {
      "RelativeLocation": {
        "X": 447012.34,
        "Y": 653230.0,
        "Z": -2798.65
      },
      "RelativeRotation": {
        "Pitch": 0.0,
        "Yaw": 94.08129,
        "Roll": 0.0
      },
      "PrimaryComponentTick": {
        "EndTickGroup": "ETickingGroup::TG_PostPhysics"
      }
    }
  },
```

To find items you look for the partition section in the global map, e.g.

* `/Stalker2/Content/_Stalker_2/maps/_Stalker2_WorldMap/WorldMap_WP.umap`:

```json
        {
          "Key": "BP_PlayerStash_C_UAID_00D861FD685406C601_2081831329",
          "Value": "MainGrid_L0_X12Y17_DL0"
        },
```

Then you look for the skeletal or static mesh component in the `MainGrid_L0_X12Y17_DL0` partition in the `_Generated_` folder.

See the map location here: https://github.com/joric/stalker (it's Rookie Village, in Cordon region).

Some personal items are in those strange DLxxx cells, e.g. the Wild Island bed:

```json
        {
          "Key": "BP_Bed_OnBed_C_UAID_00D861FD685406C601_2144311330",
          "Value": "MainGrid_L0_X12Y17_DL6ABA6B9"
        },
```

The nearby locker is in the ordinary DL0 cell though:

```json
        {
          "Key": "BP_PlayerStash_C_UAID_00D861FD685406C601_2081831329",
          "Value": "MainGrid_L0_X12Y17_DL0"
        },
```

Looks L0 is static but DL changes e.g. `MainGrid_L0_X12Y17_DL6ABA6B9`. That must be an update or a revision of the cell.

The cell of the grid may be calculated from latlng of the marker. The global L0 grid is 256x256 cells ranged from -128 to 128.

```js
  let latlng = e.target.getLatLng();
  let w = getMapSize(mapId); // 8129000
  let x = Math.floor((latlng.lng / w - 0.5) * 128);
  let y = Math.floor((latlng.lat / w - 0.5) * 128);
  console.log(`marker cell: MainGrid_L0_X${x}Y${y}_DL0`)
```

Levels in grid cells can vary from L0 to L6 (there are just 4 L6 cells), but most items are in L0.

Teleporting to items: https://www.reddit.com/r/stalker/comments/1h16xl0/uetools_teleportation_coordinates_for_personal/

#### Scanners

Scanners are about the same as personal items, there are no scanner locations in .cfg files, only in .umap. Scanner classes found in maps are: `{'BP_TopazScanner_Overworld_C': 10, 'BP_TopazScanner_Prologue_C': 3, 'BP_TopazScanner_Broken_C': 2}`.

The issue is that some scanners are not in MainGrid cells but in NavigationDataChunks that also apparently have different grid size and geometry.

E.g. calculated main grid coordinates for this scanner are MainGrid_L0_X-3Y5 but it is in another cell:

`markers_custom.json` (calculated grid cell is `MainGrid_L0_X-3Y5`):

```json
{
  "type": "Feature",
  "geometry": {
    "type": "Point",
    "coordinates": [
      388559.34,
      439655.5,
      -76.96184
    ]
  },
  "properties": {
    "title": "BP_TopazScanner_Broken_C",
    "description": "Custom::CustomItems",
    "sid": "BP_TopazScanner_Broken_C_UAID_E8F40804416421EB01_1830797462_f978980b22bbf712",
    "cell": "NavigationDataChunks_L0_X-4Y6_DL0"
  }
}
```

`NavigationDataChunks_L0_X-4Y6_DL0.json`:

```json
  {
    "Type": "SceneComponent",
    "Name": "RootComponent",
    "Outer": "BP_TopazScanner_Broken_C_UAID_E8F40804416421EB01_1830797462_f978980b22bbf712",
    "Class": "UScriptClass'SceneComponent'",
    "Template": {
      "ObjectName": "SceneComponent'Default__BP_TopazScanner_Broken_C:RootComponent'",
      "ObjectPath": "/Game/_STALKER2/GameDesign/InteractiveObjects/TopazScanner/BP_TopazScanner_Broken.9"
    },
    "Flags": "RF_Transactional | RF_DefaultSubObject | RF_WasLoaded | RF_LoadCompleted",
    "Properties": {
      "RelativeLocation": {
        "X": 388559.34,
        "Y": 439655.5,
        "Z": -76.96184
      },
      "RelativeRotation": {
        "Pitch": 0.0,
        "Yaw": -196.34575,
        "Roll": 0.0
      }
    }
  },
```

Looks like grid offsets are off by one, probably grid dimensions are wrong (it's rather 147 than 128 for the navigation chunks).
The nearby scanner in cell MainGrid_L0_X-8Y8 is calculated correctly with cell size 128 though.
Either the cell size is different or the grids may be shifted relative to each other.

#### Triggers

Looks like even with 60k markers the map lacks quite a lot of stuff. E.g. in Rookie Village. This seems important:

* Content/GameLite/GameData/ContextualActionBlueprintPrototypes/CA_Quest_Hub_Survey_PDA.cfg
* Content/GameLite/GameData/ContextualActionNodePrototypes/CA_Quest_Hub_Survey_PDA.cfg

There's a trigger volume 48716F37408178733ECBE58FB6F4613B in the basement that has references from other files, e.g. Content/GameLite/GameData/SpawnActorPrototypes/WorldMap_WP/46E399AC4C52E90CC5AA0CA869E16653.cfg (ESpawnType::Shelter) it's referred as one of 5 "volumes" that are probably a list of shelters, scattered around the village:

```js
            "[5]": {
              "data": {
                "Volume": "48716F37408178733ECBE58FB6F4613B",
                "ShowMarker": "true",
                "NumOfContextualActions": 0,
                "RestrictorVolume": "0E1EBF084B4DC5EF59FC55A3366ED8D1"
              }
            }
```

The "RestrictorVolume" doesn't appear in .cfg files either.

The trigger next to the player's bed in Zalissya (CD0767DC4762AD400AE9C695678C180C) appears to be a door trigger.

Looks like it's not a chest, but rather a door. The chest marker coordinates appear to be elsewhere, not in cfg files.

```js
  "SpawnActorPrototypes/WorldMap_WP/Zalesie_Hub_LogicLevel_WP/CD0767DC4762AD400AE9C695678C180C.cfg": {
    "CD0767DC4762AD400AE9C695678C180C": {
      "comment": "BP_TriggerPlaceholder_C_UAID_F02F748759C804E201_1557333093",
      "data": {
        "SID": "CD0767DC4762AD400AE9C695678C180C",
        "NodePrototypeVersion": 10,
        "SpawnOnStart": "false",
        "LevelName": "WorldMap_WP/Zalesie_Hub_LogicLevel_WP",
        "PlaceholderActorGuid": "AG76FBPJFAK1U6BDF139727E2",
        "PlaceholderMapPath": "/Game/_Stalker_2/maps/_Stalker2_WorldMap/QuestLevels/Zalesie_Hub_LogicLevel_WP",
        "SpawnType": "ESpawnType::Trigger",
        "TriggerShape": "ETriggerShape::Cylinder"
      }
    }
  },
```

It is cross-referenced in a quest `Content\GameLite\GameData\QuestNodePrototypes\Zalesie_Hub.cfg`:

```js
    "Zalesie_Hub_OnTriggerExitEvent_5": {
      "data": {
        "SID": "Zalesie_Hub_OnTriggerExitEvent_5",
        "NodePrototypeVersion": 1,
        "Repeatable": "true",
        "QuestSID": "Zalesie_Hub",
        "NodeType": "EQuestNodeType::Trigger",
        "LaunchOnQuestStart": "true",
        "EventType": "EQuestEventType::OnTriggerExit",
        "TrackBeforeActive": "false",
        "TargetQuestGuid": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
        "TriggerQuestGuid": "CD0767DC4762AD400AE9C695678C180C",
        "bTriggersByAnybody": "false",
        "TriggerAction": 1,
        "RequiredSquadMembers": "ERequiredSquadMembers::AnyMember",
        "ReactType": "ETriggerReact::ReactOnAlive"
      }
    },
```

#### Teleports

There are blueprint classes `BP_Teleport_Portal_Bubble_C` (in .umap) that work as teleports.
The teleports have EndPoint property, that is the target (uses relative coordinates): 

```js
  {
    "Type": "BP_Teleport_Portal_Bubble_C",
    "Name": "BP_Teleport_Portal_Bubble_C_UAID_30D042F7BCC8A5F901_1359435754",
    // ...
      "EndPoint": {
        "Translation": {
          "X": -5273.8975,
          "Y": -5.0,
          "Z": 312.0
        }
      },
```

There are also `BP_TeleportPlaceholder_C` classes, but they don't seem to have any representation in the world tiles. There are references to teleport placeholders, e.g. `B29F394A4F431CD6BD7FB7A1D6CBC683` refers to `BP_TeleportPointPlaceholder_C_UAID_2CF05D9D9CF6A6E501_1235471597`, but the exact 
mechanics is yet unclear.

The teleport target `BP_Teleport_Portal_Bubble_C_UAID_30D042F7BCC8A5F901_1538757755` (near the elevator, `927C1F97416A55D00195298B60BBE3B1`) seems off,
it should be on the roof above the pillow anomaly (`1E5622954B9C4C06EBAE87882B1EAA92`). Currently there are no placeholders or other markers nearby. Maybe the target translation is relative to something else. Rotation does not fix it.

#### Doors

Similar to personal items, all doors are in umap files, namely `BP_DoorView_C` and `BP_Stalker2Door_C` classes (the latter is rare).
They have `bIsLocked` flag. 

Console commands are "XUnlockDoor DoorUID" or "XOpenDoor DoorUID". Those commands may be an obsolete, most of Stalker 1 commands simply don't work for Stalker 2. I couldn't make those commands work neigher for door guid not for signal receivers guids.

Stalker 2 doors are controlled through signals there are tons of actors besides doors such as: OpenDoorReceiver, CloseDoorReceiver, LockDoorReceiver, UnlockDoorReceiver, PeekDoorReceiver, ForceOpenDoorReceiver, ReceiverOn (for bunker doors), etc. Each of those entities have its own guid.

I use Blueprint guid as sid (without dashes). E.g this door:

```js
  {
    "Type": "BP_DoorView_C",
    "Name": "BP_DoorView_C_UAID_00D861D9738DACC701_1632770753",
    "Outer": "PersistentLevel",
    "Class": "BlueprintGeneratedClass'/Game/GameLite/Blueprints/Interactable/Doors/BP_DoorView.BP_DoorView_C'",
    "Template": {
      "ObjectName": "BP_DoorView_C'Default__BP_DoorView_C'",
      "ObjectPath": "/Game/GameLite/Blueprints/Interactable/Doors/BP_DoorView.4"
    },
    "Flags": "RF_Transactional | RF_WasLoaded | RF_LoadCompleted",
    "Properties": {
      "Guid": "989D3D6F-4331FA42-A247E2B8-52033976",

```

Will be exported as:

```js
      "properties": {
        "sid": "989D3D6F4331FA42A247E2B852033976",
        "outer": "BP_DoorView_C_UAID_00D861D9738DACC701_1632770753",
        "type": "ESpawnType::CustomMarker",
        "name": "EMarkerType::Door",
        "cell": "Terrain_L0_X0Y4_DL0",
        "locked": true,
        "unlock": "F9D31E94422EE7118FE314A925B14526"
      }
```

The unlock guid is picked from here:

```js
  {
    "Type": "SignalReceiverComponent",
    "Name": "UnlockDoorReceiver",
    "Outer": "BP_DoorView_C_UAID_00D861D9738DACC701_1632770753",
    // ...
    "Flags": "RF_Transactional | RF_DefaultSubObject | RF_WasLoaded | RF_LoadCompleted",
    "Properties": {
      // ...
      "Guid": "F9D31E94-422EE711-8FE314A9-25B14526"
    }
  },

```

There are more door types, namely (this is a list of prefixes, class naming may vary):

```python
    'BP_InteractableDoor': 'EMarkerType::Door',
    'BP_BunkerDoor': 'EMarkerType::Door',
    'BP_TrainDoor': 'EMarkerType::Door',
    'BP_Stalker2Padlock': 'EMarkerType::PadLock',
    'BP_Stalker2Door': 'EMarkerType::Door',
    'BP_Stalker2PhysicsDoor': 'EMarkerType::Door',
    'BP_gen_security_door_': 'EMarkerType::Door',
    'BP_TrainDoor': 'EMarkerType::Door',
    'BP_DynamicObject_2states_final': 'EMarkerType::Door', # see BP_CodeLock_C_UAID_00D861D9738D06F901_1800936926
```

#### Keypads

There are two classes BP_Cardlock and BP_CodeLock that are kind of interchangable, I guess the latter was added later as it sometimes uses Cardlock UAID naming. They send unlock signals to doors using the door unlock guid.

To find the keycode you just search for "CodeComponent" and there's a field `"CorrectCode": "1268"` or whatever. E.g. see `MainGrid_L0_X2Y39_DL0.json`.

A good keypad door to investigate is `BP_DoorView_C_UAID_00D861D9738DACC701_1632770753` in `Terrain_L0_X0Y4_DL0`. The key code is `1268`. Teleport to door with `XTeleportTo 422465.97 656694.56 874.8045`.

Keypad door to armory opens with code 8506. You get the code from `sid_notes_E11_MQ04_Protocol78_Instruction_body`.
It appears to be `BP_DoorView_C_UAID_18C04D7E659CAACD01_1306808572` in `Props_L0_X-16Y17_DL0`. The unlock receiver there is `6BEF6BCA447D12A3111C5FBD18434A24` it appears in `Props_L0_X-16Y17_DL0.json`.

Note sometimes there are two signal senders that use the same guid, do don't deduplicate there.

#### Keys

Quests (in CFG files) usually use UnlockDoorReceiver guid as a reference to a door (via "SignalReceiverGuid" property).

There is a quest section that opens the door with `North Checkpoint Key`. If you check string table it refers to `E02_MQ03_RihterNorthKey` that's used in quest E02_MQ03. The unlock guid `C151CEF94F982C95F2292FA661D3CC18` is directly linked to `BP_DoorView_C_UAID_D8BBC11C280D10D201_1504827848` in `Props_L0_X-2Y16_DL0`.

```js
    "E02_MQ03_C05_SendSignal_KPP_NorthExit_Unlock": {
      "SID": "E02_MQ03_C05_SendSignal_KPP_NorthExit_Unlock",
      "NodePrototypeVersion": 2,
      "QuestSID": "E02_MQ03_C05",
      "NodeType": "EQuestNodeType::SendSignal",
      "Launchers": null,
      "SignalReceiverGuid": "C151CEF94F982C95F2292FA661D3CC18"
    },
```

You can trace this section back to parent quest to figure out how the keys work. Looks like the door opens the moment you pick up the key.

E.g. the `SQ03_SendSignal_OpenHouse` subquest that opens a 2-state object (removes floor debris and opens the cave entrance) is opened by a series of events related to a "Subbota" character, i.e. `SQ03_Technical_SubbotaTalked`, `SQ03_AddNote_Subbota` when you get `MaksSubbotaPDANote`. You can trigger it using `XStartQuestNodeBySID SQ03_AddNote_Subbota` or you can spawn the character using `XStartQuestNodeBySID SQ03_P_SpawnObjectNPCMonster_MaksSubbota` but he doesn't have the note on him, you get it during Subbota-related quests.

#### Interactive Objects

There are more interactive objects, such as BP_Lever, BP_Padlock, BP_Button, BP_Latch, BP_Valve. They use mechanics similar to keypads.

## Quests

Examples:

* `E01_MQ01` is the 1st quest ("sid_journal_E01_MQ01_Name": "There and Back Again")
* `E02_MQ01` is the 2nd quest ("sid_journal_E02_MQ01_Name": "A Tough Awakening")

Further paths are relative to `Stalker2/Content/GameLite/GameData`.

The `Scripts/OnGameLaunch/OnGameLaunchScripts.cfg` file seem to have all the quest sequence but commented out.

* Game launches `Scripts/OnGameLaunch/OnGameLaunchScripts.cfg` that runs `OnGameLaunchScripts_E01_MQ01.cfg`.
* `OnGameLaunchScripts_E01_MQ01.cfg` runs `rootgraph_E01_MQ01` which is listed in `QuestNodePrototypes/rootgraph.cfg`.
* The output pin of `rootgraph_E01_MQ01` is `E01_MQ01_End` which is listed in `E01_MQ01.cfg`.
* `E01_MQ01_End` runs `E01_MQ01_Finish` that has `JournalAction = EJournalAction::Finish`.
* The output pin of `rootgraph_E02_MQ01` is `E02_MQ01_End` which is listed in `E02_MQ01.cfg`.

We cannot pin quests to exact map locations. Mission is related to multiple items scattered across the map.
The proper thing to do is to add quest references to items, akin to [[Fallout-London]].

The `EQ110_HermitPDA` is added to `06FA06464829ACE48D0D6CBBD1962021` backpack (that already has `EQ110_QSBIG_OtshelnikStash`) via quest connector `EQ110_P.cfg`:

```js
  "EQ110_P_ItemAdd_EQ110_HermitPDA": {
      "SID": "EQ110_P_ItemAdd_EQ110_HermitPDA",
      "NodePrototypeVersion": 1,
      "QuestSID": "EQ110_P",
      "NodeType": "EQuestNodeType::ItemAdd",
      "Launchers": {
        "[0]": {
          "Excluding": "false",
          "Connections": {
            "[0]": {
              "SID": "EQ110_P_Technical",
              "Name": null
            }
          }
        }
      },
      "TargetQuestGuid": "06FA06464829ACE48D0D6CBBD1962021",
      "ItemSID": "EQ110_HermitPDA",
      "ItemsCount": 1,
      "AddToPlayerStash": "false"
    },
```

## Misc

Hints from STALKER G.A.M.M.A discord (https://discord.gg/8qg377vE54) and other sources, added comments.

### Item Properties

_items on the ground are split into ~80k cfg files, not all of them are items tho, but its still thousands or tens of thousands of individual cfgs that contain the loose items pakchunk0-Windows\Stalker2\Content\GameLite\GameData\SpawnActorPrototypes\WorldMap_WP_

Note markers have SpawnType = ESpawnType::Marker, see 44DE8E9A4E838F5C0051AAB546F5A247.cfg

_I don't remember exactly, but I think XShowUnitAndSquadUIDs RADIUS might show SIDs of items ingame, including stashes_

XShowUnitAndSquadUIDs does not work. But it's an interesting idea to use UE4SS lua scripts to find items with raycasting.

### Virtual Textures

_the active WP landscape size is 816000x816000 ue units, UI view scaled size is 32512x32512 the map texture projected on a plane which 32.512x32.512 units and then rendered in sections to UI. I simply measured it with live coordinates. This scale is what my teleport-anywhere-on-the-map-by-click mod uses._

I actually use 812900 and 65536x65536. At 816000 everything will be off (pot/non-pot textures? map/tile borders?).

_that world map is from T_WorldMap_UDIM.uasset it's virtual texture and all mips data are in ubulk i did modify fmodel source to extract tiles, cause otherwise it can't handle that texture ... i think i deleted everything, i was just a challenge to get that mip0 texture_

All the data is in ubulk packed with oogle. Stock FModel cannot open it: `[ERR] System.OverflowException: Array dimensions exceeded supported range. at CUE4Parse.UE4.IO.IoStoreReader.Read(Int64 offset, Int64 length)`. If you rollback and rebuild FModel with patch [#127](https://github.com/FabianFG/CUE4Parse/pull/127) it opens T_WorldMap_UDIM.uasset but says `Value cannot be null. (Parameter 'sourceArray')`. With `AlwaysUseChunkedReader = true` and `AllowLargeFiles = true` it reads ubulk, but still fails at image saving (`[ERR] System.NullReferenceException: Object reference not set to an instance of an object`).

With [pyUE4Parse](https://github.com/MinshuG/pyUE4Parse) it will be too slow. The data is Oogle compressed, see `IoStoreReader.py`: `def Read(self, chunkid: FIoChunkId) -> BinaryStream` and the python unpaker stucks. If you stop the ubulk reader early and continue to texture conversion, UE4Parse throws exception "Virtual Textures are not implemented". It needs a virtual texture reader, e.g. backported from [CUE4Parse](https://github.com/FabianFG/CUE4Parse). My take (WIP): https://github.com/joric/pyUE4Parse/blob/vt/vt_example.py.

A simple script to export virtual textures: https://github.com/joric/stalker/blob/main/scripts/vt_simple.py It's still kind of complex though, considering tile borders and Morton code. Read more about it here: https://discourse.threejs.org/t/virtual-textures/53353 (virtual textures), https://devblog.foxworks.cz/post?id=67 (DXT1 compression).

There's bread virtual texture in 4k - `Stalker2/Content/_Stalker_2/props/food/Textures/T_foo_bread_01_D.uasset`, 12 Mb in DXT1, raw data is about 72 mb (1:6 compression), multiple mips, mip0 is 64 Mb (4096 * 4096 * 4) RGBA ([T_foo_bread_01_D.jpg](https://i.imgur.com/S7ufxxy.jpeg)).

### CFG Inheritance

Also see: https://www.nexusmods.com/stalker2heartofchornobyl/articles/138 (How to Override Sections of a Cfg)

1) refkey is similar to inheritance in oop. We can both override values from the parent and add new ones.
2) refkey to a generator with an ItemGenerator field overwritten rather than appending that field from the parent.
3) refkey on structure with refkey works badly and leads to errors and crashes. While it worked inside the original files, it just crashes when you move it to other files. Experiments pointed to the problem in refkey inheritance.
4) If you don't need to save fields from the original generator, it's better to completely override it, just using the same sid. If your generator is loaded later, it will completely overwrite the one loaded before it. If they have the same sid. Maybe that's the reason why you sometimes get an error when refkey is used together with the same sid?
5) Items with [0], [1], etc. these [0] or [] are not indexes but map keys or variable names. I mean that you can give them clear names and work with them as with fields, getting the possibility to inherit them. Inheritance via refkey of structures that have [0] or [] leads to errors, so it's better to use clear words.
6) The ItemGenerator field will be overwritten, not expanded, with either method. The best way I have found is to extend the generator in the original file by adding your generator as a subgenerator. This is the best way to easily resolve mod conflicts afterward. 2 mods that overwrite the same generator, each in their own file, is bad. It's hard to resolve the conflict because it's hard to figure out who added what and who should be referencing who.
7) if you add a subgenerator with a non-existing sid to a generator, it will just be ignored! No crash. This means that we can add all the subgenerators we need to the original file in one mod, and add implementations of these generators in other mods, and in an optional order. And it will work! And it's better if different modders have their own calls in the generators, rather than trying to override the same file.

## Cheats

Download and install UETools first: https://www.nexusmods.com/stalker2heartofchornobyl/mods/64

* `AutoExecuteConsoleCommand_01=UETools_BindToggle C "XSetNoClipGSC true 1000" "XSetNoClipGSC false"` in `Game.ini` binds "C" to noclip.
* Use `XStartQuestNodeBySID` with door references to open, e.g. `XStartQuestNodeBySID E07_MQ01_SendSignal_HubDoor_Open`.

## TODO

* Figure out how `BP_Safe_Big_C_UAID_E89C257C530B840102_1462079556` gets filled with loot. No references found so far.

## Maptalks Issues

* https://github.com/maptalks/maptalks.js/issues/2486 Altitude option
* https://github.com/maptalks/maptalks.js/issues/2488 Markers depth
* https://github.com/maptalks/maptalks.js/issues/2493 Vertical lines
* https://github.com/maptalks/maptalks.js/issues/2495 Blurry popups

## References

* https://www.reddit.com/r/stalker/comments/1hd6me2/stalker_2_map_in_full_64k_resolution/
* https://www.reddit.com/r/stalker/comments/1ihnm0l/full_map_and_i_mean_full/
* https://rentry.org/TravesS2moddingBible
* https://github.com/Dmgvol/UE_Modding UE4/5 modding guides
* https://www.nexusmods.com/stalker2heartofchornobyl/mods/262 A Monolith's Guide to Replacing Virtual Textures
* https://github.com/CnRJay/Stalker-2-Dump-Files all cfg files from all patches
* [S2GUITools Items Creator](https://discord.com/channels/912320241713958912/1309182885756145685/13200940259691724900) ([invite](https://discord.gg/8qg377vE54)) ([image](https://github.com/user-attachments/assets/98487841-c0ee-45e8-86ea-da63a14477d1)) a new tool for creating consumables (in progress)
* https://github.com/joric/stalker2_tileset/wiki
* https://github.com/joric/maps/wiki/Fallout-London/
* https://joric.github.io/supraland/3d/
* https://joric.github.io/stalker/ Live map
* https://www.nexusmods.com/stalker2heartofchornobyl/mods/1179 Stalker 2 Desolation Mod