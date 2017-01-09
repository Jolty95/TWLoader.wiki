# Frequently Asked Question

**If you want to install or upgrade, click _[here](https://github.com/Jolty95/TWLoader/wiki/Installation-and-upgrade)_**  
**If you want to configure TWLoader, click _[here](https://github.com/Jolty95/TWLoader/wiki/Options-and-usage)_**  
**If you want to load roms from SD card, click _[here](https://github.com/Jolty95/TWLoader/wiki/Rom-loading#rom-loading-from-sd-card)_.**   
**If you want to load roms from flashcard/Slot-1, click _[here](https://github.com/Jolty95/TWLoader/wiki/Rom-loading#rom-loading-from-flashcardslot-1)_.**  

**If you have a problem with TWLoader that is _NOT_ here, please, open a issue or ask in the official forum ([here](https://gbatemp.net/threads/twloader-ctr-mode-nds-app.448375/))**

---
 ⚠️ **_RETAIL ROM LOADING FROM SD CARD IS NOT FULLY COMPATIBLE YET. CHECK [THIS](https://docs.google.com/spreadsheets/d/1M7MxYQzVhb4604esdvo57a7crSvbGzFIdotLW0bm0Co/edit#gid=0)  LIST TO SEE WHICH RETAIL ROMS IS COMPATIBLE_** ⚠️ 
---

### **FAQ**

 * **_How do I get started?_**
   * Follow this _[guide](https://github.com/Jolty95/TWLoader/wiki/Installation-and-upgrade)_.
 * **_I'm getting a black screen saying to reboot my 3DS/2DS/New 3DS. IS NOW BROKEN?!?_**
   * No. Install `TWLoader - TWLNAND side.cia` that's in `SD:\_nds\twloader\cia\` to SysNAND (also to EmuNAND, if you have EmuNAND).
 * **_Why do I get a white screen when trying to load a game?_**
   * Try loading the game again. If the problem still happens, turn on console output. Remember that some retail roms are not fully compatible yet!
 * **_How do I get sound? / I'm getting a speaker with a red cross_**
   * Dump the DSP firm, as that's needed to play the sound effects and music. You can download a tool to dump your DPS [here] (https://gbatemp.net/threads/release-dsp-dump.423860/)
 * **_What's the TWLNAND side CIA? Does it patch `TWL_FIRM`?_**
   * No. It's a DSiWare app only used by the GUI (not seen in HOME Menu). The TWLNAND side has the boot screen, and starts bootstrap for running the ROMs.
 * **_I'm getting a black screen saying reboot. Please help!!!_**
   * First, do not panic. If you have installed `TWLoader -TWLNAND side.cia` and you are getting this error, maybe you are using a patched TWL Firm. Please, follow this [link](https://github.com/AuroraWright/Luma3DS/wiki/FAQ-and-Troubleshooting#i-get-an-auto-shutdown-with-gbadsdsiware-games) to reinstall a clean TWL firm cia.
 * **_Why is there lagging when picking a game?_**
   * The previous/next boxart and icon images are loaded, instead of them being loaded all at once. This is done to prevent memory leaks.  
 * **_I read that 3DS/2DS LED can brick my console, why do you add a function like this?_**
   * You can only MCU brick on firmwares 8.1 or below. Using rainbow LED above 8.1 is **completly** safe.
 * **_I'm getting the black screen and I don't have a patched TWL and I've installed NAND side cia...Oh, I'm using RxTools/ReiNand/Any-other-outdated-CFW_**
   * Please, use a modern CFW like Luma3DS if you want to enjoy 100% using TWLoader. Also, TWLoader doesn't support outdated CFW.
 * **_When will be available a `.3dsx` version? Is for a friend_**
   * Sorry, never. Only CFW can handle TWL firm partition to load roms from SD.
 * **_After updating with auto-update (or manual), TWLoader doesn't close itself. Did anything went wrong?_**
   * If you didn't get any error message but doesn't close automatically, it means something went wrong. TWLoader auto download is save in `SD:\_nds\twloader\cia\`. Try to manual install using a CIA manager or download `TWLoader.cia` and `TWLoader -TWLNAND side.cia` and install manually.
 * **_HELP!!! WHEN I LOAD A ROM A WILD BLACK SCREEN APPEARED AND MY 3DS GET RESTARTED!!!_**
   * Please, just read if your problem is listed before. I bet it is.
 * **_Hello, I was using TWLoader yesterday and it was all OK, but today, when I open it, my console send me to home screen telling me to restart. What can I do?_**
   * When a restart screen appear (not a BLACK screen), it means something get messed up. Try to move your roms, boxarts to another location and open TWLoader. If it open correctly, maybe is a problem with roms or boxarts damage. If it doesn't open successfully, download latest version 7z and overwrite you SD TWloader's folders and files with the folders and files from the 7z.