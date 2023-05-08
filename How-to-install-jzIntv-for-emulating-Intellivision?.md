The best way to access Night Stalker resources like bitmaps or gameplay is to emulate Intellivision on your system. Another group has created an Intellivision emulator called jzIntv. Below instructions aim at helping you install jzIntv, the required SDL framework, the original Night Stalker rom, and how to put it all together.

* Download jzIntv binaries

  * Go to [this homepage](http://spatula-city.org/~im14u2c/intv/) and download newest jzIntv builds.

  * For macOS, [this](http://spatula-city.org/~im14u2c/intv/dl/jzintv-20200712-osx-sdl2.zip) would the binary.

* Unpack binaries to a folder, e.g. /Users/donald_duck/jzIntv

* Find and download Intellivision Executive BIOS and Graphics ROM

  * 

* Download Simple DirectMedia Layer (SDL)

  * Go to [this homepage](https://github.com/libsdl-org/SDL/releases/tag/release-2.26.5) and download newest SDL2 build, preferred download artifact is the DMG version

  * Install SDL2 per the ReadMe.txt instruction that are bundled with the with download artifact

* Find and download Night Stalker rom content

  * Search the internet for a rom image of Intellivision's Night Stalker and download it

  * At the time of this documentation update, I was able to find it [here](https://www.myabandonware.com/game/night-stalker-eb2#download) or [here]()

  * Ensure that the (unpacked) rom file ends on file extension ".int"

  * Create a folder called "cartridge" under the previously created root folder for jzIntv and move the downloaded Night Stalker rom (ending on .int) to that folder

* Create a batch/shell file that will capture the CLI commands required for locally emulating Night Stalker

  *  

