#### Where it began

After owning and using Mechanical keyboards of standard row staggered layouts, I wanted to experience the columnar split keyboards. Since I have a 3d printer (anycubic i3 mega) which has been my trusty workhorse for past few years, I decided to go DIY keyboard that could make use of 3d printed parts. With this objective in mind I came across [redox media keyboard](https://github.com/shiftux/redox-media-keyboard) which is a slightly modified version of the already popular [redox keyboard](https://hackaday.io/project/160610-redox-keyboard) with addition of rotary encoders and a few more button for media control. 

#### Bill of material 

| Parts                                      | Quantity | links                                                        |
| ------------------------------------------ | -------- | ------------------------------------------------------------ |
| keyswitches of choice (I used gat yellows) | 73       | [Gateron yellows](https://www.meckeys.com/shop/accessories/keyboard-accessories/key-switches/gateron-mechanical-switch/) |
| IN4148 diodes                              | 73       | [IN4148](https://www.amazon.in/SunRobotics-1N4148-Switching-Standard-Through/dp/B07W497DWQ/ref=sr_1_5?dchild=1&keywords=1n4148&qid=1627117361&s=industrial&sr=1-5) |
| rotary encoders / with M6 nuts             | 02       | [M274](https://robu.in/product/m274-360-degree-rotary-encoder-module-brick-sensor/) |
| TRRS audio jack                            | 02       | [Audio Jack – 3.5mm TRRS](https://robu.in/product/smartelex-audio-jack-3-5mm-trrs-smd/) |
| Arduino Pro micro 5v                       | 02       | [arduino pro micro](https://robu.in/product/pro-micro-5v-16m-mini-leonardo-micro-controller-development-board-for-arduino/) |
| Micro USB breakout board                   | 02       | [Micro USB breakout](https://robu.in/product/mcu-micro-usb-breadboard-5v-power-supply-module/) |
| USB cables to sacrifice                    | 02       | [Ptron branded cables](https://www.amazon.in/gp/product/B08Y5Q1W3Y/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1)                                                    |
| keycaps set of choice                      | 01       | [Amazon PBT keycaps](https://www.amazon.in/gp/product/B09164467X/ref=ppx_yo_dt_b_asin_title_o07_s00?ie=UTF8&psc=1) |
| Push button switches                       | 02       | [generic switches](https://www.amazon.in/switch-11x11x4-3MM-Tactile-Button-Self-Reset/dp/B07MDH66DN/ref=sr_1_2?dchild=1&keywords=push+switch+button&qid=1627126984&sr=8-2)                                                             |
| 2M of lan cable                            |          |                                                              |

 

#### Build procedure 

* **3d printed parts:** There are few choices here to go with, if you have few spare press switches then could simply proceed to print the top and bottom half stl from the [shiftux](https://github.com/shiftux/redox-media-keyboard/tree/master/scad/stl) repo. In my case, I didn't have those switches I hence ended up modifying those STLs in the repo to incorporate a normal keyboard switch instead. The STLs I used had tolerance issues where the keycaps for those media switches end up rubbing each other slightly too much. Hence I have not added any links or details of it but will try to make it available after correction in the future. In case if you're a pro user of Openscad then you can make use of the scad files in the repo to make the modifications necessary.

* **Wiring diagram**: This build uses the same wiring between keyswitches and the pro micros that the original design uses. The connections on the pro micro look like below:
![pro micro wiring](https://github.com/shiftux/redox-media-keyboard/blob/master/images/pro_micro_connections.jpg)

* When wiring the top two media switches, the right half wiring in the original plan is correct, for the left half however it was not mentioned, the single switch on the left gets interfaced to column 6.  
* The general approach I went with is using the legs of the diode itself to connect the rows and use the Lan cable wire cores for wiring the columns. They get interfaced to the pro micro using the LAN cable core. Reference images:
![diode wiring](https://i.imgur.com/5POX1Qr.jpg)
![Full wiring reference](https://i.imgur.com/yNIG2Ca.jpg)
* The encoders on both sides wired as below:

  | Pro micro pins | encoder pins |
  | -------------- | ------------ |
  | enc_padA       | CLK          |
  | enc_padB       | DT           |
  | Nil / None     | SW           |
  | VCC            | VCC          |
  | GND            | GND          |

  Since pro micro will have no more free pins left the buttons on the encoders cannot be used at this point. The left encoder controls the 
  volume whereas the right one is configured to control page scrolls. 
* Once the wiring is ready prepare the micro USB breakout board, cut the micro USB type cable to the required length and expose the core wires which can be further prepared to be solder to the breakout board. Ensure, each of the core wires is correctly connected to the right solder point on the breakout board. Reference to the internal wiring make of micro USB cable is as below:

   ![micro usb internal wiring](https://2.bp.blogspot.com/-iPQqbqwDbp8/VsGU9aRDCyI/AAAAAAAAANY/A6ncMpe2vTg/s640/001.jpg)

  The simplest trick to ensure the correct wires are solders to the respective points on the breakout is by using the multimeter to perform a simple continuity test by touching the exposed cable wire with one positive probe and the ground probing touching the links at the base of the USB connector on the breakout board. It is very important to ensure this is current else this will lead to `overcurrent condition` errors while connecting the micros to your pc and could potentially damage the them. 

**Note:** The Ptron branded cable has the ground and VCC wire color reversed in comparison to the reference image. This took me a while to figure and I almost damaged one of my micros. Hence the wiring color codes should not be blindly trusted. 

* Solder the push button switch between `GND` and `RST` pins of the micros. This will help when modifying and reload the firmware on the micros. 

* This keyboard uses the serial connection which needs three wires which means it can connect over normal TRS jacks. Though we are using 4 pole TRRS connector, the wiring should not be difficult. I referred to one of the nice build logs of a [dactyl manuform](https://nickgreen.info/dactyl-manuform-build-log/) to have the TRS configuration in place. It is very necessary to ensure two things while wiring the jacks:
    * Ensure the solder properly holds up on the jack's end, since the pins are quite small, there is a good chance of a cold joint situation.
    * Once the wiring is done, use the multimeter to check between ground and the VCC as well as GND and Serial pins with the TRS cable attached to the port. With the keyboard connect to a laptop it should roughly give a reading of 4.7v to 4.8v for both conditions. This step is very necessary to avoid headaches related to both halves being unable to talk to each other.

At this point, the physical wiring should be ready. Ensure to check all the solder joints made so as to see if the connections are working as intended.

#### Putting them together:
The case is held together with M4x12 screws. Whereas the TRS port, the reset switch, and the USB breakout need to be hot glued in place. 
At the end it will look something like this:
![final wiring](https://i.imgur.com/xmSdNlK.jpg)

* For accessing the reset switch it would be necessary to drill a small hole on the case where the reset button could be pressed with a pin or tweezer to setting up the flash option.
* Since the USB break-out board will be the main point of contact where the cable will be plugged/unplugged frequently, in this build I have secured it better with two M4x8mm screws before hot gluing it.

#### Firmware Flashing 

* Use the steps provided in the [redox-media firmware](https://github.com/shiftux/qmk_firmware/tree/redox_media/keyboards/redox/media) fork to flash the firmware on each micros. The qmk configurator offers a good [testing portal](https://config.qmk.fm/#/test) to verify if the keys are responding properly post the fash operation.
* The current mapping that I use for the keys looks like this:
![keymaps](https://i.imgur.com/wY7yWfn.png)
This feels more close the row staggered layout with right and left shifts and other keys placed almost in the same location.
