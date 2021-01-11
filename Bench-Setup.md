 - Basic setup guide
 - Examples, maybe with photos
 - OBD2 pinout, circle the CANH, CANL, 12V, GND pins
 - Verifying CAN voltages
 - General tips, crimping connectors etc

**Basic bench setup.**

1. DC power supply.
**12V**, minimum **1A DC** power source.
Prefered to use adjustable power supply.

2. Standart OBDII socket can be used as well.
For general purpose usage recommended to use **Y type obd splitter**, that may help in reversing, listening to Can bus during some process.
![Basic Y OBD splitter](https://live.staticflickr.com/65535/50824352722_bfa4c355d3.jpg)
![](https://user-images.githubusercontent.com/75809563/104162550-7e8e0500-53fd-11eb-8526-e518c380a9d9.jpg)

3. Using mb multiplexer may require **switch for kl.15**(ignition) at OBDII's pin 1.
![](https://user-images.githubusercontent.com/75809563/104162558-80f05f00-53fd-11eb-988f-8d5ddc7f47af.jpg)

4. Optional usage of **can bus terminator** (p/n 0025467940) that intended to save your time.
Not all units terminated with resistor (**120 Ohm**) so it must be statically soldered between hi/low lines.
Next advantage that you can quickly network more than one unit.
![](https://user-images.githubusercontent.com/75809563/104162560-8188f580-53fd-11eb-92bc-953670482eb7.jpg)
![](https://user-images.githubusercontent.com/75809563/104162562-82218c00-53fd-11eb-9602-29d11a01f078.jpg)

