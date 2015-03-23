# Tools Required
* Soldering Iron - any cheap iron will do, but if you want my recommendation, buy something with a digital temperature readout.  If you won't need it here, but you could use it to replace components on your RUMBA or in your power supply, even.
* Phillips screwdriver
* Flush cutters
* Scissors/exacto
* lighter/heatgun
* Wire cutters/strippers

# Parts Required
* Two mechanical endstops - X and Y
* Two printed endstop mounts
* Induction sensor
* endstop wiring connectors
* M3 screws and nuts
* heat shrink tubing

#Mechanical Endstop Wiring
1. First mount the endstops - that'll save you the trouble of using a third hand to hold 'em in place while you solder.  Your endstops don't have connectors, so we'll be soldering the leads on directly.
![](https://github.com/paenian/i3_parts/blob/master/bg6_pics/IMG_2094.JPG)
Your Y endstop is mounted to the rear left of the machine:
![](https://github.com/paenian/i3_parts/blob/master/bg6_pics/IMG_2097.JPG)
Your Z endstop is mounted to the left middle:
![](https://github.com/paenian/i3_parts/blob/master/bg6_pics/IMG_2096.JPG)<br>
Make sure that the Y bed and X carriage hit the endstop - you'll hear a little click.

2. Solder endstop leads to endstops
First slide three small bits of heatshrink onto your endstop wires.
You can cut the Y endstop to length exactly, but the X one will need some slack as the X axis moves up and down.<br>
Tin the ends of the endstop as well as the wires.<br>
Attach wires to the leads - Black is ground (-) , Red is power (+), and Blue is Signal (S).

3. Plug endstops into the electronics.  Again note the color/orientation of your connector.<br>
These are XMin and YMin endstops.<br>
You will have a ZMin as well, that's the induction sensor we'll mount next.<br>
There are no Max endstops.

#Induction endstop wiring
4. Mount induction sensor to your printer.<br>
You can throw away the mounting hardware it comes with - our clamp works better.<br>
The sensor should be mounted level with the hotend tip - we'll adjust it up out of the way later.

5. Wire up the sensor<br>
We'll wire the three leads of the induction sensor just like we joined the thermistor leads.<br>
Cut one of the endstop looms to just a few inches long.<br>

6. Induction Sensor WIRE COLOR.<br>
Blue is Ground (-)<br>
Brown is power (+)<br>
Black is Signal (s)<br>
SENSOR BLACK connects to Endstop Blue.<br>
SENSOR BLUE connects to Endstop Black.<br>
SENSOR BROWN is slightly different - it'll connect to Endstop Red, but the sensor needs 6v or greater, and the endstop only supplies 5v.  Go ahead with soldering and covering in heatshrink.

7. Pop the red connector out of the endstop wire using a tiny screwdriver and/or black magic, then snake it over to the +PWR lead on the RUMBA.  This will give the induction sensor whatever voltage you're feeding the RUMBA, in this case 24v.  You could lead it to the +12v as well, but we already put a couple of fans on him.
