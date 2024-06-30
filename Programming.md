Programming the Smart Power Bank Keep-Alive Module
--------------------------------------------------

You will need a programmer that supports ATtiny10 TPI protocol, this tutorial will be using a USBasp. Make sure it has the [latest firmware](https://www.fischl.de/usbasp/)!

[[https://raw.github.com/zakkemble/SmartPowerBankKeepAlive/main/wiki/main.jpg|align=center|alt=Main]]

1. Download the latest [SmartPowerBankKeepAlive release](https://github.com/zakkemble/SmartPowerBankKeepAlive/releases).
2. Download [AVR-GCC](https://blog.zakkemble.net/avr-gcc-builds/).
3. Open `/SmartPowerBankKeepAlive/firmware/runmake.bat` with your favourite text editor.
4. Set the `COMPILER` variable to the location of the AVR-GCC bin folder (location must not contain spaces!), for example: `@set COMPILER=C:\Users\Bob\avr-gcc-9.2.0-x64-mingw\bin\`.
5. Connect up the module and USBasp as shown here (an AVR ISP breakout board will be super handy here), the module will also need to be plugged into a USB port for power. Make sure the USBasp GND is connected to the module GND with a crocodile clip or something.

[[https://raw.github.com/zakkemble/SmartPowerBankKeepAlive/main/wiki/wiring.png|align=center|alt=Wiring]]
[[https://raw.github.com/zakkemble/SmartPowerBankKeepAlive/main/wiki/tpilabels.jpg|align=center|alt=TPI Labels]]
[[https://raw.github.com/zakkemble/SmartPowerBankKeepAlive/main/wiki/wired1.jpg|align=center|alt=Wired]]
[[https://raw.github.com/zakkemble/SmartPowerBankKeepAlive/main/wiki/wired2.jpg|align=center|alt=Wired]]

6. Run `runmake.bat`, this will compile the firmware then upload to the ATtiny10.

[[https://raw.github.com/zakkemble/SmartPowerBankKeepAlive/main/wiki/runmake.png|align=center|alt=Output]]