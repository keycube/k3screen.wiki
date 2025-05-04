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
this version was working but we couldn't use the library "adafruit_display_text". You will understand that this library is really usefull and that's why we change that. Then launch the file that you want to use there is already few example of file that you could use. launche it by using the main function of your other file like that:
```python
home.run_welcomeScreen(display)
```
We always give the display in parameters because it is initialize in the file code. If you want you can initialize it in the file constant and the don't use the display in parameters but just in constant.
Then the most important function is the welcome screen in the file **home**. This file let the user choose his name and then choose what he want to do with the keycube.
```python
def run_welcomeScreen(display):
    image = displayio.OnDiskBitmap("dog.bmp")
    tile_grid = displayio.TileGrid(image, pixel_shader=getattr(image, 'pixel_shader', displayio.ColorConverter()))
    groupIMG = displayio.Group()  # create to group for the display
    groupTXT = displayio.Group()
    display.root_group = groupIMG
    groupIMG.append(tile_grid)
    text_name = label.Label(FONT, text="Veuillez entrer votre nom:", color=0xFFFFFF, x=125, y=50)
    groupTXT.append(text_name)
    display.refresh()
    loadNames(display, groupTXT)
    display.root_group = groupTXT
    name = writeName(display, groupTXT)
    #erase all the screen
    while len(groupTXT) > 0:
        groupTXT.pop()
    text_welcome = label.Label(FONT, text=f"Bienvenue: {name}", color=0xFFFFFF, x=125, y=75)
    groupTXT.append(text_welcome)
    display.refresh()
    time.sleep(2)
    main_screen.run_mainScreen(display)
    #login.save_user(name)
```
The more important function are : 
* `displayio.Group()`  it create a group wich is something that you can display.
* `display.root_group` the root group is the group that will be display on the screen.
* `groupIMG.append(tile_grid)` it add something in the group.
* `display.refresh()` it refresh the screen.
* `groupTXT.pop()`it erase an the last element.
* `label.Label(FONT, text="Veuillez entrer votre nom:", color=0xFFFFFF, x=125, y=50)` is used to write a text.
In this file we create two groups: one for the image and one for the text. It begins by displaying the image in the `groupIMG`. Then we start to create the welcome screen in the `groupTXT`. This screen takes some time to load because we read names from a `.txt` file. To get the names, we use the function `loadNames()`.
```python
#display precedents name
def loadNames(display,group):
    noms_precedents = login.load_users()
    y_position = 100
    if noms_precedents:
        text_lastNames = label.Label(FONT, text="Noms precedents:", color=0xFFFFFF, x=125, y=y_position)
        group.append(text_lastNames)
        y_position += 20
        for nom in noms_precedents[-3:]:  # display the three last names
            text_name = label.Label(FONT, text=nom, color=0xFFFFFF, x=140, y=y_position)
            group.append(text_name)
            y_position += 15
```
To begin it called the function `load_users()` in the file **login**.
```python
def load_users():
    with open("users.txt", "r") as file:
        return [line.strip() for line in file.readlines()]
    return []
```
this function run through a document and for each line it had a string in a list. So we have the list of all the name register in this doc. then we just loop through the last three elements to write them. This function take some time and that's why we need an image to wait that all the names are load. Now we have some last name, and a text to ask his name to the user. In the futur we can had a possibility to choose one of the last name. But for the moment the user can write his name. For that we use the function `writeName()`
```python
def writeName(display, group):
    input_text = ""
    max_length = 10  # max character allow
    while True:
        # input
        try:
            input_char = sys.stdin.read(1)

            if input_char in ['\r', '\n']:  # enter to stop
                break
            elif input_char == '\b':  #  backspace
                if len(input_text) > 0:
                    group.pop()
                input_text = input_text[:-1]
            elif input_char == '\x03':  # Ctrl+C to stop
                break
            elif len(input_text) >= max_length: # verify the limit
                break
            else:
                #add a character
                input_text+= input_char
                #display the text
                print(f"Texte entré : {input_text}")
                text_entree = label.Label(FONT, text=input_text, color=0xFFFFFF, x=160, y=80)
                group.append(text_entree)
            display.refresh()

            time.sleep(0.1)

        except KeyboardInterrupt:
            break
    return input_text
```
This function use the inputs on the keybord to write them on the screen. It is a loop that is break if you press enter, or CTRL+C or you reach the limit character number wich is 10 for the moment.  `sys.stdin.read(1)` this line read the entry on the keyboard. then we verify if it is a special character like enter, CTRL+C or backspace. If it is backspace we erase the last character, else we just had the character. At the end this loop return the name. after this we go to the file **main_screen**.  
Now we are on the main screen of the keycube. Here we can choose what we want to do. In the futur we could add some parameters and a better way to display the choices. To create a good menu I decide to draw some square and we choose one to launch another file. 
```python
def create_cube(x, y, text, border):
    cube = displayio.Group()
    rect = Rect(x=x, y=y, width=50, height=50, outline=0xFFFFFF, stroke=border)
    text_label = label.Label(terminalio.FONT, text=text, color=0xFFFFFF, x=x+10, y=y+20)
    cube.append(rect)
    cube.append(text_label)
    return cube
```
This function is used to draw the cubes. You can choose the place where it is draw, the text in the cube and the border thickness. It return the cube. 
```python
def run_mainScreen(display):
    # Initialisation de l'affichage
    group = displayio.Group()
    # Création des cubes
    cubes = [
        create_cube(30, 60, "testImg", 1),
        create_cube(110, 60, "TestFont", 1),
        create_cube(190, 60, "cube3", 1)
    ]

    for cube in cubes:
        group.append(cube)

    display.root_group = group
    file_to_launch = choose_cube(display, group,cubes)
    if file_to_launch % len(cubes) == 0:
        ExImg.run_imgTest(display)
    if file_to_launch % len(cubes) == 1:
        ExFont.testFont(display)
```
We create the cube in a list and then we had them in the root_group. Then we call the function `choose_cube(display, group,cubes)`.
```python
def choose_cube(display, group,cubes):
    selected_index = 0
    cubes[selected_index][0].fill = 0xFFFFFF  # Le premier cube a un contour épais
    while True:
        # input
        try:
            input_char = sys.stdin.read(1)

            if input_char in ['\r', '\n']:  # enter to stop
                break
            elif input_char == '\x03':  # Ctrl+C to stop
                break
            if input_char == '\x1b':  # Début d'une séquence d'échappement (flèche)
                next_chars = sys.stdin.read(2)  # Lire les 2 caractères suivants
                if next_chars == '[C':
                    print("droite")
                    cubes[selected_index][0].fill = 0x000000  # Le premier cube a un contour épais
                    selected_index = (selected_index + 1) % len(cubes)
                    cubes[selected_index][0].fill = 0xFFFFFF  # Le premier cube a un contour épais

                elif next_chars == '[D':
                    print("gauche")
                    cubes[selected_index][0].fill = 0x000000  # Le premier cube a un contour épais
                    selected_index = (selected_index - 1) % len(cubes)
                    cubes[selected_index][0].fill = 0xFFFFFF  # Le premier cube a un contour épais
            display.refresh()

            time.sleep(0.1)

        except KeyboardInterrupt:
            break
    return selected_index
```
The aim of this function is to choose a cube. To that we read the inputs and we verify if it is the left arrow or right arrow. To know wich cube is selected we change the border thickness. Each cube have an index so When you press enter it stop the loop and it return the index. then it launch a file depends on the index. 
The files that you can launch are the exemples. They are a simple way to show you some important things like change fonts or display an image.
# ressources
* [libraries](https://circuitpython.org/libraries) 
* [circuitpython for pico 2](https://circuitpython.org/board/raspberry_pi_pico2_w/)
* [download mu editor](https://codewith.mu/)
* [buy the screen](https://www.adafruit.com/product/4694)
* [doc pico](https://www.raspberrypi.com/products/raspberry-pi-pico/)
* [buy the microSD breakout](https://www.adafruit.com/product/4682)
* [Tutorial on adafruit](https://learn.adafruit.com/adafruit-sharp-memory-display-breakout/circuitpython-displayio-usage)
# next step

* login by using card sd
* improve the menu
* a way to change parameter like luminosity, contrast, key bindings