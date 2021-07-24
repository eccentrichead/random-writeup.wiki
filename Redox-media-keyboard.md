#### Where it began

After owning and using Mechanical keyboards of standard row staggered layouts, I wanted to experience the columnar split keyboards. Since I have a 3d printer (anycubic i3 mega) which has been my trusty workhorse for past few years, I decided to go DIY keyboard that could make use of 3d printed parts. With this objective in mind I came across [redox media keyboard](https://github.com/shiftux/redox-media-keyboard) which is a slightly modified version of the already popular [redox keyboard](https://hackaday.io/project/160610-redox-keyboard) with addition of rotary encoders and a few more button for media control. 

#### Bill of material 

| Parts                                      | Quantity | links                                                        |
| ------------------------------------------ | -------- | ------------------------------------------------------------ |
| keyswitches of choice (I used gat yellows) | 73       | [Gateron yellows](https://www.meckeys.com/shop/accessories/keyboard-accessories/key-switches/gateron-mechanical-switch/) |
| IN4148 diodes                              | 73       | [IN4148](https://www.amazon.in/SunRobotics-1N4148-Switching-Standard-Through/dp/B07W497DWQ/ref=sr_1_5?dchild=1&keywords=1n4148&qid=1627117361&s=industrial&sr=1-5) |
| rotary encoders / with M6 nuts             | 02       | [M274](https://robu.in/product/m274-360-degree-rotary-encoder-module-brick-sensor/) |
| TRRS audio jack                            | 02       | [Audio Jack – 3.5mm TRRS](https://robu.in/product/smartelex-audio-jack-3-5mm-trrs-sd/) |
| Arduino Pro micro 5v                       | 02       | [arduino pro micro](https://robu.in/product/pro-micro-5v-16m-mini-leonardo-micro-controller-development-board-for-arduino/) |
| Micro USB breakout board                   | 02       | [Micro USB Breadboard](https://robu.in/product/mcu-micro-usb-breadboard-5v-power-supply-module/) |
| USB cables to sacrifice                    | 02       | --------                                                     |
| keycaps set of choice                      | 01       | [Amazon PBT keycaps](https://www.amazon.in/gp/product/B09164467X/ref=ppx_yo_dt_b_asin_title_o07_s00?ie=UTF8&psc=1) |
| 2M of lan cable                            |          |                                                              |

 

#### Build procedure 

* **3d printed parts:** There are few choices here to go with, if you have few spare press switches then could simply proceed to print the top and bottom half stl from the [shiftux](https://github.com/shiftux/redox-media-keyboard/tree/master/scad/stl) repo. In my case, I didn't have those switches I hence ended up modifying those STLs in the repo to incorporate a normal keyboard switch instead. The STLs I used had tolerance issues where the keycaps for those media switches end up rubbing each other slightly too much. Hence I have not added any links or details of it but will try to make it available after correction in the future. In case if you're a pro user of Openscad then you can make use of the scad files in the repo to make the modifications necessary.

* **Wiring diagram**: This build uses the same wiring diagram that the original design uses. 