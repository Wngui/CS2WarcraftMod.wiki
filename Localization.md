The plugin uses a localization system to display in-game text. This allows for multi-language support by storing translated text in JSON files.

## How Localization Works

Translation files are located in `addons/counterstrikesharp/plugins/WarcraftPlugin/lang/`
The naming follows the [2 letter ISO schema](https://localizely.com/iso-639-1-list/).
```
en.json (English)
ru.json (Russian)
...
```
Within these files, you'll find keys and values
```json
"shadowblade.venomstrike": "{Green}Poisoned {LightYellow}{0} {Green}for {DarkRed}{1} {Green}damage!"
```
This is then used in code like this
```csharp
Player.PrintToChat(" " + Localizer["shadowblade.venomstrike", Victim.GetRealPlayerName(), damage]);
```
Which prints something like this in the game `Poisoned BoinK for 6 damage!`

## Localizations for custom heroes
It's possible to create localization files for your custom heroes.
1. Create a new file, with the name of your hero and language, `WarcraftPlugin\lang\myhero.en.json` (English)
1. Add translation keys and values
1. Use in code

## Abilities
The translation keys for abilities are assumed to follow the format

`"<heroName>.ability.<abilityNumber>": "<translation>"`

Example

`"shadowblade.ability.0": "Shadowstep"`
