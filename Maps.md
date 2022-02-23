OpenHV comes with an easy to understand in game map editor. You can access it from the main menu: `Extras: Map Editor`. With this tool, you can create new or edit maps that already exist.

![Screenshot](https://img.itch.zone/aW1nLzQxOTM0MTAucG5n/original/Fhisck.png)

It has a drag and drop interface which should be intuitive.
You can middle mouse drag to move and use the mouse wheel to zoom in and out.

Use the terrain category to paint a rough landscape, then press the `Auto Tile` button for automatically generated transitions.

## File Format
Maps are created with the `.oramap` extension by default. These files basically work as a [ZIP archive](http://en.wikipedia.org/wiki/ZIP_(file_format)) with a custom file ending. You can open these files with an archive program. At minimum each map contains a `map.bin` containing the terrain and resource information in binary format as well as `map.yaml` which describes actor placement, weapon definitions, even override default game rules using all [Traits](https://docs.openra.net/en/latest/release/traits/). For missions you can use map scripting powered by [Lua](https://docs.openra.net/en/latest/release/lua/).

As creating extremely customized maps is error-prone there are some additional checks in place. You can use `utility --check-yaml` to run automated tests on it. If these fail, the game will not allow you to play the map to prevent crashes. While the engine progresses your map may become incompatible with the next release. Use the `utility --update-map` command which provides a helper command to automate the porting as much as possible.

The map boundaries have to stay divisible by 8 and require an outer boundary that is inaccessible by the players (cordons). The size has no limits, though huge maps degrade game performance and may make no sense gameplay wise. The maximum number of players is 63.

## Sharing
http://resource.openra.net/ is the central repository to upload and showcase custom maps. It is tied to the client and allows everyone who joins the game to download maps that have been shared there. Every time you introduce changes to a map, the numerical [hash](http://en.wikipedia.org/wiki/Hash_function) to uniquely identify it.

## Location
Custom maps are stored in the user directories with sub-directories per mod. The default location is as follows, but one can choose to move it to an arbitrary location by passing an `Engine.SupportDir` argument when starting the game.

* Windows:      `%AppData%\OpenRA\maps\hv\`
* macOS:        `/Users/<username>/Library/Application Support/OpenRA/maps/hv/`
* GNU/Linux:    `~/.config/openra/maps/hv/`

An unzipped folder containing the necessary files will also work, which is useful when the terrain editing is done and the text files are tweaked manually. It also makes changes visible in the revision control system so that is the preferred format for the official maps. It is also suggested to avoid spaces in the map filename.

## Singleplayer missions

Singleplayer missions will appear in the missions menu if they are specified in a mission group in one of the mission files referenced from `mod.yaml` and have the following set
```miniyaml
Visibility: MissionSelector

Categories: Campaign
```
in their map.yaml.