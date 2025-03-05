## Setup  
Before creating your own class, you'll need to install a few dependencies:  

- [Install CS2 Dedicated Server](https://developer.valvesoftware.com/wiki/Counter-Strike_2/Dedicated_Servers)  
- [Install Metamod/Counter-Strike Sharp](https://docs.cssharp.dev/docs/guides/getting-started.html)  
- [Install the Warcraft Mod](https://github.com/Wngui/CS2WarcraftMod?tab=readme-ov-file#setup)  

### Windows Automation (Optional)  
Simplify setup with an [automation script](https://github.com/Wngui/CS2WarcraftMod/blob/master/Tools/update.bat):  
1. [Download](https://steamcdn-a.akamaihd.net/client/installer/steamcmd.zip) and extract SteamCMD.  
2. Download the [automation script](https://github.com/Wngui/CS2WarcraftMod/blob/master/Tools/update.bat).  
3. Update the [top paths](https://github.com/Wngui/CS2WarcraftMod/blob/8fdeecec0761a762376a38266dddf65811b9596d/Tools/update.bat#L4-L5) with your SteamCMD and CS2 server paths.  
4. [Download](https://github.com/Wngui/CS2WarcraftMod/releases/latest) the latest Warcraft mod and [add it](https://github.com/Wngui/CS2WarcraftMod?tab=readme-ov-file#setup) to your plugins folder.  
5. Run the script to update Metamod, CounterStrikeSharp, and CS2 to the latest versions.  

You can run this script anytime to keep everything up to date.  

## Tools  
- **Windows Code Editor** – [Visual Studio](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&channel=Release&version=VS2022&source=VSLandingPage&cid=2030&passive=false)  
- **Alternative Code Editor** - [Visual Studio Code](https://code.visualstudio.com/)
- **Development-friendly Config** – [Server.cfg](https://github.com/Wngui/CS2WarcraftMod/blob/master/Tools/server-example.cfg)  
- **Simple Admin Plugin** – [Execute server commands easily](https://github.com/daffyyyy/CS2-SimpleAdmin/tree/main)  
- **Source2Viewer** - [Browse CS2 resource files](https://valveresourceformat.github.io/)

## Useful CS2 Console Commands  
```sh
bind <key> mp_restartgame 1   # Restart the round  
bind <key> css_noclip <your name>   # Enable noclip (requires Simple Admin Plugin)  
bot_stop 0/1   # Allow or stop bot movement (requires sv_cheats 1)  
