Couple of notes if anyone is crazy enough to understand this project and wanna contribute to this madness.

## How to start the project? (I use VScode)
0. Make sure you have at least Java 17. (Should work with Java 8, but it had some weird scaling bug.)
1. Download the whole project
2. Make sure you add the libraries in the `libs` folder.
3. The mainApp.java in `src` should be the main starting file.
4. Compile
5. Profit?

## Debugging
- There is a debug console that you can open, but you have to edit the settings.json to enable it.
- It's inside `..\DiamondCoder\nsfwGameManager\settings.json`
- Set `showConsole` value from `false` to `true`

## Used Libraries
- A modified discord game sdk. [Original here](https://github.com/JnCrMx/discord-game-sdk4j) also found in [here](https://github.com/DiamondCoder02/nsfw-game-manager/tree/Rewrite_Because_Steam/libs)