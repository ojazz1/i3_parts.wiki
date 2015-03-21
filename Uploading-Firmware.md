#Electronics
The electronics we are using are based around the Arduino 2560-R3 microcontroller, just like the stock Arduino Mega boards.  As such, we'll need the Arduino environment to upload firmware.<br><br>
Follow the Arduino installation instructions for your preferred operating system.<br>
[http://www.arduino.cc/](http://www.arduino.cc/)
<hr>
#Driver
Windows needs a Rumba driver, found here:
[Rumba page on RepRapWiki](http://reprap.org/wiki/RUMBA)
All other operating systems have the driver built in.
<hr>
#Connector
You'll also need a USB A to Mini B cable; it's not your cell phone charger, but it is used in a lot of digital cameras.  It's your usual computer-side connector on one end, and a small, little hat-type thing on the other.
![](http://en.wikipedia.org/wiki/USB#Mini_and_micro_connectors)
There's a picture on Wikipedia.<br><br>
<hr>
#Firmware
We'll be using the stock Marlin firmware, hosted in Github:
[https://github.com/MarlinFirmware/Marlin](https://github.com/MarlinFirmware/Marlin)

Scroll down and on the right click either "Clone in Desktop" OR "Download ZIP"
If you Clone in Desktop you need to make a GitHub account and download GitHub. The benefit of Cloning in Desktop is that it allows you to make changes to the code and improve it in the future.

After you download the Marlin firmware, you need to open up the Arduino file called "Configuration.h". Paul made a different Configuration.h file specifically for our printer that you can find through the link below. Either download, copy and paste this code into your current Configuration.h file, or go through your file line by line and change it to look like Paul's Configuration.h file.
https://github.com/paenian/i3_parts/blob/master/Configuration.h

Make sure your Connfiguration.h file compiles (click on the verify button at the top left, its a check mark). You may have to uncomment the #define DISPLAY_CHARSET_HD44780_JAPAN line of code.

Plug in USB cord to connect laptop to RUMBA board. Upload the code (arrow button at top left of Arduino environment). 
<hr>

#Host Software
The host connects your computer to your printer; it allows you to control everything, and print.  Once your printer is tuned, you can print directly from SD, but for now it's nice to home from a laptop.

Go to pronterface
http://www.pronterface.com/
Scroll down to where it says "Download". Click "Windows & OSX binaries" if you have Windows

#Connecting
Your printers are configured to connect at 115200 bps - so set pronterface to that.  The right pane shows you printer communication, and lets you send raw gcode to the printer.

All the commands that your printer understands are listed on the Marlin github:
[Gcodes!](https://github.com/MarlinFirmware/Marlin/blob/Development/Documentation/GCodes.md)

Try sending M119 - output endstop status.  This will list which endstops are triggered.
Hold down a switch and send M119 again - is it triggering?

Go ahead and play around, testing your endstops and motion.