# Basics

This should be the starting page of your database

<img width="1111" alt="000_MainFrame" src="https://github.com/DiamondCoder02/nsfw-game-manager/assets/53056204/0bf3dc74-8852-4ac3-bf3a-0058bded7122">

Why? Mostly for examples, but let's get to this. And don't worry, you can delete these safely.

First, check the top. The menu has many options and a nice little counter.

<img width="349" alt="100_TopBar" src="https://github.com/DiamondCoder02/nsfw-game-manager/assets/53056204/f3c8d455-625d-4227-a4a5-fa474a0a9703">

The counters meaning:

`(Database Number) [Database Name] >> [All games number] ///// [Manually added games counter] // [Added games from F95zone] // [Added games from Steam]`

---

## Now, how do we manage our games? Let's check the first tab.

<img width="140" alt="110_TopBar-Games" src="https://github.com/DiamondCoder02/nsfw-game-manager/assets/53056204/ecc42178-8ae2-4986-915c-a6055e2fb0b5">

* The first 3 options let's us add, update or remove any game you tried.
* Fourth option let's you copy your database to your desired location.
  * It's useful if you wanna share your database with someone OR you wanna have a manual backup.
  * The program itself does backup every time it starts and saves the last 10 times the program started.
* Fifth option let's you update the table manually if you think something is wrong.
  * This mainly used if you have a game folder you have to be checked. (More info later...)
* Sixth options is a bit special. It will show a popup and ask if you are sure. This will go trough all the data you have in the database and pull every online games you have given whether it's from Steam or dlSite or whatever site it will support in the future.

<img width="400" alt="updateOnlineGames" src="https://github.com/DiamondCoder02/nsfw-game-manager/assets/53056204/80799fe8-fb5c-453a-ab23-a3f24028f00b">

If you have a site or game that is not supported, you can add manually. While you must add an ID, so they all have something unique

<img width="500" alt="addManual" src="https://github.com/DiamondCoder02/nsfw-game-manager/assets/53056204/aac9b9ec-2677-49ba-b910-aabd8677d2a3">

You are not limited what informations you wanna give. Unless you add from a site. Then it will pull all the public info it can. Mostly with APIs.

<img width="1000" alt="addManualDetails" src="https://github.com/DiamondCoder02/nsfw-game-manager/assets/53056204/b444fa7d-803d-4098-adb0-f8d52c6a9c2e">

---

## Random and Searches

Now, after adding some games, you might get overwhelmed and you don't know what games you wanna play or what you have.

<img width="200" alt="120_TopBar-Random" src="https://github.com/DiamondCoder02/nsfw-game-manager/assets/53056204/38017f23-6afb-42e5-ac81-789dec44a447">
<img width="200" alt="130_TopBar-Search" src="https://github.com/DiamondCoder02/nsfw-game-manager/assets/53056204/3ef70878-2c2c-4aa2-b5ab-0337311fe9b6">

The second and third menu button should be self explanatory. You can get random games, if you feel you can't decide or you might get a game you haven't played a long time and there might have gotten an upgrade.

And well... you can search. Not sure what else to write. The search is only limited because I though only those are searched, but others can be added later.

---

## Now the settings

<img width="172" alt="140_TopBar-Settings" src="https://github.com/DiamondCoder02/nsfw-game-manager/assets/53056204/385a7b4d-2aec-48ea-b699-9c3b12260959">

All the important configs here

- Save slots are the place you can change database. Maybe you wanna sort or you have a friends game collection to check. Now you can switch between them

<img width="210" alt="141_TopBar-Settings_DB" src="https://github.com/DiamondCoder02/nsfw-game-manager/assets/53056204/d09a88e1-b2a9-4ba8-ad6f-a13d0218cbe6">

- Language is kind of self explanatory. Currently (as of writing this) supports 2(+1): English( +EngwishUwU) and Hungarian. (I hate my own country...)

<img width="219" alt="142_TopBar-Settings_language" src="https://github.com/DiamondCoder02/nsfw-game-manager/assets/53056204/81bc86a9-c66e-4ee2-850d-91ef49d4203d">

- Change Hentai folder location is where you store your games. 
  - It's horrible and complicated. it will be remade, but if you wanna use this feature check the details [here](https://github.com/DiamondCoder02/nsfw-game-manager/wiki/Hentai-Games-Folder).
- Auto update buttons is already deprecated and not used if you use this from Steam.
  - This originally was to auto get new version of the app from Github if you manually downloaded from there.
- Dark mode is also kind of self explanatory. Only downside that it's not fully dark mode. The colors will probably change in the future.
- Discord Rich Presence button if you wanna show others how cool, weeb and a degenerate you are 

<img width="300" alt="DiscordRPC" src="https://github.com/DiamondCoder02/nsfw-game-manager/assets/53056204/ecc1c61c-0107-4d4e-9dfd-278fda0aa316">

- Auto fetch online games if Ticked, it will go trough all games when starting the program and check all online information so your games are update with news.
- Auto fetch the folder you store your games, as I said, it's complicated and badly works for now.

---

## Now let's Show Informations

<img width="107" alt="150_TopBar-ShowInfo" src="https://github.com/DiamondCoder02/nsfw-game-manager/assets/53056204/174bd4f3-5b00-4087-afcf-43b5e2ff02fd">

Now, this is where you can enable or remove informations you wanna show in the table. 

WARNING, if you uncheck the player progress column the colors might disappear. This both a bug and not, sorry.


---

# Advanced features

## Enable console

This used for testing or if you wanna know what's wrong sometimes.

Here how to enable: [Debugging](https://github.com/DiamondCoder02/nsfw-game-manager/wiki/Development-informations#debugging)