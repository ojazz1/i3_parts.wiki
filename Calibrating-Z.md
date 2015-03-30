#Z Calibration
Right now, you should have a printer that wiggles - but your induction sensor is mounted below your nozzle.  The next step is to move the sensor up, bringing the nozzle closer to the build plate.

When homing and leveling, we home to Z .5 - half a mm above the bed - to make sure that the nozzle doesn't scrape up your tape.  Keep that in mind!  This distance is set in the configuration.h of the firmware.

Run G28.  Your printer should home X, then Y, then head to bed center and home Z.  Keep one finger on the emergency stop switch - if your nozzle hits the bed, or endstops grind, hit it.

Once you can home successfully, heat up the hotend to 200C, either in pronterface or with your LCD.  Then adjust the height of your induction sensor - raising the sensor will lower your nozzle, and vice versa.

Home inbetween induction sensor adjustments, until your nozzle is about 1mm above the bed - about half the diameter of your filament.

From there, tighten the induction on lightly - so that you can twist it in its mount.  From here on, you do fine adjustments only by twisting the sensor.  One full rotation = 1.5mm of travel - so turns of 1/4 or less are recommended.

I would print in midair (leave the nozzle 1mm above the bed after homing) just to shake out the gremlins first - on to [[First Print]]!