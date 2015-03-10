# Tools Required
* Soldering Iron - any cheap iron will do, but if you want my recommendation, buy something with a digital temperature readout.  You won't need it here, but you could use it to replace components on your RUMBA or in your power supply, even.
* Phillips screwdriver
* Flush cutters
* Scissors/exacto
* lighter/heatgun
* Wire cutters/strippers

# Parts Required
* Heated bed
* M3 screws, nuts and standoffs
* Thermistor, and thin wire for same (found in electronics kit)
* cylinder crimp thingies, if you have any leftover from the hotend assembly
* heat shrink tubing
* PET or Kapton tape
* 16 gauge wire
* Zip ties

#Thermistor Wiring
1. Using the thermistor and thermistor lead provided with your electronics, wire up your thermistor.  You'll need a few short lengths of heatshrink tubing as well.
Bend the ends of the wire down:
![](https://github.com/paenian/i3_parts/blob/master/bg6_pics/IMG_2108.JPG)
I've cut mine offset, so that the joints aren't rubbing against eachother.
![](https://github.com/paenian/i3_parts/blob/master/bg6_pics/IMG_2110.JPG)
Pro Tip: heatshrink on wires _before_ soldering together.
![](https://github.com/paenian/i3_parts/blob/master/bg6_pics/IMG_2112.JPG)
Solder each leg, then slide the heatshrink over the joint and heat it to attach.  Clamping the wire in a third hand helps, as does crimping the joint with needlenose pliers beforehand.
![](https://github.com/paenian/i3_parts/blob/master/bg6_pics/IMG_2113.JPG)
Tape the thermistor to the bed, leads pointing straight at the power input pads.  Be sure to tape onto the side with the traces, NOT the flat copper side.  Also make sure to spread the legs out, and tape well to prevent shorting the leads.
<hr>
#Heatbed Power Wiring
2. You'll use the same power cord as what's powering your printer - nice thick and flexible 16 gauge wire. You don't want both of the 16 gauge wire to be stripped to the same length (it won't lie flat on board), make the one attached to the "3" copper plate slightly longer. You need enough slack such that your bed can move all the way forwards and backwards - kind of crucial.
Leave the power wire long for now - you can cut it to length once the bed is mounted.  You should have at least a foot of wire.

3. Solder the power leads on
![](https://github.com/paenian/i3_parts/blob/master/bg6_pics/IMG_2107.JPG)
Note the wire direction - when your bed is flipped over and mounted, the wire will be facing forwards, and zip tied (along with your thermistor lead) to the MDF bed.<br>
We are using 24V power, so only solder to pads 2 and 3.<br>

4. Tape it up!
Using 2" strips of PET tape, secure the thermistor and power wires to the bed.  I do two coats, horizontal and then vertical - to make sure that the thermistor is well situated.  The tape also helps to insulate the bed.
![](https://github.com/paenian/i3_parts/blob/master/bg6_pics/IMG_2115.JPG)
<br><br>
We use PET tape because it has a high-temperature silicone adhesive which won't break down when the bed is heated.  Kapton is a similar alternative, but it is considerably thinner and somewhat more expensive.  This tape is most commonly used in powder-coating, which might help you find it.
<hr>

5. Mount the bed!
Using four m3x20mm screws and 4 small lasercut standoffs mount the bed.  Your wires will be on the left, pointing towards the front of the bed.<br><br>
Three screws go in the corners, and the 4th is attached right by the wires.

6. Zip tie the wires to the bed.
Once the bed is securely mounted, zip tie both the power and thermistor leads to the bed.

7. Zip tie the wires to the base
There are two holes in your base plate as well to zip tie the wires in.  With the bed all the way to the back, make sure that your wires have a good arc and aren't being pulled.  Tie loosely, and slide the bed forwards.  Shorten the wire as much as you can as long as it doesn't kink or bind on anything, then tighten the bottom zip tie.

8.  Finally, cut and strip the wires and tie them into the electronics, into the HB-OUT terminals.
Plus and Minus don't actually matter here.

9.  Done!




