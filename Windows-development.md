# Requirements

- [Git](https://gitforwindows.org/)
- [Visual Studio 2022 Community](https://visualstudio.microsoft.com/vs/community/)
- [Powershell](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.5) (Already installed in windows 10+)

# Project Setup

1. Open powershell

2. Fork the repository in github and clone your forked repository.

3. Open new powershell unrestricted session by running the following command:

    ```powershell -ExecutionPolicy Unrestricted```

4. Change into the cloned repository folder.

5. Download the engine, setup and build the project for debugging by running the command:

    ```.\make.ps1 all CONFIGURATION=Debug```

This will create an ```engine``` folder inside the cloned repository folder.
It contains the built executable for OpenRA and the Hard Vacuum mod inside the ```engine\bin\``` folder.

# Debugging Setup

1. Open Visual Studio 2022 Community

2. Open solution file inside the cloned repository folder: ```OpenHV.sln```

3. Open debug properties for the OpenRA.Mods.HV project

4. Create a new ```executable``` launch profile. You can rename it to anything you want. It is named ```OpenRA-HV``` for reference in this document.

    4.1. The executable chosen is the absolute path for the ```engine\bin\OpenRA.exe``` file obtained after finishing the [setup](#project-setup).

    4.2. The command line arguments to pass to the executable are the following:

    ```Game.Mod=hv Engine.EngineDir=".." Engine.ModSearchPaths="../../mods"```

    4.3. The working directory is the absolute path for the ```engine\bin\``` folder containing the executable from step 4.1.

5. (Optional) Enable Hot Reload and apply after saving a file.

    5.1. Go to ```Debug -> Options```, and navigate to ```Debugging -> .NET / C++ Hot Reload```

    5.2. Enable all the Hot Reload options:

        ☑ Enable Hot Reload
        ☑ Enable Hot Reload when starting without debugging
        ☑ Apply Hot Reload on File Save
        Logging verbosity: Minimal (Select your preferred option)

# Debugging

1. Select the ```OpenRA-HV``` profile.

2. Start debugging (Green ▸ button or F5), or start without debugging (Green ▹ button or Ctrl + F5)

3. If Hot Reload is enabled: Make changes to the code and save the file when no errors are present.

    Warning: Sometimes you might need to restart a game session, as the game's cache can interfere with Hot Reload functionality.

# Pull Requests

Make sure that you do not commit changes to the solution (```.sln```), projects (```.csproj```), or launch settings (```launchSettings.json```) files.