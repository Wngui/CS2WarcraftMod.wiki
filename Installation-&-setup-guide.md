## Setup
Before you can start creating your own class, you need to setup and install a few dependencies

* [Install CS2 dedicated server](https://developer.valvesoftware.com/wiki/Counter-Strike_2/Dedicated_Servers)
* [Install Metamod/Counterstrike Sharp](https://docs.cssharp.dev/docs/guides/getting-started.html)
* [Install the Warcraft mod](https://github.com/Wngui/CS2WarcraftMod?tab=readme-ov-file#setup)

This setup can be simplified on Windows, with an [automation script](https://github.com/Wngui/CS2WarcraftMod/blob/master/Tools/update.bat)
1. [Download](https://steamcdn-a.akamaihd.net/client/installer/steamcmd.zip) and extract steamcmd
2. Download the [automation script](https://github.com/Wngui/CS2WarcraftMod/blob/master/Tools/update.bat)
3. Replace the [top paths](https://github.com/Wngui/CS2WarcraftMod/blob/8fdeecec0761a762376a38266dddf65811b9596d/Tools/update.bat#L4-L5) with the steamcmd path and desired CS2 dedicated server path
4. [Download](https://github.com/Wngui/CS2WarcraftMod/releases/latest) the latest Warcraft mod and [add it](https://github.com/Wngui/CS2WarcraftMod?tab=readme-ov-file#setup) to your plugins folder
5. Run the automation script

It will update Metamod, CounterStrikeSharp and CS2 to the latest versions when run. 
It can be run when needed, to keep everything up-to-date.

## Tools
Code editor - [Visual Studio](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&channel=Release&version=VS2022&source=VSLandingPage&cid=2030&passive=false)<br/>
Development friendly [Server.cfg](https://github.com/Wngui/CS2WarcraftMod/blob/master/Tools/server-example.cfg)<br/>
Simple admin plugin, to execute server commands - [Simple admin plugin](https://github.com/daffyyyy/CS2-SimpleAdmin/tree/main)<br/>

## Useful CS2 console commands
`bind <key> mp_restartgame 1` - Restarts the round<br/>
`bind <key> css_noclip <your name>` - Noclip mode from simple admin plugin<br/>
`bot_stop 0/1` - Allows bots to move/stop, sv_cheats 1 required<br/>
