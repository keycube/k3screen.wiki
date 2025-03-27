# Introduction

## The project
This project aims to implement a screen to the keycube in order to run a game, basic software and menus.

One part is dedictaed to implement the basic menus with a specific flowchart, while the other focuses on adding games.
   
## Hardware used
In order to complete this project, we choosed to use a Raspberry Pico 2 W paired with a Pico Breadboard.

![IMG_20250326_222747](https://github.com/user-attachments/assets/a98b6357-4568-46f8-a5cf-3f820e2b4619)



We then chosed an Adafruit 2.0" 320x240 Color IPS TFT Display - ST7789. We chosed this screen because it is featured in a Doom WAD project that we will try to implement later on.

![IMG_20250326_222701](https://github.com/user-attachments/assets/086c43ca-d713-43a7-a98e-5574fecb9cc9)


We also had to used  10 male/female jumper cables and a usb to micro usb cable to connect everything together

![IMG_20250326_222641](https://github.com/user-attachments/assets/b7aef6a8-fda2-4461-a40d-8f207f753b65)


## Hardware setup

First, we have to make sure that the Pico 2 W is well plugged in to the Breadboard. Then, we need to plug the screen to the "e" row of pins, facing up. It should look like something like that : 

![IMG20250326184729](https://github.com/user-attachments/assets/2f0713c6-cede-4bc8-92d6-f98416962a71)

Then, to connect the wires, from the screen to the Pico : 
VIN to VBUS
GND to GND 
SCK to GP18
MOSI to GP19
CS to GP27 
RST to GP20
D/C to GP21
BL to GP22

We are also gonna use two buttons on the Breadboard, connecting them to the pins GP14 and GP15.

That is the setup we used, but we can also relate to this following image for documentation : 

![image](https://github.com/user-attachments/assets/9249958c-3385-483b-bb72-783b10ef8514)


The finished Breadboard should look like that : 

![IMG_20250326_230304](https://github.com/user-attachments/assets/0588eb39-f441-43a6-a889-4565a46e6037)


We can now plug it in to a computer using the micro usb to usb cable : 

![IMG_20250326_222718](https://github.com/user-attachments/assets/9e98d7f6-f240-4b92-b144-72c5667b11a2)




## Software used
To implement code, we used the langage Micropython that will allow everyone, including beginners in coding, to add code to the project and to understand how the code works. We used the IDE Mu Editor which is free and easy to use. 

The code.py file contains a code example allowing to display a background on the screen with a text, changing colors every few seconds. We use various librairies that can be found on the [circuit python website](https://circuitpython.org/board/raspberry_pi_pico2_w/), specific for this Pico 2 W.