The best way to access Night Stalker resources like bitmaps or gameplay is to emulate Intellivision on your system. Another group has created an Intellivision emulator called **jzIntv**. Below instructions aim at helping you install jzIntv, the required SDL framework, the Night Stalker rom, and how to put it all together.

* Download jzIntv binaries

  * Go to [this homepage](http://spatula-city.org/~im14u2c/intv/) and download newest jzIntv builds.

  * For macOS, [this](http://spatula-city.org/~im14u2c/intv/dl/jzintv-20200712-osx-sdl2.zip) would the binary.

* Unpack binaries to a folder, e.g. /Users/donald_duck/jzIntv

* Find and install Intellivision Executive BIOS and Graphics ROM

  * Both files are required to run cartridge roms

  * Search for them via your favorite search engine and download them to the jzIntv subfolder called "rom"

  * At the time of this article, I was able to find them [here](https://archive.org/details/OpenEmuBIOSPack)

* Download Simple DirectMedia Layer (SDL)

  * Go to [this homepage](https://github.com/libsdl-org/SDL/releases/tag/release-2.26.5) and download newest SDL2 build, preferred download artifact is the DMG version

  * Install SDL2 per the ReadMe.txt instruction that are bundled with the with download artifact

* Find and download Night Stalker rom content

  * Search the internet for a rom image of Intellivision's Night Stalker and download it

  * At the time of this documentation update, I was able to find it [here](https://www.myabandonware.com/game/night-stalker-eb2#download)

  * Create a folder called "cartridge" under the previously created root folder for jzIntv and move the downloaded Night Stalker rom to that folder

* Test the emulator and load the Night Stalker cartridge via jzIntv

  * Execute the following terminal command (macOS example): `./bin/jzintv -z1 cardridge/Night\ Stalker\ \(1982\)\(Mattel\).bin`

  * Above execution call can also been put into a batch/shell file

