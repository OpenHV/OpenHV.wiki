The following lists per-platform dependencies required to build from source.

Windows
=======

Compiling OpenHV requires the following dependencies:
* [Windows PowerShell >= 4.0](http://microsoft.com/powershell) (included by default in recent Windows 10 versions)
* [.NET Framework 4.7.2 (Developer Pack)](https://dotnet.microsoft.com/download/dotnet-framework/net472) (or via Visual Studio 2017)
* [.NET Core 2.2 SDK](https://dotnet.microsoft.com/download/dotnet-core/2.2) (or via Visual Studio 2017)


To compile OpenHV, open the `OpenHV.sln` solution in the main folder, build it from the command-line with MSBuild or use the Makefile analogue command `make all` scripted in PowerShell syntax.

Run the game with `launch-game.cmd`. It can be handed arguments that specify the exact mod one wishes to run, for example, run `launch-game.cmd Game.Mod=ra` to launch Red Alert, `launch-game.cmd Game.Mod=cnc` to start Tiberian dawn or `launch-game.cmd Game.Mod=d2k` to launch Dune 2000.

Linux
=====

Mono, version 5.18 or later, is required to compile OpenHV. You can add the [upstream mono repository](https://www.mono-project.com/download/stable/#download-lin) for your distro to obtain the latest version if your system packages are not sufficient.

To compile OpenHV, run `make` from the command line. After this one can run the game with `./launch-game.sh`.

The default behavior on the x86_64 architecture is to download several pre-compiled native libraries using the Nuget packaging manager. If you prefer to use system libraries, compile instead using `make TARGETPLATFORM=unix-generic`.

If you choose to use system libraries, or your system is not x86_64, you will need to install the following using your system package manager:
* [SDL 2](https://www.libsdl.org/download-2.0.php)
* [FreeType](http://gnuwin32.sourceforge.net/packages/freetype.htm)
* [OpenAL](https://openal-soft.org/)
* [liblua 5.1](http://luabinaries.sourceforge.net/download.html)

Type `sudo make install` for system-wide installation. Run `sudo make install-linux-shortcuts` to get startup scripts, icons and desktop files.

Arch Linux
----------

If manually compiling is the way you wish to go the build and runtime dependencies can be installed with:

```
sudo pacman -S mono openal libgl freetype2 sdl2 lua51 xdg-utils zenity
```

Debian/Ubuntu
-------------

:warning: The `mono` packages in the Ubuntu < 19.04 and Debian < 10 repositories are too old to support OpenHV. They also don't contains `msbuild` which is required. :warning:

See the instructions under the *Linux* section above to upgrade `mono` using the upstream releases if needed.

```
sudo apt install mono-devel libfreetype6 libopenal1 liblua5.1-0 libsdl2-2.0-0 xdg-utils zenity wget
```

Fedora
------

:warning: The `mono` packages in the Fedora repositories are too old to support OpenHV. :warning:

See the instructions under the *Linux* section above to upgrade `mono` using the upstream releases.


```
sudo dnf install "pkgconfig(mono)" SDL2 freetype "lua = 5.1" openal-soft xdg-utils zenity
```

Gentoo
------

```
sudo emerge -av dev-lang/mono dev-dotnet/libgdiplus media-libs/freetype:2 media-libs/libsdl2 media-libs/openal virtual/jpeg virtual/opengl '=dev-lang/lua-5.1.5*' x11-misc/xdg-utils gnome-extra/zenity
```

openSUSE
--------

`msbuild` can be obtained from https://software.opensuse.org/package/msbuild as it is not included in the main distribution.

```
sudo zypper in mono-devel openal-soft freetype2 SDL2 lua51 xdg-utils zenity
```

Red Hat Enterprise Linux (and rebuilds, e.g. CentOS)
----------------------------------------------------

:warning: The `mono` packages in the Fedora repositories are too old to support OpenHV. :warning:

See the instructions under the *Linux* section above to upgrade `mono` using the upstream releases.

The EPEL repository is required in order for the following command to run properly.

```
sudo yum install "pkgconfig(mono)" SDL2 freetype "lua = 5.1" openal-soft xdg-utils zenity
```

macOS
=====

Before compiling OpenHV you must install the following dependencies:
* [Mono >= 5.18](https://www.mono-project.com/download/stable/#download-mac)

To compile OpenHV, run `make` from the command line. Run with `./launch-game.sh`.

The default behavior is to download several pre-compiled native libraries using the Nuget packaging manager. If you prefer to use system libraries, compile instead using `make TARGETPLATFORM=unix-generic`. If you choose to use system libraries you will need to install:
* [SDL 2](http://www.libsdl.org/download-2.0.php) (`brew install sdl2`)
* [FreeType](https://www.freetype.org/) (`brew install freetype`)
* [OpenAL](https://openal-soft.org/) (`brew install openal-soft`)
* [liblua 5.1](http://luabinaries.sourceforge.net/download.html) (`brew install lua@5.1`)
