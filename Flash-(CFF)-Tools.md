1. Explain limitations first (current naive implementation, no compression or encryption)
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

The ECU uses closed-loop control, a control scheme that monitors outputs of
a system to control the inputs to a system. Gathering data from dozens of different sensors, the ECU performs millions of
calculations each second (this why many people call it Calculator), including looking up values in tables, calculating the
results of long equations to decide on the best spark timing or determining how
long the fuel injector is open.
Generally, we are interested in software part, so we will focus on it.
Siplified hardware sturcture for any onboard unit shold have CPU+FLASH+EEPROM in all their variations. 
By Hardware it may be:
* MCU + Flash memory + eeprom  = 3 separate controllers
* MCU with internal (emulated) Flash + eeprom  = 2 separate controllers
* MCU + Flash with internal (emulated) eeprom   = 2 separate controllers
* standalone MCU.
---------------
* Software

*  Short guide to CS sectors

*  Practical usage overview using CFF Tools
*  code examples & comparisons 
*  etc. that might be not last one

*  Advantages

