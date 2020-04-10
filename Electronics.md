## Overview
Main pcb design and sensors of the robot for the categorie Soccer Lightweight, you can see how it's divided our pcb per areas and the features of each one.

## Tech Used
Each pcb was designed on EasyEda.

## Block Diagram
We designed our pcb at the same page but divided by areas.
These areas are:
1. _Power Supply_
2. _Logic Vision_
3. _Control of sensors by multiplexor_
4. _Connection of multiplexor and Arduino Mega through Arduino Nano_

**Power Supply**

![powersupplymodule](https://github.com/gabyjazzmin/RoboCup_SoccerLight_2020/blob/master/PCB-2020/Block-Diagram/powersupplymodule.PNG)

**Logic Vision**

![logvision](https://github.com/gabyjazzmin/RoboCup_SoccerLight_2020/blob/master/PCB-2020/Block-Diagram/logvision.PNG)

**Control of sensors by multiplexor**

![logicmux](https://github.com/gabyjazzmin/RoboCup_SoccerLight_2020/blob/master/PCB-2020/Block-Diagram/logicmux.PNG)

**Connection of multiplexor and Arduino Mega through Arduino Nano**

![logicnano](https://github.com/gabyjazzmin/RoboCup_SoccerLight_2020/blob/master/PCB-2020/Block-Diagram/logicnano.PNG)

**General Schematic**

![Schematic_Placa Arduinos_Sheet_1 copy_20200409214124](https://github.com/gabyjazzmin/RoboCup_SoccerLight_2020/blob/master/PCB-2020/Block-Diagram/Schematic_Placa%20Arduinos_Sheet_1%20copy_20200409214124.png)


## Power supply module
We use a battery with 12V and distribute in two parts of the robot, motors and the logic part. 
* For the motors, with 3 modules of L293 for each motor we regulate the voltage.
* For the logic part in our pcb, we use the regulator LM2596, with this distrubution we prevent short circuit and if this happened we only need to replace a new regulator and not all the components. 

### Schematic diagram

![powersupplymodule](https://github.com/gabyjazzmin/RoboCup_SoccerLight_2020/blob/master/PCB-2020/Block-Diagram/powersupplymodule.PNG)


### Electronic components

| Components | Units per robot |
| ------------- | ------------- |
| Regulator LM2596  | 1|
| L293| 9  |
| Circuit Base| 3 |
| Screw for PCB | 5 |


## Logic/programming module

All our components in the logic part use the power supply of the regulator LM2596, with this regulator we try to have the enough voltage for each component with 5V. 

As we said in the power supply module, to prevent short cuts in our pcb all the components for our logic part use this module.

We read datasheets for each component and through our nets in the pcb we try to have all connect, to avoid free cables.

## Schematic diagram
### _Logic Vision_

![logvision](https://github.com/gabyjazzmin/RoboCup_SoccerLight_2020/blob/master/PCB-2020/Block-Diagram/logvision.PNG)

### _Control of sensors by multiplexor_

![logicmux](https://github.com/gabyjazzmin/RoboCup_SoccerLight_2020/blob/master/PCB-2020/Block-Diagram/logicmux.PNG)

### Electronic components
| Components | Units per robot |
| ------------- | ------------- |
| Arduino Mega  | 1|
| Arduino Nano | 1  |
| Resistances (330, 10k) | 10,7|
| BNO055 | 1 |
|Switch | 1 |
| Male header | 80 (aprox) |
| Female header | 15 |
| VL53L0X | 1 |
| Multiplexor 16 to 1 | 1 |

## PCB Layout

![PCB_PcbFinal_20200410131733](https://github.com/gabyjazzmin/RoboCup_SoccerLight_2020/blob/master/PCB-2020/PCB_PcbFinal_20200410131733.png)

## Finished PCB

### _Top Layer_

![PCB_PcbFinal_20200410131733](https://github.com/gabyjazzmin/RoboCup_SoccerLight_2020/blob/master/PCB-2020/PCB_PcbFinal_20200410131733.png)

### _Bottom Layer_

![PCB_PcbFinal_20200410162025](https://github.com/gabyjazzmin/RoboCup_SoccerLight_2020/blob/master/PCB-2020/PCB_PcbFinal_20200410162025.png)

## Additional modifications and improvements
We find in the physical pcb that one net had been overlapping so, we cut this net for prevent more electrical short in our PCB.

After the regional also we see that our sensors read better with ultrabrightness leds.

Almost at the end of designing the schematic i found the tool "Net Port", with this tool you can have a better and clean project, so i recommended for the beginners to connect your components and not via labels 👍 

## References/Support links
I watched this video and learn a lot of the tools that EasyEda have and how we can designed a pcb with two layers.
https://www.youtube.com/watch?v=9O3whTuOtLE&t=918s