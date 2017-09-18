# Troubleshooting and FAQ

This troubleshooting and FAQ is only for the Mendel90 but can be used in parts for other 3D-printers.

## Things to Consider
* ALWAYS make sure that the filament roll can roll cleanly. If the filament becomes knotted, this can destroy the 3D printer.
* Keep the printing bed clean of dust and fat.
* Settings on the 3d-printer computer in the kitchen will be reset after restart.
## FAQ

### The filament is running out, what should I do?
NEVER allow the printer to print blank. Before the filament becomes empty, do not print and rather throw away some filament!

### Change filament. How do I do that?
To change the filament, the printer should be heated to the correct filament temperature via OctoPi control. Switch off the motors and manually remove the old filament from the extruder wheel (slowly and carefully, so that the filament does not tear off) and screw in the new filament and push it out of the extruder carefully and slowly.

### Which filament can be printed?
Everything what you can print with a 3D-Printer and 1,75mm diameter. No own material is allowed to print in the Mendel90. Use the Kitchen spools.

### Which temperature should I use?
This is depending on the filament. We mostly use [Colorfabb nGen](https://colorfabb.com/materials/co-polyesters/ngen) but also have different materials. Pleas ALWAYS check the label on the filament spool and also consider this guide for nGen: [How to print with nGen](http://learn.colorfabb.com/how-to-print-with-ngen/)

### No filament comes out of the nozzle but gets still pulled from the spool. Whats wrong?
Stop the extrusion process! This mostly means the nozzle is blocked. Try following steps:
1. If Timo is available. Call him!
2. Heat up the extruder to the melting temperature of the filament.
3. Turn off all motors
4. Very slowly screw out the filament. If you have the feeling, there is no movement. Stop.
5. If everything has come out. Try to refill filament to the extruder (see changing filament).
6. If something got stuck. Tell Timo, the extruder must be dismantled.

### How do I clean the printing bed?
The printing bed must always be free from fat and dust. Clean it with alcohol or if you use the glue stick: Soap water. Be careful so that no liquid goes to the electronic parts.

### My print does not look nice. What can I do?
During the slice process, there are many parameters that influence the 3D printing process. Different error patterns indicate different parameters. The following instructions provide a good overview of the common mistakes: https://all3dp.com/1/common-3d-printing-problems-troubleshooting-3d-printer-issues/

### I have an Idea. How can I create a model?
First of all, have a look at all these thing-databases out there. A good source for stuff is https://www.thingiverse.com/.
If you want to create models by your own you need CAD-Tools:
* https://www.tinkercad.com/ (Easy to use, basic but good)
* https://www.freecadweb.org/ (Very complex but you can do everything with it)