# Download Release
* Download latest release. This release is made to work with version 10.X of SSBU.

# Game Files
In order to work, you need to extract some files from the game.
* Extract the msbt files in resources/game/ui/message/ using CrossArc. At least msg_bgm+{locale}.msbt and msb_title+{locale}.msbt must be present.
* Extract ui_bgm_db.prc, ui_gametitle_db.prc and ui_stage_db.prc in resources/game/ui/params/database/ using CrossArc.
* Extract any nus3bank from Ultimate in resources/nus3bank and rename it 'template.nus3bank'
* [Optional] Extract all nus3audio songs from Ultimate in resources/game/stream;/sound/bgm. This is needed if you want to listen to core songs.

# Launching the program
If you did everything right, the program should launch without error. If you have an error make sure all the files are where they should be and check the troubleshooting section
* If your resolution is under 1920x1080, you may want to use small fonts. Click "Settings" > "Global Settings" > "UI Scale" and select "Small". You will need to restart after that.

# Creating a mod
**This step is necessary to start adding songs.**
* After launching the program, click "Manage..." > "Create a Mod". Doing so will create a mod under mods/musicmods
* If you wish to rename the mod folder later, you must do so by first closing the program, rename the folder, and then reopening the program. Issues may happen otherwise.