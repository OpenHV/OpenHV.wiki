## Dedicated Server
OpenHV has a separate dedicated server which:

* is a console program (i.e. does not use a GUI).
* sets the first client that joins as admin
* spawns a new instance once a game has finished.

### Setup
On Unix (Linux and Mac) take the [launch-dedicated.sh](https://github.com/OpenHV/OpenHV/blob/master/launch-dedicated.sh) shell script and on Windows take the [launch-dedicated.cmd](https://github.com/OpenHV/OpenHV/blob/master/launch-dedicated.cmd) script as an example and adapt it to your needs. It enables the dedicated server mode by changing settings via environment variables. Note that it runs in a contionous loop.

### Docker

Install the [official docker image](https://github.com/OpenHV/Server/pkgs/container/server) and run

```
docker run -it -p 1234:1234 -e "Name=My Server" ghcr.io/openhv/docker:latest
```

There is also a [community maintained docker server](https://codeberg.org/nyaaprojects/openhv), which relies on Mono for use on legacy systems.

### AppImage

A dedicated server instance can be started by running the AppImage with the `--server` argument. For example:
```
./OpenHV-*-x86_64.AppImage --server Server.Name="My Server" Server.ListenPort=1234 Server.AdvertiseOnline=True
```

If you want to run a server from a container that does not include `libfuse` then you can execute the AppImage with the `--appimage-extract` command to extract the filesystem contents into a `squashfs-root` directory.  You may then launch the `AppRun` script with the same arguments as above.

Have a look at this [deployment script](https://git.libregaming.org/DeathByDenim/gameserver/src/branch/main/scripts/deploy_openhv.sh) for integration as a systemd service and port forwarding with firewalld.

### Flatpak

Install the game via [Flathub](https://flathub.org/apps/details/io.github.openhv.OpenHV) and run it with a modified command:
```
flatpak run --nodevice=dri --command=openhv-server io.github.openhv.OpenHV
```

### Options
You can:

* use `Server.EnableSingleplayer=true` to allow people to play just by themselves against bots on your server.
* Specify a password for your server with `Server.Password=PASSWORD`
* Create a blacklist containing IP addresses which are forbidden to join the server by using `Server.Ban=IP1,IP2,IP3,...,IPn`

### Message of the Day
You can add a message that is displayed when players join your server.
Create the file `motd.txt` in the OpenRA Support Directory:
* Windows: `%APPDATA%\OpenRA\motd.txt`
* macOS X: `~/Library/Application Support/OpenRA/motd.txt`
* Linux `~/.config/openra/motd.txt`

### Lobby
It is possible to lock lobby settings on the server side.

Add the following line to the `Rules` section of the `mod.yaml` file:
```miniyaml
	hv|rules/server-overrides.yaml
```

Now create the `server-overrides.yaml` file in `./mods/hv/rules/`. You can use the following as template for its content:
```miniyaml
Player:
	Shroud:
		ExploredMapCheckboxEnabled: false
		FogCheckboxEnabled: true
	PlayerResources:
		DefaultCash: 5000
	DeveloperMode:
		CheckboxEnabled: false

World:
	CubeSpawner:
		CheckboxEnabled: true
	MapBuildRadius:
		AllyBuildRadiusCheckboxEnabled: true
		BuildRadiusCheckboxEnabled: true
	MapOptions:
		ShortGameCheckboxEnabled: true
		GameSpeed: default # possible values: slowest, slower, default, fast, faster, fastest
	MapStartingLocations:
		SeparateTeamSpawnsCheckboxEnabled: true
	SpawnStartingUnits:
		StartingUnitsClass: none # possible values: none, miner, scout
	TimeLimitManager:
		TimeLimitLocked: true
```

These [traits](https://openhv.readthedocs.io/en/latest/release/traits/) are also explained in the documentation.
