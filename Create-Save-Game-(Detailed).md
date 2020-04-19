Creating a Save Game as a Work Project
-------------------------------------------

This sets up a starting point that is used by the other workflows. When modifying a mod, you have to modify a save game and not the mod directly, so this sets up a save game that can be used as a "scratchpad" of sorts for our edits.

* Start TTS
* Click on "CREATE" and then click on "SINGLE PLAYER"

    ![Create Single Player](http://cloud-3.steamusercontent.com/ugc/1004808899009927861/458F3A93F80AE170888E2B3B3D1C80DACDCA432A/)

* Load the Era of Tribes mod

    ![Load Era of Tribes Mod](http://cloud-3.steamusercontent.com/ugc/1004808899009929742/D23EACFE53260735B9C240A04BC854C7E2F1C34B/)

* Wait for the mod to fully load
* Click on the "Games" button then "Save & Load"

    ![Save Game](http://cloud-3.steamusercontent.com/ugc/1004808899009975249/B96631553A4CFE398273BCB1FE4FD4297A80A96A/)

* Click on the "Create" button, then the "Save" button (ignore the Auto Save if there is one). This will create the save game.

    ![Create the Save Game](http://cloud-3.steamusercontent.com/ugc/1004808899009991109/0BB829009F238756570487C7AD07680E56ADBF73/)

* Note the number of the save game. If this is the first save game, the number will be "1". This number will match the name of the Save Game file

    ![Save Game Number](http://cloud-3.steamusercontent.com/ugc/1004808899010079345/75D314897DF9C5C53CCC86282AD488FF151067F3/)

* Open your favorite file explorer program to locate the save file. The save files will be stored in your local account under `Documents\My Games\Tabletop Simulator\Saves`. The name of the file will be `TS_Save_#.json`, where `#` is the number from the previous step. In the previous example, the file would be named `TS_Save_1.json`
* Also locate your local clone of this git repository and find the `EoT_TTS.json` file, and pull in the latest `master` branch.
* Copy the contents of the `EoT_TTS.json` file over the `TS_Save_#.json` file.
    * This step ensures that if the mod is not at the latest version, your save game will be at the latest version in the git repo.

    ![Beyond Compare Copy Contents](http://cloud-3.steamusercontent.com/ugc/1004808899010134659/46C8DF5E12F7E4866ECC00B828B28764217FE526/)

* In TTS, click the "Games" button and load the modified save game by clicking on it

    ![Load the Saved Game](http://cloud-3.steamusercontent.com/ugc/1004808899010155799/21BC1FA2C0DA1A069F676747A2181AABFAAF797A/)

* Open the Atom text editor (with the TTS plugin already installed)
* From the Packages menu, select "Tabletop Simulator > Get Lua Scripts"

With this last step, you are ready for modifying the TTS mod!