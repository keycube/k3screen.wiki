# hardware used
* "Adafruit SHARP Memory Display Breakout - 2.7" 400x240 Monochrome"
* "Raspberry pi pico w".
* sd card micro sd 8 GB
* microSD breakout
* breadboard
# hardware setup
To connect your raspberry you can use any pin wich work but in the code there is already a setup that you can follow.
The original setup is : GP10 for the clock, GP11 for the mosi (DI), GP13 for the cs. (you can modify them in the file "code").
And for the sd card : GP02 for the clock, GP03 for the mosi (DI), GP04 for the miso (DO), GP05 for the cs. 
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
# How the code works
First of all notice that in the code there is a lot of comments that you can use to understand how it works. But in this section I will explain deeper some point of the code. Let's begin by the file **constants**. There is three constants two to know the size of the screen and one to change the font. You can use the max size to dispay the element without problem if the size of the screen change. Then the file **code**. There is a lot of import because you need to import all the file that you will use. Then We initialize both devices. 

```python
#sd
spi = busio.SPI(clock=board.GP2, MOSI=board.GP3, MISO=board.GP4)
cs = digitalio.DigitalInOut(board.GP5)
sdcard = adafruit_sdcard.SDCard(spi, cs)
vfs = storage.VfsFat(sdcard)
storage.mount(vfs, "/sd")
#screen
displayio.release_displays()
bus = busio.SPI(clock=board.GP10, MOSI=board.GP11)
framebuffer = sharpdisplay.SharpMemoryFramebuffer(bus, board.GP13, 400, 240)
display = framebufferio.FramebufferDisplay(framebuffer, auto_refresh = True)
```
For the moment the sd card don't work so I will explain how the initialisation of the screen works. The line "displayio.release_displays()" is used to release the pin that could be used in another utilisation of the pico. It is important because if you don't do that the pico could refuse to initialize because he already use the pin in his memory. Then we create a SPI called bus that is use to carry the information. We create a framebuffer that take the bus, the pin cs and the size of the screen this will be used to stock in RAM what you want display. To finish we create display wich represent what will be display on the screen. This is the second version of initialisation because at the begining we used another way to do it : 
```python
import board
import busio
import digitalio
import displayio
import adafruit_sharpmemorydisplay
from adafruit_display_text import label
from adafruit_display_text import bitmap_label
import terminalio
import time

spi = busio.SPI(clock=board.GP10, MOSI=board.GP11)
cs = digitalio.DigitalInOut(board.GP13)
cs.direction = digitalio.Direction.OUTPUT
display = adafruit_sharpmemorydisplay.SharpMemoryDisplay(spi, cs, width=400, height=240, baudrate=2000000)
```
this version was working but we couldn't use the library "adafruit_display_text". You will understand that this library is really usefull and that's why we change that.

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