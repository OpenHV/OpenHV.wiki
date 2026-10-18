Games are recorded onto the local computers. They can be replayed using the game client, although the version has to match the replay. Replays also play a vital role in how [OpenHV Ladder](https://github.com/OpenHV/ladder) is built.

## Location
Replays are stored in the user directory. The default location is as follows. They are sorted in sub-folders per release version.

* Windows:      `%AppData%\OpenRA\Replays\hv\`
* macOS:        `/Users/<username>/Library/Application Support/OpenRA/Replays/hv/`
* GNU/Linux:    `~/.config/openra/Replays/hv/`

One can choose to move it to an arbitrary location by passing an `Engine.SupportDir` argument when starting the game.

## Sharing
If you post a replay on the [OpenHV Discord](https://discord.gg/X3VUtPtBTu) in the `#Play` channel then [HardVacuumRobot](https://github.com/OpenHV/HardVacuumRobot) will post a preview and summary of the match.