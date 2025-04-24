# hardware used
* "Adafruit SHARP Memory Display Breakout - 2.7" 400x240 Monochrome"
* "Raspberry pi pico w".
* sd card micro sd 8 GB
* microSD breakout
* breadboard
# hardware setup
To connect your raspberry you can use any pin wich work but in the code there is already a setup that you can follow.

# software used
* CircuitPython 9.2.3
* mu editor 1.2.0

## libraries
* adafruit_display_text
* adafruit_display_shapes
* adafruit_bitmap_font
* adafruit_sdcard
* adafruit_framebuf
* adafruit_sharpmemorydisplay
* adafruit_st7789
# the code structure
* The file **CODE** is launch in first. in this file you can find the setup of the screen. The font and a line to launch another function in another file.
* The file **HOME** is used to connect in the keycube. It start by display some basic text like "enter your name" and it allow the user to type his name. 
* You can also display some previous names wich were already register in a text file called users. Then when the user press enter it display another text with his name.
* The file **LOGIN** is used to register or recover the name of the user. 
* The file **CONSTANTS** take all the constants that will be used in the project.
* The file **EXIMG** show you how to easily display an image on screen. 
* The file **EXFONT** show you how to easily change the font.
# ressources
* [libraries](https://circuitpython.org/libraries) 
* [circuitpython for pico 2](https://circuitpython.org/board/raspberry_pi_pico2_w/)
* [download mu editor](https://codewith.mu/)
* [buy the screen](https://www.adafruit.com/product/4694)
* [doc pico](https://www.raspberrypi.com/products/raspberry-pi-pico/)
* [buy the microSD breakout](https://www.adafruit.com/product/4682)
# next step
login by using card sd
improve the menu