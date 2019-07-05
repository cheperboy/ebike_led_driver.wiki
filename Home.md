![](https://github.com/cheperboy/ebike_led_driver/blob/master/pictures/top.jpg)

# Motivation
Find it so weird to recharge almost every day a dedicated battery for the rear light of my cargo e-bike while a there is a huge battery onboard available on this bike to power the motor!

Power leds (1W) became so cheap and come with optics, it is perfect for any project needing efficient light system.
 
# Objective
The goal of this project is to realize a e-bike front/rear led lamp with following constraints:
1. Powered from dedicated 6v/2A power from the motor’s controller (Brose motor). No power bank or other battery than the e-bike battery!
2. Visibility / Efficiency as much as possible
3. As far as possible, a gentle design for led housing, well integrated to the bike frame (Douze Cycle cargo bike)
 
# Main design choices
* Use of Cree XP-E2 Led (front light: neutral white. Rear light: red)
* Led driver based on MOSFET and BJT transistor : cheap, versatile  
* Led housing made of 3/4" copper pipe (fits perfectly for XP-E2 leds)
 
# Circuit design
See [constant current instructable](https://www.instructables.com/id/Power-LED-s---simplest-light-with-constant-current/)
![](https://github.com/cheperboy/ebike_led_driver/blob/master/hardware/led-driver-design.png)
Versatile : could work with input voltage up to 60v. Low drop out voltage between input and output: can drive two led in series from 6 volt input.
[![CircuitLab Schematic 5kv7tv7hzxj4](https://www.circuitlab.com/circuit/5kv7tv7hzxj4/screenshot/540x405/)](https://www.circuitlab.com/circuit/5kv7tv7hzxj4/led-driver-design/)
