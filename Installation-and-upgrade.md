# Installing and upgrade TWLoader

**If this is your first time, follow this *[link](https://github.com/Jolty95/TWLoader/wiki/Installation-and-upgrade#1-installing-from-scratch)* to start using TWLoader from scratch.**

**If you want to upgrade, please follow this *[link](https://github.com/Jolty95/TWLoader/wiki/Installation-and-upgrade#2-upgrade-existing-twloader)* instead.**

---

## 1. Installing from scratch

_Before continue reading, only modern CFW like Luma3DS works with TWLoader. Please, do not use on old CFW. They won't work!_ 

1. First download TWLoader.7z from the latest release [here](https://github.com/Robz8/TWLoader/releases/download/v2.2.2/TWLoader.7z)
1. Extract the files to a folder and move `TWLoader.cia` to `SD:\TWLoader.cia`

    ![7z content](https://raw.githubusercontent.com/wiki/Jolty95/TWLoader/images/7z.png)

1. Open `sdroot` folder and move `_dsttfwd`, `_dstwofwd`, `_nds` and `roms` to `SD:\' root )![sdroot content] (https://raw.githubusercontent.com/wiki/Jolty95/TWLoader/images/folders.png)  
1. Move your `.nds` files to `SD:\roms\nds` 
1. :warning: **__(IMPORTANT!!)__**  _This step is required. An error screen will appear if this isn't installed._ :warning:  
Install `TWLoader - TWLNAND side.cia` that's in `SD:\_nds\twloader\cia\` to SysNAND (also to EmuNAND, if you have EmuNAND).
1. Install `SD:\TWLoader.cia` to the NAND your are using (SysNAND or EmuNAND)
1. _(Optional)_ Run roms from your Slot-1 flashcard. Click [here](https://github.com/Jolty95/TWLoader/wiki/Rom-loading#rom-loading-from-flashcardslot-1).  
1. _(Optional)_ If you want background music, you can download from [here](https://www.dropbox.com/sh/1aou7lzdqc77ut9/AAAcTtDz0qWIuvZM1qho5b7Ra?dl=0) or use your own. Music must be 44khz, and 1 minute. Put `music.wav` at `SD:\_nds\twloader\`
1. _(Optional) TWLoader auto download boxart from the Intenet._ If you want to use your custom boxart, follow this steps:
  * Create (or download) your `.png` file that's `128x115`.
  * Name the `.png` file to the same filename as the game, but with `.png` added to the end. (ex. your rom is name `game.nds`, boxart will be `game.nds.png`)
  * Save it to `SD:\_nds\twloader\boxart\` for roms from `SD:\roms\nds\`, or `SD:\_nds\twloader\boxart\flashcard` for games on the Slot-1 flashcard. (ex. if your rom is `SD:\roms\flashcard\nds\game.ini`, boxart will be in `SD:\_nds\twloader\boxart\flashcard\game.ini.png`)
1. Now that everything is set up, open TWLoader from the HOME menu. If you follow every step from this guide, TWLoader will open with all your roms, your background music and your boxart.

_Note background sound music only will work if you dump your DSP Firm, if not, a icon will show telling you DSP Firm file isn't found_

***
## 2. Upgrade existing TWLoader

Upgrade TWLoader is as easy as installation, except you don't have to delete or recreate SD folders.


You can update TWLoader from an existing TWLoader installation or installing it CIA again.

###  2.1 Using TWLoader

If you configure TWLoader to auto download at start up, just turn WiFi on before open it, and it will auto install the CIA and auto upgrade. If not, open `TWLoader` and open `Settings`. Make sure wifi is on and you have Internet access and then, press `START`. TWLoader will check if you have an Internet connection, and check for an update. If it is available and will download and install the CIA. If the process goes well, it will auto close. You only have to open it again to enjoy you updated TWLoader without loosing your configuration or roms.

### 2.2 Using a CIA

If you don't want to use TWLoader to auto update itself, you can download the 7z from [Installing from scratch] (https://github.com/Jolty95/TWLoader/wiki/Installation-and-upgrade#1-installing-from-scratch) and install `TWLoader.cia` and `sdroot\_nds\twloader\cia\TWLoader - TWLNAND side.cia`. Your configuration and roms will also be save.

