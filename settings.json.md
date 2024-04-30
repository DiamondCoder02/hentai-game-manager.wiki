File is available at: `..\DiamondCoder\nsfwGameManager\settings.json`

Here is a bit of an explanation on what's in the config file:

## Values:
- `appVersion` - The program latest version. This help the program know when update needed
  - Type: `String`
  - Default: `0.1.1.4` or the latest version
- `appLanguage` - The manager languages. Usually all lowercase, English names of the languages.
  - Type: `String`
  - default: `english`
- `folderLocation` - This is a directory path that points, where the games are located for custom handling
  - Type: `String`
  - default: `null`

- `othersettings` - array of Boolean values. General settings on how the program starts or works.
  - Type: `Array` and inside all `Boolean`
  - default: All settings default set to `false`
  - options: 
    - `autoUpdateManager` - Whether auto update the manager program from GitHub with internet connection
    - `darkMode` - To change colors and contrast and make it darker
    - `autoFetchNewGameInfos` - At the start of the program it will check every [website](https://github.com/DiamondCoder02/nsfw-game-manager/wiki/Features#website-support) and get the newest possible info to update the database at every start
    - `autoFetchLocalGameFolder` - Whether to automatically fetch the `folderLocation` [folders](https://github.com/DiamondCoder02/nsfw-game-manager/wiki/Hentai-Games-Folder) and scan for new games
    - `DiscordRPC` - Discord Rich Presence that shows a bit more details on what you do and how many games you have.
    - `showConsole` - If you wanna debug or help better error fixing, console can be enabled to show every log. (This cannot be changed within the program. Must be edited in file)

- `shownColumns` - array of Boolean values. This handles what column is show for the program
  - Type: `Array` and inside all `Boolean`
  - default: All settings default set to `true`
    - `site`
    - `id`
    - `name`
    - `developer`
    - `playedVersion`
    - `lastTimePlayed`
    - `rated`
    - `newestVersionOnline`
    - `lastDateTimeUpdated`
    - `peopleOnlineRating`
    - `localPlayerProgress`
    - `gameStillOnPc`
    - `gameEngine`
    - `os`
    - `language`
    - `localPersonalNotes`


## Structure:
```json
{
  "appVersion": "0.1.1.4",
  "appLanguage": "english",
  "folderLocation": "null",
  "othersettings": {
    "autoUpdateManager": true,
    "darkMode": true,
    "autoFetchNewGameInfos": false,
    "autoFetchLocalGameFolder": false,
    "DiscordRPC": false,
    "showConsole": false
  },
  "shownColumns": {
    "site": true,
    "id": true,
    "name": true,
    "developer": true,
    "playedVersion": true,
    "lastTimePlayed": true,
    "rated": true,
    "newestVersionOnline": true,
    "lastDateTimeUpdated": true,
    "peopleOnlineRating": true,
    "localPlayerProgress": true,
    "gameStillOnPc": true,
    "gameEngine": true,
    "os": true,
    "language": true,
    "localPersonalNotes": true
  }
}
```