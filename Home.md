# Motivation
Find it so weird to recharge almost every day a dedicated battery for the rear light of my cargo e-bike while a there is a huge battery onboard available on this bike to power the motor!
Power leds (eg 1W) became so cheap and come with optics, it is perfect for any project needing efficient light system.
 
# Objective
The goal is to realize a e-bike front/rear led lamp with following constraints:
1- powered from dedicated 6v/2A power from the motor’s controller (Brose motor). No power bank or other battery than the e-bike battery!
2- Visibility / Efficiency as much as possible
3- As far as possible, a gentle design for led housing, well integrated to the bike frame (Douze Cycle cargo bike)
 
# Details
## Main design choices
Use of Luxeon Rebel Led (front light: 2 neutral white. Rear light: 2 red)
Led driver based on MOSFET and BJT transistor : cheap, versatile  
Led housing made of copper tube ½ (fits perfectly for Luxeon leds)
 
# Circuit design
See <instructables post>
Versatile : could work with input voltage up to 60v. Low drop out voltage between input and output: can drive two led in series from 6 volt input.