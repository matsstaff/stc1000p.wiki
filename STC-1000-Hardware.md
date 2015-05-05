The STC-1000 is a dual stage (i.e. both heating and cooling) microcontroller based thermostat. 

## General design
The STC-1000 consists of two PCB's, the main board and the display board. They are held together by the solder joints that also passes the signals between them.

The main board has a small PCB mounted transformer that converts mains power to 12VAC (the **only** difference between the 110VAC and 220VAC version is this transformer). This is then rectified and I assume smoothed with a capacitor to give a 'dirty' 12V power bus. This then feeds a linear regulator for a 'clean' 5v power bus.
The board also houses a piezo buzzer, the two [JQC-3FF](http://www.dfrobot.com/image/data/DFR0017/JQC_3FF%20v1.0.pdf) relays, transistors (and flyback diodes) to drive the relays from the 12v bus and the screw type connection terminals in the back. It also has the much needed programming header.

The display board has the LED display, the four buttons and the [Microchip PIC16F1828](http://www.microchip.com/wwwproducts/Devices.aspx?product=PIC16F1828) MCU.

## Front panel
![Front panel](https://raw.githubusercontent.com/matsstaff/stc1000p-ovbsc/work/img/front.png)