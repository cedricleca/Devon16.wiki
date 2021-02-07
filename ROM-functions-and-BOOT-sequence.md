# ROM functions
* SetDefaultScreen
* SetDefaultPalette
* SetDefaultFont
* print
* clear line
* shift screen up
* Hline
* Vline
* Box
* Line
* Triangle
* Sprite
* LZ Decompress
* Math functions
* memcpy
* memset

# BOOT sequence
* copy the Vector table to ram
* set Vector table base to ram
* setup default display values
* copy & set default clut values
* copy default font to ram
* reset sound features
* copy splash screen to vram
* Init rom functions data
* check cartridge
* exec cartridge
* halt
