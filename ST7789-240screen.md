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

The code.py file contains a code example allowing to display a background on the screen with a text, changing colors every few seconds. We use various librairies that can be found on the [circuitpython library bundle](https://circuitpython.org/libraries), and the .uf2 file to implement circuitpython can also be found on the [circuit python website](https://circuitpython.org/board/raspberry_pi_pico2_w/), specific for this Pico 2 W. 

Here is the final version of the example code, when pressing a button, a new background color is added to the list and displayed with the others. Green for button 1 and purple for button 2.
```python
import board
import busio
import displayio
import digitalio
import terminalio
import time
from adafruit_display_text import label
from fourwire import FourWire

from adafruit_st7789 import ST7789

# Release any resources currently in use for the displays
displayio.release_displays()

# Initialisation SPI
spi = busio.SPI(clock=board.GP18, MOSI=board.GP19)

# Utilisation de board.Pin au lieu de DigitalInOut
tft_cs = board.GP27  # Pin pour le chip select
tft_dc = board.GP21  # Pin pour le Data/Command

# Connexion SPI avec l'écran
display_bus = FourWire(spi, command=tft_dc, chip_select=tft_cs, reset=board.GP20)

# Initialisation de l'écran ST7789
display = ST7789(display_bus, width=320, height=240, rotation=90)

# Créer le groupe pour l'affichage
splash = displayio.Group()
display.root_group = splash

# Fond bleu sombre
color_bitmap = displayio.Bitmap(320, 240, 1)
color_palette = displayio.Palette(1)
color_palette[0] = 0x06024b  # Bleu sombre

bg_sprite = displayio.TileGrid(color_bitmap, pixel_shader=color_palette, x=0, y=0)
splash.append(bg_sprite)

# Dessiner un rectangle intérieur bleu
inner_bitmap = displayio.Bitmap(280, 200, 1)
inner_palette = displayio.Palette(1)
inner_palette[0] = 0x0B029C  # Bleu
inner_sprite = displayio.TileGrid(inner_bitmap, pixel_shader=inner_palette, x=20, y=20)
splash.append(inner_sprite)

# Ajouter du texte jaune
text_group = displayio.Group(scale=3, x=57, y=120)
text = "-Keycube-"
text_area = label.Label(terminalio.FONT, text=text, color=0xFFFFFF)
text_group.append(text_area)  # Sous-groupe pour le texte et l'échelle
splash.append(text_group)

# Configuration des boutons
button1 = digitalio.DigitalInOut(board.GP15)
button1.direction = digitalio.Direction.INPUT
button1.pull = digitalio.Pull.UP  # Bouton en pull-up

button2 = digitalio.DigitalInOut(board.GP14)
button2.direction = digitalio.Direction.INPUT
button2.pull = digitalio.Pull.UP  # Bouton en pull-up

# Boucle pour faire clignoter toutes les 3 secondes
while True:
    # 1. Changer les couleurs (fond et rectangle en rouge, texte en noir)
    color_palette[0] = 0x410000  # Fond rouge foncé
    inner_palette[0] = 0x8B0000  # Rectangle rouge foncé
    text_area.color = 0x000000    # Texte en noir
    display.refresh()
    time.sleep(3)
    
    # 2. Revenir aux couleurs d'origine (fond bleu, rectangle bleu, texte jaune)
    color_palette[0] = 0x06024b  # Bleu sombre
    inner_palette[0] = 0x0B029C  # Bleu
    text_area.color = 0xFFFFFF   # Texte jaune
    display.refresh()
    time.sleep(3)
    
    if button2.value:  # Appui sur bouton 2 et mode vert
        color_palette[0] = 0x01370a  # Vert sombre
        inner_palette[0] = 0x00da25  # Vert
        text_area.color = 0x000000   # Texte noir
        
        time.sleep(3)  # Débounce
        
    if button1.value:  # Appui sur bouton 2 et mode vert
        color_palette[0] = 0x62006a  # Violet sombre
        inner_palette[0] = 0xd700e8  # Violet
        text_area.color = 0xFFFFFF   # Texte jaune
        
        time.sleep(3)  # Débounce
```

## Resources
* TODO: add links to everything related to this project

## Next step : Doom

The next step is to implement the [Doom.wad game into the Pico 2 W](https://github.com/kilograham/rp2040-doom), and it also could be to create a few games with our two buttons, despite the fact that some limitations can make it hard to creat even simple games.