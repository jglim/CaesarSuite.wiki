1. Explain limitations first (current naive implementation, no compression or _encryption_)
2. Export CFF into individual memory-mapped data segments
3. Reassemble modified CFF files
4. Technical note:
 4.1. Reassembly capability
 4.2. Reassembly limitations

***
that may be long story .... so set up your beer and chips ))
Would be updated on AIR , it is difficult to group all the information in the head , ill try..
***
Another way to sort it out
*  Basic control unit structure. Should make things clear.
![](https://live.staticflickr.com/65535/50825127418_34231aa55b_z.jpg)

  The ECU uses closed-loop control, a control scheme that monitors outputs of a system to control the inputs to a system. <br>
Gathering data from dozens of different sensors, the ECU performs millions of calculations each second (this why many people call it Calculator), <br> including looking up values in tables, calculating the results of long equations to decide on the best spark timing or determining how long the fuel injector is open.<br>
  Generally, we are interested in software part, so we will focus on it.<br>
Siplified hardware sturcture for any onboard unit shold have CPU+FLASH+EEPROM in all their variations. 
By Hardware it may be:
* MCU + Flash memory + eeprom  = 3 separate controllers group
* MCU with internal (emulated) Flash + eeprom  = 2 separate controllers group
* MCU + Flash with internal (emulated) eeprom   = 2 separate controllers group
* standalone MCU.
---------
* Software
Group of controllers contain microcode that we call "software". <br>
 Software (SW) = MCU SW (Part1) + Flash SW (Part2) + Eeprom (Part3).<br>
I call it group because in most ecus P1+P2+P3 form an integral part of Software.<br>
Lets say we take dump from MCU(as is) that represent ECU N1 with SW version "1" to ECU N2 with SW version "2". It wont work.<br>
If we manipulate same way only with Flash(as is) - 50\50 % - ecu may be able to communicate via CAN - but wont start engine.<br>
From EDC16 generation immobilizer data may be stored in flash - as emulated EEprom.<br>
Part3 Eeprom store long term data - VIN , injector codes , variant codings, etc.<br>
Different ecu types have its own structure (i wish we can arrange this data one day).<br>
For Example try to find VIN in Flash of CRD2, its encrypted, and only one way to find it out -change it using embedded functions and compare files.
---------------
*  SW and CS sectors <br>
Flash SW = Bootloader + firmware + calibrations + Checksum (CS).<br>
Dependent on ECU type CS blocks may exist more than one<br>
In the process of running the firmware, the software applies for the necessary values in the area of calibrations and applies them depending on the instructions.<br>
In case of calibrations been modified to improve engine performance withought correction of CS - it would loop bootloader, or may be unpredicted.<br>
Oftenly CRD2\CRD3 units went bootloader loop after sw update - yes because of incorrect CS \ or wrong CFF been flashed.<br>
* **CFF....**  <br>
CAESAR Flash File - binary format with flash data. Can contain multiple areas / FlashKeys.<br>
CFF = flashware files. CFF is good solution for updating units SW, like we does with our iPhone or Droid. <br>
 Daimler thinked ahead and understood that SW written by people and they can do mistakes aswell, CFF is a panacea to change software without changing hardware. <br>
СFF doesnt include ALL data like ECU does. Bootloader keeps ECU alive during changing or updating SW with CFF.<br>

*  Limitations<br>
Fixing CS in modified Engine ECU flash is part of another tools. <br>
Fixing CS in modified flash of instrument cluster or EZS looks impossible due lack of tool that able to do that (for today, there must be a way!).<br>
All this arent CaesarSuite limitations, its just not his part of job.<br>

*  Advantages<br>
If youre doing chip tuning, egr, dpf, swirl flaps, NOx, SCR or so, you might have bunch of tools to flash different ecu's by BDM pads or direct OBD, or one expensive. <br>
But what if your client on another side of Earth, having only J2534 or C3\C4 multiplexer - no way to help(can flash factory CFF only).<br>
For today editing CFF gaves us ability to modify Engine units SW in way we want, then upload it to ECU withought having special flash tools.<br>
All we need for it is original or china MB mulitplexer or tested J2534 tool.<br>

*  Practical usage overview using CFF Tools
*  code examples & comparisons <br>
As example ill take CR4_NFZ, and one of most popular sw CFF.<br>
![](https://live.staticflickr.com/65535/50826509321_d518bd3127.jpg)<br>
Slice cff.<br>
![](https://live.staticflickr.com/65535/50826509331_0f20247024_m.jpg)<br>
Then compare original flash to sliced parts from cff. <br>
Block1.<br>
![](https://live.staticflickr.com/65535/50826509316_ed17f60f53_h.jpg)<br>

Block4.<br>
![](https://live.staticflickr.com/65535/50826605507_cafa485be1_h.jpg)<br>
Block4 2d view.
![](https://live.staticflickr.com/65535/50826605572_f69990cb4e_h.jpg)<br>
EOF = 1FFFFF<br>
HEXtoDEC 1FFFFF = 2 097 151 bytes = 2 Kb <br>
Block5. MCU Flash block <br>
![](https://live.staticflickr.com/65535/50825761903_46a94c0467_h.jpg)<br>
Pay attention that 0x404000 is mapped for MCU 0x004000 adress. So we can make conclusion that MCU flash begining mapped internally to ECU by 0x400000 adress.
*  etc. that might be not last one
