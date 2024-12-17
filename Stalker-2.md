See https://github.com/joric/stalker2_tileset/wiki for starters.

## Resources

Note that .cfg files are stalker2-specific format, made by GSC (uses its own proprietary plugin).

* Download FModel, add undetected game, UE5_1 (you need 5.1!), press plus.
* Add AES key (Directory - AES): `0x33A604DF49A07FFD4A4C919962161F5C35A134D37EFA98DB37A34F6450D7D386`
* Add mapping (Settings - General - Local Mapping File): [.usmap Mappings file](https://www.nexusmods.com/stalker2heartofchornobyl/mods/116).
* Select all packages (pack, utoc, etc), press "Load". The game directory tree appears in "Folders".
* For binary resources in the object root (e.g. cfg files) select object in the tree, press packages.
* Use "export Raw Data" to save. Exported resources appear in the "Exports" directory by default.

### Regions

See Stalker2/Content/LevelBitmaps/T_Regions_Map.uasset it's a texture that marks regions.
Every region is different color.

### Weapon

Use file search (Packages - Search) to find files by name. Most object properties are in the GameLite/GameData directory.

* Item descriptions use `*Prototypes.cfg`, akin to YAML but nested, parse it line by line.
* Base weapon descriptions are in `Content/GameLite/GameData/ItemPrototypes/WeaponPrototypes.cfg`.
* LocalizationDB.uasset needs [S2HOC Multi Localization Utility](https://www.nexusmods.com/stalker2heartofchornobyl/mods/540) to convert ubulk file to JSON.
* Weapon shooting patterns use ordinary JSON files, search for ShootingPatterns. Shotgun uses 8 bullet patterns (apparently randomly selected).

There is csv ?

* C:\Temp\Exports\Stalker2\Content\GameLite\GameData\xls\WeaponPrototypes.csv

Caliber upgrade, see ChangeCaliber045Effect in UpgradePrototypes.cfg

### Items

There are a few markers in MarkerPrototypes.cfg and probably SpawnActorPrototypes but the vast majority is probably still in umap as blueprints.
It's just easier to use built in UE map layout rather than something else.

```
Fiddlenator: items on the ground are split into ~80k cfg files, not all of them are items tho,
but its still thousands or tens of thousands of individual cfgs that contain the loose items
pakchunk0-Windows\Stalker2\Content\GameLite\GameData\SpawnActorPrototypes\WorldMap_WP
```

Markers have SpawnType = ESpawnType::Marker, see 44DE8E9A4E838F5C0051AAB546F5A247.cfg

lemossus — Today at 6:08 PM
I don't remember exactly, but I think XShowUnitAndSquadUIDs RADIUS might show SIDs of items ingame, including stashes

#### Beds

CA_lie_bed contextual action determines a usable bed. These actions have preconditions, e.g.

1) Usable bed in Zalissya, 6542E7984A2F86D2E97F6A8488D2A6D7:
```json
        "ContextualActionPreconditions": {
          "data": {
            "[0]": {
              "data": {
                "Type": "EContextualActionPreconditionType::GlobalVariable",
                "GlobalVariableName": "CA_Disable_E07_MQ01",
                "ShouldBeTrue": "false"
              }
            }
          }
        },
```
2) NPC-only bed next to it, E873DBF94CF4F0BE91893D819020D912

```json
        "ContextualActionPreconditions": {
          "data": {
            "[0]": {
              "data": {
                "Type": "EContextualActionPreconditionType::GlobalVariable",
                "GlobalVariableName": "CA_Disable_E07_MQ01",
                "ShouldBeTrue": "false"
              }
            }
          }
        },
```


