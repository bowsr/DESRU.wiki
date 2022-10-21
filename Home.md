# DOOM Eternal Speedrun Utility
**DESRU** is a free and open-source utility for DOOM Eternal speedrunning.

### This Wiki is currently under construction. Please check back in the future when more information is added.

## Features
- [Freescroll Emulation Macro](https://github.com/henyK/doom-eternal-macro)
  - The macro comes bundled with DESRU
  - If enabled in DESRU, it will automatically run in the background when DOOM Eternal is running
- FPS Limiter
  - DESRU will automatically cap DOOM Eternal's framerate via the `com_adaptiveTickMaxHz` console command which is normally inaccessible without cheats
    - Change the `Max FPS` value in DESRU to your desired limit
    - DESRU does not allow values higher than 250, as that is the required limit for speedruns
- Various Hotkeys
  - Hotkeys for toggling Resolution Scaling and FPS Limits are included
    - Three FPS hotkeys are shown for quick access, but there's a button to show 12 more if you need them
      - More can also be added via the `fpskeys.json` file if absolutely needed.  
      **NOTE**: These will not be shown in DESRU, but the duplicate hotkey check will take them into account
  - You can also change your macro bindings directly from DESRU. No need to open the `bindings.txt` file and figure out which keycode to add
- Resolution Scaling Unlocker
  - By default, DOOM Eternal only allows its dynamic resolution scaling to drop down to a minimum of 50% of your current resolution.
  - If you use this unlocker, you can set this minimum all the way down to 1% if you'd like
  - You can also automatically enable dynamic scaling and set its target FPS through DESRU
    - The Res. Scale Toggle hotkey will change the minimum resolution between 100% and the value you input in DESRU
- Version Changing
  - If you have multiple installations of DOOM Eternal (due to downpatching), you can set up their folder structure in a way that DESRU will detect them and allow you to quickly switch between them
    - The required folder name for an extra installation is `DOOMEternal <version>`. Replace `<version>` with the version of that installation
      - Valid version names can be found in the included `validVersions.txt` file
- Firewall rule creation/deletion
  - DOOM Eternal automatically downloads a server-side balance update on launch
  - This can effect the campaign, so speedruns require a firewall rule to block this
- [meath00k](https://github.com/brongo/m3337ho0o0ok)
  - meath00k is bundled with DESRU
  - Use the Cheats button to install/uninstall meath00k to enable the use of cheat protected commands, along with adding features like noclip/notarget/entitySpawning

All this, and more, can be read about in the HELP page of DESRU.

## Installation
In order to even run DESRU, you must first install the [.NET 6.0 Desktop x64 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-6.0.10-windows-x64-installer).

Once .NET 6.0 is installed, download **DESRU.zip** from the [release page](https://github.com/bowsr/DESRU/releases/latest).  
Extract all contents of this zip file to any folder on your PC.

And that's it! Now you can freely run DESRU by opening **DESRU.exe**.