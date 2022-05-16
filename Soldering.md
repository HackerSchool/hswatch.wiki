# Soldering PCB

## How to solder

Before soldering, you should water the cleaning sponge with distilled water and then clean the soldering iron tip by adding some solder to the tip of the iron, and then taking the excess by passing the iron quickly through the sponge. The following image shows the steps needed to solder:
1. With the tip of the soldering iron, heat the joint between the pad and the component;
2. While the pad is being heated by iron, add solder to the joint, by making contact between the solder wire and the pad;
3. Keep the soldering iron for a few seconds in contact with the joint, until the solder makes a pyramid shape all around the joint;
4. Well done, let the joint cool down;

![Soldering tips](https://github.com/HackerSchool/hswatch/blob/master/docs/img/soldering_tips.jpg)

## Soldering order

There are components soldered in both sides of the PCB, the components should be positioned in the side where its outline and identifier is shown. The following images show the PCBs before and after soldering in both sides.

|     | Front  | Back  |
|:---:|:---:|:---:|
| Only PCB | <img src="https://github.com/HackerSchool/hswatch/blob/master/docs/img/pcb_front.png" alt="PCB front" width="80%"/> | <img src="https://github.com/HackerSchool/hswatch/blob/master/docs/img/pcb_back.png" alt="PCB back" width="100%"/> |
| All components soldered | <img src="https://github.com/HackerSchool/hswatch/blob/master/docs/img/peripheral_board_front.jpg" alt="PCB front finished" width="80%"/> | <img src="https://github.com/HackerSchool/hswatch/blob/master/docs/img/peripheral_board_back.jpg" alt="PCB back finished" width="100%"/> |

Due to some joints becoming inaccessible when all the components are soldered, the order in which the components are soldered is important. In this way we suggest the following soldering order:
- Solder resistors R1, R2, R3, R4, R5 in the back side of the board, being:
	- R1 and R2 a [47k&#8486; resistor](https://github.com/HackerSchool/hswatch/blob/master/docs/img/components/47kr.png) 
	- R3 and R4 a [100k&#8486; resistor](https://github.com/HackerSchool/hswatch/blob/master/docs/img/components/100kr.png)
	- R5 a [100&#8486; resistor](https://github.com/HackerSchool/hswatch/blob/master/docs/img/components/100r.png)