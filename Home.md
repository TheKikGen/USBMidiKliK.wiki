# Welcome to the USBMidiKliK wiki!

## How to compile the firmware

1. You must have the WINAVR or gcc-avr installed on your computer.
2. Download the USBMidiKlik source code [USBMidiKlik GitHub master source]https://github.com/TheKikGen/USBMidiKliK/archive/master.zip) then unzip files in a directory.: 
3. Download the last LUFA library here [LUFA USB library](https://github.com/abcminiuser/lufa/archive/master.zip) then unzip files in a LUFA directory. 
4. Download the midiXParser library here [midiXParser](https://github.com/TheKikGen/midiXparser/archive/master.zip) then unzip in a midiXParser directory.
5. Modify the makefile in the USBMidiklik directory to change the name of the MIDI device, and adjust dependancies directories if needed
6. To make for uno, use 'make uno'.

To get help, use 'make mdkhelp'.






