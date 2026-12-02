


# esp32_media_speaker
Home assistant connected media speaker using a chinese replica amazon echo device. 

No voice, purely a speaker with led's and utilising the existing button board for controls.

Features: 

+ Works as media player entity in home assistant
+ Dim red LED on idle, green led on volume up, blue on volume down, and rainbow when playing from Music Assistant
+ Original buttons on top of speaker repurposed and available (as default mode button is led on and off)

NOTE: The speaker is kinda sucky so don't expect it to be any good for music. I built it as a bedside speaker to read audiobooks and play sleep sounds. 

<img width="2800" height="2981" alt="IMG_20261122_133715" src="https://github.com/user-attachments/assets/3bcaf3de-d58a-4eec-a18c-b326d41fd8be" />

Issues: I do get speaker feedback momentarily when turning LED on and off. I guess some shielding between the speaker and esp32 would be nice.

Parts:

ESP32 S3 N16R8 https://www.aliexpress.com/item/1005006418608267.html

MAX98357 Amplifier https://www.aliexpress.com/item/1005009601886478.html

Sperical design Speaker https://www.aliexpress.com/item/1005013234860983.html or https://www.aliexpress.com/item/1005012727198344.html

WS2812B 8 LED Ring https://www.aliexpress.com/item/1005012186278832.html

Teardown:

+ Fairly straightforward. Remove the adhesive ring from the foot of the device will reveal four screws

+ remove those four screws and then a further two screws will reveal. Remove those two and the front of the unit will start to come free. The rear of the cloth section is secured with two clips which are free'd with a pry tool. 

+ dispose of the circuit board, and the battery compartment. 

<img width="1000" height="1300" alt="IMG_20261122_134915" src="https://github.com/user-attachments/assets/005efa79-5053-4dec-ade2-68deab2a60f5" />

+ The existing button board can be popped out and then repurposed using the wiring on the schematic

<img width="1000" height="1300" alt="IMG_20261122_143733" src="https://github.com/user-attachments/assets/e8f6a627-b4b3-4a56-9fe1-bc0085080dcf" />

+ Glue in place and then build the rest of the setup using the schematic

<img width="1000" height="1300" alt="IMG_20261122_144521" src="https://github.com/user-attachments/assets/9918a27e-3af3-4f28-9494-af0e6d5efa95" />

+ Led ring to the bottom, and job finished. Note that I did dremel some of the internal plastics off, notable at the non-usb end of the esp32, i cut down that plastic support to then rest the esp32 on

<img width="3000" height="4000" alt="IMG_20261202_121606" src="https://github.com/user-attachments/assets/49438407-5341-46f3-ad64-803e8e257792" />

<img width="3072" height="4096" alt="IMG_20261202_124727" src="https://github.com/user-attachments/assets/e9df9bf4-d16d-4206-bdbd-7dc205f7ab0f" />


Schematic
---------

<img width="1536" height="1024" alt="schematic-final" src="https://github.com/user-attachments/assets/cd836055-1be5-440f-a41b-772527542b40" />

YAML
----

Flash through ESP Home as usual. Note you will need to change any media player entities. mine is set for "red speaker" using "music assistant"

Entities
---------

The mode button is auto assigned to LED off and on in the Yaml. the volume LED's are defined in the yaml, but i used helper objects to map the physical buttons to volume up and down

<img width="976" height="616" alt="Screenshot_20261202_145841" src="https://github.com/user-attachments/assets/74f56608-55fc-4b89-8129-b8010b0d29ce" />
