# Accident-Prevention-at-Turns-Using-IR-Rays
Accidents often occur at blind turns where drivers cannot see approaching vehicles from the opposite side. This project uses IR sensors, LEDs, and a buzzer to alert vehicles approaching from both directions, reducing the chances of collision.
Accident Prevention at Turns Using IR Rays is a traffic safety project designed to reduce accidents at blind road turns. The system uses Infrared (IR) sensors to detect vehicles approaching from either side of a turn. When a vehicle is detected on one side, a buzzer and LED warning system on the opposite side is activated to alert the approaching driver. By providing both visual (LEDs) and audible (buzzer) warnings, the system ensures that drivers are made aware of oncoming vehicles in real-time, thereby preventing potential collisions.

✨ Features
Detects vehicles at both sides of a blind turn using IR sensors
Activates LED warning lights on the opposite side
Buzzer alarm for sound-based warning
Works in real-time with an Arduino microcontroller

🔧 Components Used
Arduino UNO (or any microcontroller)
IR sensors × 2
Buzzer × 1
LEDs × 2
Resistors
Jumper wires & breadboard

⚙️ Circuit Working
IR sensor A detects a vehicle → LED + buzzer on Side B activate.
IR sensor B detects a vehicle → LED + buzzer on Side A activate.
If both sides detect vehicles → both warnings are triggered.
