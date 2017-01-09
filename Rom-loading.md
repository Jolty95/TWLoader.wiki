# Rom loading

**If you want to load rom from SD card, click _[here](https://github.com/Jolty95/TWLoader/wiki/Rom-loading#rom-loading-from-sd-card)_.**   
**If you want to load rom from flashcard/Slot-1, click _[here](https://github.com/Jolty95/TWLoader/wiki/Rom-loading#rom-loading-from-flashcardslot-1)_.**  

**If you have a problem with TWLoader, follow this _[link](https://github.com/Jolty95/TWLoader/wiki/FAQ)_ instead.**

---
 ⚠️ **_RETAIL ROM LOADING FROM SD CARD IS NOT FULLY COMPATIBLE YET. CHECK [THIS](https://docs.google.com/spreadsheets/d/1M7MxYQzVhb4604esdvo57a7crSvbGzFIdotLW0bm0Co/edit#gid=0)  LIST TO SEE WHICH RETAIL ROMS IS COMPATIBLE_** ⚠️ 
---

### **Rom loading from SD card**

If you want to load roms from SD follow this steps:
  * Put every `.nds` file on `SD:\roms\nds\` folder.  
  * _(Optional) TWLoader auto download boxart from the Intenet._ If you want to use your custom boxart, follow this steps:
    * Create (or download) your `.png` file that's `128x115`.
    * Name the `.png` file to the same filename as the game, but with `.png` added to the end. (ex. your rom is name `game.nds`, boxart will be `game.nds.png`)
    * Save it to `SD:\_nds\twloader\boxart\` for roms from `SD:\roms\nds\`, or `SD:\_nds\twloader\boxart\flashcard` for games on the Slot-1 flashcard. (ex. if your rom is `SD:\roms\nds\game.png`, boxart will be in `SD:\_nds\twloader\boxart\game.nds.png`) 


---
 
### **Rom loading from flashcard/Slot-1**

If you want to load roms from SD follow this steps:
  1. Download a pack for your flashcard:
    * [DSTT/R4i Gold/R4i-SDHC/R4 SDHC Dual-Core/R4 SDHC Upgrade/SC DSONE](https://www.dropbox.com/s/xxfmvikwmnvsu63/DS%20Game%20Forwarder%20pack%20%28DSTT%2C%20R4i%20Gold%2C%20R4i-SDHC%2C%20SC%20DSONE%29.7z?dl=0)
    * [Original R4/M3 Simply](https://www.dropbox.com/s/juxzri7h8bttunh/DS%20Game%20Forwarder%20pack%20%28Original%20R4%2C%20M3%20Simply%29.7z?dl=0)
    * [R4iDSN/R4i Gold RTS](https://www.dropbox.com/s/j8nquh073k9y0h7/DS%20Game%20Forwarder%20pack%20%28R4iDSN%2C%20R4i%20Gold%20RTS%29.7z?dl=0)
    * [Acekard 2(i)/M3DS Real](https://www.dropbox.com/s/5elogf885sd62hu/DS%20Game%20Forwarder%20pack%20%28M3DS%20Real%29.7z?dl=0)
    * [Acekard RPG](https://drive.google.com/file/d/0B2_1xHkEp2_6OHVuZEJwU1BKbEU/view?usp=sharing)
    * [Ace 3DS+/Gateway Blue Card/R4iLS/R4iTT](https://www.dropbox.com/s/fd7dzhn8burcq02/DS%20Game%20Forwarder%20pack%20%28Ace3DS%2C%20GW%20Blue%20Card%2C%20R4iTT%29.7z?dl=0)
    * [SuperCard DSTWO](https://www.dropbox.com/s/pyyg0vq8b0nmhqd/DS%20Game%20Forwarder%20pack%20%28SC%20DSTWO%29.7z?dl=0)  
  1. Extract what's in `for Slot-1 microSD` to the root of the flashcard's microSD card.
  1. Download [Forwarder3-DS](https://www.dropbox.com/s/ft29x666hgcg3mz/Forwarder3DS-v2.9.3.zip?dl=1).
  1. Open it, and click on the **`TWLoader tab`**.
  1. Select **`ROMs on flashcard's micro SD card`**.
  1. Make sure **`Automatically set ROM path`** is set.
  1. Pick the ROM(s) that are in the flashcard's microSD card.
  1. Click the button with the floppy disk to generate the `.ini` and `.png` files.
  1. Copy the `.png` files to `SD:\_nds\twloader\bnricons\flashcard\`.
  1. Copy the `.ini` files to `SD:\roms\flashcard\nds\`.

  * _(Optional) TWLoader auto download boxart from the Intenet._ If you want to use your custom boxart, follow this steps:
    * Create (or download) your `.png` file that's `128x115`.
    * Name the `.png` file to the same filename as the game, but with `.png` added to the end. (ex. your rom is name `game.nds`, boxart will be `game.nds.png`)
    * Save it to `SD:\_nds\twloader\boxart\flashcard\` for games on the Slot-1 flashcard. (ex. if your rom is `SD:\roms\flashcard\nds\game.ini`, boxart will be in `SD:\_nds\twloader\boxart\flashcard\game.ini.png`)

***
*To launch your game on the flashcard:*

  1. Open TWLoader, and go to Settings.
  1. Turn Game location switcher On to switch between SD Card and flashcard in the game menu.
  1. Press R to go to NTR/TWL settings.
  1. In NTR/TWL settings, select **Flashcard(s) select**.
  1. Pick your flashcard.
  1. Out of Settings, press R to switch between SD Card and Flashcard.
  1. Select your generated `.ini` file, and your ROM should load.

