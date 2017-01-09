You can find questions and answers about TWLoader here.

Q: What's the TWLNAND side CIA? Does it patch TWL_FIRM?    
A: No. It's a DSiWare app only used by the GUI (not seen in HOME Menu). The TWLNAND side has the boot screen, and starts bootstrap for running the ROMs.

Q: Why do I get a white screen when trying to load a game?    
A: Try loading the game again. If the problem still happens, turn on console output.

Q: How do I get sound?    
A: Dump the DSP firm, as that's needed to play the sound effects and music.
Check here: https://gbatemp.net/threads/release-dsp-dump.423860/

Q: Why is there lagging when picking a game?    
A: The previous/next boxart and icon images are loaded, instead of them being loaded all at once. This is done to prevent memory leaks.

Q: Won't the Rainbow LED feature cause an MCU brick?    
A: Don't worry. MarcusD said that you can only MCU brick on firmwares 8.1 or below.

Q: I installed the TWLNAND side CIA, but I'm still getting the error screen?
A: Make sure you're using an up-to-date CFW, namely [Luma3DS] (https://gbatemp.net/threads/luma3ds-noob-proof-3ds-custom-firmware.411110/).

Q: Why do I get an auto-shutdown when launching a game?    
A: It's due to a pre-patched TWL_FIRM still being installed. Look [here] (https://github.com/AuroraWright/Luma3DS/wiki/FAQ-and-troubleshooting#i-get-an-auto-shutdown-with-gbadsdsiware-games) on how to fix this.

Q: How do I get boxart for games on the flashcard?    
A: Download [this] (https://filetrip.net/dl?efwJ3E2PVt) box art pack. (Credit to Link_of_Hyrule.)
Rename the .png file to, for example: "game.ini.png", and copy it to "sdmc:/_nds/twloader/boxart/flashcard/".

Q: How do I update TWLoader on the 3DS?    
A: To download the latest CIA(s), press START in TWLoader settings, then open your favorite CIA manager, and install "TWLoader.cia" and "TWLoader - TWLNAND side.cia" at "sdmc:/_nds/twloader/cia/".