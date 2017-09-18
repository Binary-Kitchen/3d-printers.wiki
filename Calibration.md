# Calibration

## Stepper Calibration
We are using [Triffid Hunter's Calibration Guide](http://reprap.org/wiki/Triffid_Hunter%27s_Calibration_Guide/de) with the following parameters:

- Full steps per revolution: **200 Steps** (1,8° per step)
- Stepper driver: **16 Microsteps** (A4988 Driver)
- Pulleys: **16 Teeth**
- Belt pitch: **T2,5** (2,5 mm)
- thread pitch **1** (1 mm/step)
- Teeth on the extruder gear: small wheel **11 teeth**, big wheel **39 teeth**
- effective diameter **7 mm**

## Bed Leveling
To level the height, we are using a smoothed metal rod with exact 12mm (the size does not matter, only an exact value). Drive the Extruder to 12 mm and see if the rod gently fits below the extruder's tip. Test this for every corner of the bed.

If the rod does not fit there are several possibilities to adjust:

1. Try to reach the same deviation for all four bed corners. (If this is already the case, you can skip the next steps.)
1. For achieving individual changes for each corner, you can adjust the spacing between the bottom and top plate of the printing bed. There are several metal flakes with an exact height of 0.1 mm, 0.2 mm and 0.4 mm which can be clamped between the screws.
1. To change the height for two corner of same x-position deactivate the motors and carefully rotate the threaded bar for adjusting.

Now every corner should have the same height. As a last step you have to tell the firmware the new Z_HOME position by adjusting the firmware.