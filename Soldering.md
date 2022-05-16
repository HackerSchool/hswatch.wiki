# Soldering PCB

## How to solder

Before soldering, you should water the cleaning sponge with distilled water and then clean the soldering iron tip by adding some solder to the tip of the iron, and then taking the excess by passing the iron quickly through the sponge. The following image shows the steps needed to solder:
1. With the tip of the soldering iron, heat the joint between the pad and the component;
2. While the pad is being heated by iron, add solder to the joint, by making contact between the solder wire and the pad;
3. Keep the soldering iron for a few seconds in contact with the joint, until the solder makes a pyramid shape all around the joint;
4. Well done, let the joint cool down;

![Soldering tips](https://github.com/HackerSchool/hswatch/blob/master/docs/img/soldering_tips.jpg)

## Soldering peripheral PCB

There are components soldered in both sides of the peripheral PCB, the components should be positioned in the side where its outline and identifier is shown (this is the footprint of a component). The following images show the PCBs before and after soldering in both sides.

|     | Front  | Back  |
|:---:|:---:|:---:|
| Only PCB | <img src="https://github.com/HackerSchool/hswatch/blob/master/docs/img/pcb_front.png" alt="PCB front" width="80%"/> | <img src="https://github.com/HackerSchool/hswatch/blob/master/docs/img/pcb_back.png" alt="PCB back" width="100%"/> |
| All components soldered | <img src="https://github.com/HackerSchool/hswatch/blob/master/docs/img/peripheral_board_front.jpg" alt="PCB front finished" width="80%"/> | <img src="https://github.com/HackerSchool/hswatch/blob/master/docs/img/peripheral_board_back.jpg" alt="PCB back finished" width="100%"/> |

**NOTE:** All components should be soldered as close as possible to the board, minimizing the height of the assembled board.

Due to some joints becoming inaccessible when all the components are soldered, the order in which the components are soldered is important. In this way we suggest the following soldering order:
1. Solder resistors R1, R2, R3, R4, R5 in the **back side** of the board, being:
	- R1 and R2 [47k&#8486; resistors](https://github.com/HackerSchool/hswatch/blob/master/docs/img/components/47kr.png);
	- R3 and R4 [100k&#8486; resistors](https://github.com/HackerSchool/hswatch/blob/master/docs/img/components/100kr.png);
	- R5 a [100&#8486; resistor](https://github.com/HackerSchool/hswatch/blob/master/docs/img/components/100r.png);
2. Solder capacitors C1 and C2 in the **back side** of the board, being [33pF capacitors](https://github.com/HackerSchool/hswatch/blob/master/docs/img/components/capacitor.png);
3. Solder buzzer BZ1 in the **back side** of the board, being a [Buzzer 0905](https://github.com/HackerSchool/hswatch/blob/master/docs/img/components/buzzer.jpg). Make sure the **exit sound nozzle of the buzzer is near the plus signal**;
4. Solder transistors Q1 and Q2 in the **back side** of the board, being [2N7000 N-MOS Transistors](https://github.com/HackerSchool/hswatch/blob/master/docs/img/components/2N-700.jpg). Gently bend the component terminals to match the footprint, and make sure the component is **oriented according to the footprint**;
5. Solder switches SW1, SW2, SW3 and SW4 in the **back side** of the board, being [Right Angle Push Buttons 6x6x10](https://github.com/HackerSchool/hswatch/blob/master/docs/img/components/button.png). Use a little more solder in the bigger holes, so that the buttons stay well attached to the board;
6. Solder pin headers J1 and J2 in the **back side** of the board, being [Pin Headers 2x10](https://github.com/HackerSchool/hswatch/blob/master/docs/img/components/pin_header.jpg). **Make sure the pin header is soldered as close as possible to the board and all the pins are making a perfect 90-degree angle with the board. Start by two pins in opposite corners of the pin header and check if the pin header is still well oriented, by checking the two conditions stated in the previous sentence, only then you can solder the rest of the pins;**
7. Solder vibration motor M1 in the **back side** of the board, being a [Vibrating motor 1027](https://github.com/HackerSchool/hswatch/blob/master/docs/img/components/vibrator.png). **The wires of this motor should follow the pin headers direction, making the component stay on the **back side** of the board. Make sure positive wire (red) is soldered in the square pad;**
8. Solder OLED screen J3 in the **front side** of the board, being a [OLED screen 128x64 0.96pol](https://github.com/HackerSchool/hswatch/blob/master/docs/img/components/oled.png). **Make sure the OLED screen is parallel to the peripheral PCB and the pins are solderer as close as possible to the board. Put a piece of paper in the lower part of the OLED screen between the two boards, making sure that the backside of the pin headers never touch de OLED screen board, and the screen is perfectly parallel to the peripheral board;**
9. Solder LED D1 in the **front side** of the board, being a [LED RGB 5mm](https://github.com/HackerSchool/hswatch/blob/master/docs/img/components/led.png). Gently bend the component terminals to match the footprint, and make sure the component is oriented according to the footprint, **the straight side of the LED should match the straight side marked in the PCB;**

## Soldering TTGO PCB

Solder [TTGO female pin headers](https://github.com/HackerSchool/hswatch/blob/master/docs/img/components/pin_header_ttgo.png) in a way that the headers stay in the **same side of the board as the main processor.** **Make sure the pin header is soldered as close as possible to the board and all the pins are making a perfect 90-degree angle with the board. Start by two pins in opposite corners of the pin header and check if the pin header is still well oriented, by checking the two conditions stated in the previous sentence, only then you can solder the rest of the pins;**