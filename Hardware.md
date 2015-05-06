The STC-1000 is a dual stage (i.e. both heating and cooling) microcontroller based thermostat. 

## Opening the STC
First order of business is to open the unit.
![Cut sticker](https://raw.githubusercontent.com/matsstaff/stc1000p/master/usermanual/image_2.jpg)<br>
Start by cutting the sticker on top, or simply peel it off.

![Pull out](https://raw.githubusercontent.com/matsstaff/stc1000p/master/usermanual/image_3.jpg)<br>
Lift the tabs on both sides of the unit, using something flat (like a knife or small flat screwdriver, or even your fingernail) and pull it apart.

![Version](https://raw.githubusercontent.com/matsstaff/stc1000p/test/usermanual/version.jpg)<br>
Once open verify that it is the correct version of the hardware (see the silkscreened **A400_P** on the right).

## General design
The STC-1000 consists of two PCB's, the main board and the display board. They are held together by the solder joints that also passes the signals between them.

![Pinout of the PCB header](https://raw.githubusercontent.com/matsstaff/stc1000-datalogger/master/img/pinout.png)

|Pin number|Description|
|--------|-------|
|1|Thermistor (Sensor 1)|
|2|ICSPCLK / Thermistor (Sensor 2)|
|3|ISCSPDAT / Buzzer|
|4|GND|
|5|GND|
|6|Vcc|
|7|Vcc|
|8|Vcc|
|9|Heating relay|
|10|Cooling relay|
|11|N/C|
|12|nMCLR|
|13|GND|
|14|GND|
|15|GND|
|16|GND|

![STC-1000 PCB](http://i62.tinypic.com/2ivmau9.jpg)<br>
The main board has a small (well... relatively speaking) PCB mounted transformer (the brown rectangular thingy in the image above) that converts mains power to 12VAC (the **only** difference between the 110VAC and 220VAC version is this transformer). This is then rectified and I assume smoothed with a capacitor to give a 'dirty' 12V power bus. This then feeds a linear regulator for a 'clean' 5v power bus.

![Programming header](https://raw.githubusercontent.com/matsstaff/stc1000p/master/usermanual/image_4.jpg)<br>
The board also houses a piezo buzzer (the round black thingy in the PCB image), the two [JQC-3FF](http://www.dfrobot.com/image/data/DFR0017/JQC_3FF%20v1.0.pdf) relays (the two rectangular black things above the transformer), transistors (and flyback diodes) to drive the relays from the 12v bus and the screw type connection terminals in the back. It also has the much needed programming header.

![LED display](http://i58.tinypic.com/331ltlv.jpg)<br>
![MCU](http://i60.tinypic.com/m8jvcw.jpg)<br>
The display board has the LED display, the four buttons and the [Microchip PIC16F1828](http://www.microchip.com/wwwproducts/Devices.aspx?product=PIC16F1828) MCU on the bottom of the PCB.