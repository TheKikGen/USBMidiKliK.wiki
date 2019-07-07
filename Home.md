# Welcome to the USBMidiKliK wiki!

## How to compile the firmware

1. You must have the WINAVR or gcc-avr installed on your computer.
2. Download the last LUFA library here [LUFA USB library](https://github.com/abcminiuser/lufa/archive/master.zip) then unzip files in a LUFA directory. 
3. Download the midiXParser library here [midiXParser](https://github.com/TheKikGen/midiXparser/archive/master.zip) then unzip in a midiXParser directory.
4. Modify the makefile to change the name of the MIDI device, and adjust dependancies directories if needed

To make for uno, use 'make uno'.

To get help, use 'make mdkhelp'.






