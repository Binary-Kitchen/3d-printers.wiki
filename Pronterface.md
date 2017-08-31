[Pronterface](http://www.pronterface.com/) is a simple tool to send basic commands to the printer. With the program it is possible to send [G-code](https://de.wikipedia.org/wiki/Computerized_Numerical_Control#DIN.2FISO-Programmierung_bzw._G-Code) commands directly to the printer. For the Mendel90 we recommend the following config files:

* Linux: [pronsolerc.zip](https://github.com/Binary-Kitchen/3d-printers/blob/master/misc/pronsolerc.zip) (lay in home directory)
* Windows: [printrunconf.ini.zip](https://github.com/Binary-Kitchen/3d-printers/blob/master/misc/printrunconf.ini.zip) (in the directory of .exe)

The surface should look like this or like this:
![Pronterface Surface](https://github.com/Binary-Kitchen/3d-printers/blob/master/misc/pronterface-surface.png)

## Connect to printer
1. Top left select "Com3" (Windows) or "dev/ttyUSB0" (Linux) @ 250000
1. Press Connect
1. The log on the right should show "Connect... start printer is now online".
1. Press button for home position to test connection

## Important commands for Pronterface
* Getting to position quickly: **G1 X0 Y0 Z100 F30000**