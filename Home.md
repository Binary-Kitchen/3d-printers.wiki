There are currently two 3D printers in the Binary Kitchen:

* **Mendel90** (status: active)
* **Fabster** (status: defective heated bed)

# Mendel90
<img src="https://github.com/Binary-Kitchen/3d-printers/blob/master/misc/mendel90-kitchen.jpg" width="300">

The Mendel90 is a permanent loan from Timo and may only be used after instruction.

* Nozzle diameter: **0.4 mm** (different nozzles are possible)
* Pressure range: **200x200x200x200 mm**

## Access the Printer
To access the Mendel90 you can use the OctoPrint web interface available at https://spaghetti.binary.kitchen (only internally accessible).

## Software
To run the Mendel90 you need different software depending on what you want to do. Both are installed on the Kitchen computer (Slic3r via program menu and Pronterface is in ~/3D-Printing/Printrun).

- **[Pronterface](Pronterface)** (deprecated! only needed if OctoPrint is not available)
- **[Slic3r](Slic3r)**
- **Arduino IDE v1.0.1**

## Calibration
In order to obtain exact print-outs it is necessary to calibrate the 3D printer accurately. For the mendel90 there are different possibilities. For details see [Calibration](Calibration).

## Troubleshooting
### The filament is running out, what should I do?
NEVER allow the printer to print blank. Before the filament becomes empty, do not print and rather throw away some filament!
### Change filament. How do I do that?
To change the filament, the printer should be heated to the correct filament temperature via OctoPi control. Switch off the motors and manually remove the old filament from the extruder wheel (slowly and carefully, so that the filament does not tear off) and screw in the new filament and push it out of the extruder carefully and slowly.
### Which filament can be printed?
Everything what you can print with a 3D-Printer and 1,75mm diameter. No own material is allowed to print in the Mendel90. Use the Kitchen spools.
### Which temperature should I use?
This is depending on the filament. We mostly use [Colorfabb nGen](https://colorfabb.com/materials/co-polyesters/ngen) but also have different materials. Pleas ALWAYS check the label on the filament spool and also consider this guide for nGen: [How to print with nGen](http://learn.colorfabb.com/how-to-print-with-ngen/)
### No filament comes out of the nozzle but gets still pulled from the spool. Whats wrong?
Stop the extrusion process! This mostly means the nozzle is blocked. 