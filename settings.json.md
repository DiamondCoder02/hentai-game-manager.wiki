Here is a rough explanation on what's in the config and what each value is:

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