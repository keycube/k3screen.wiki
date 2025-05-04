# hardware used
* "Adafruit SHARP Memory Display Breakout - 2.7" 400x240 Monochrome"
* "Raspberry pi pico w".
* sd card micro sd 8 GB
* microSD breakout
* breadboard
# hardware setup
To connect your Raspberry, you can use any working pin, but the code already includes a setup that you can follow.  
The default setup is: GP10 for the clock, GP11 for MOSI (DI), and GP13 for CS. (You can modify these in the "code" file.)  
For the SD card: GP02 for the clock, GP03 for MOSI (DI), GP04 for MISO (DO), and GP05 for CS.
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
* The **CODE ** file is launched first. In this file, you can find the screen setup, the font configuration, and a line that launches another function from a different file.
* The **HOME ** file is used to connect to the Keycube. It starts by displaying some basic text like "Enter your name" and allows the user to type their name.
* It can also display previously registered names stored in a text file called users. When the user presses Enter, it displays another message with their name.
* The **LOGIN ** file is used to register a new user or retrieve an existing user's name.
* The **CONSTANTS ** file contains all the constants used throughout the project.
* The **EXIMG ** file shows you how to easily display an image on the screen.
* The **EXFONT ** file shows you how to easily change the font.
# How the code works
First of all, note that the code contains many comments that can help you understand how it works. However, in this section, I will explain some parts of the code in more detail. Let’s begin with the constants file. There are three constants: two to define the screen size and one to set the font. You can use the maximum size constants to display elements properly, even if the screen size changes. Next, the code file. There are many import statements because you need to import all the files you plan to use. After that, both devices are initialized.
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
# How the Code Works

First of all, note that the code contains many comments that can help you understand how it works. However, in this section, I will explain some parts of the code in more detail.

Let’s begin with the **constants** file. There are three constants: two to define the screen size and one to set the font. You can use the maximum size constants to display elements properly, even if the screen size changes.

Next, the **code** file. There are many import statements because you need to import all the files you plan to use. After that, both devices are initialized.

---
For now, the SD card doesn't work, so I will explain how the screen initialization works.
The line `displayio.release_displays()` is used to release any pins that might have been used in a previous operation on the Pico. This is important because if you don’t do this, the Pico might refuse to initialize the display, as it may think the pins are still in use.
Next, we create an SPI bus called `bus`, which is used to carry the data. Then we create a framebuffer that takes the `bus`, the CS pin, and the screen size. This framebuffer is used to store in RAM what you want to display.
Finally, we create a `display` object, which represents what will actually be shown on the screen.
This is the second version of the initialization process — originally, we used a different method.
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
This version was working, but we couldn't use some libraries.  
As you can understand, these libraries are very useful, which is why we decided to change the initialization method.
Then, launch the file that you want to use — there are already a few example files you can try.  
You can launch it by calling the `main` function of your chosen file, like this:
```python
home.run_welcomeScreen(display)
```
We always pass the display as a parameter because it is initialized in the **code** file.  
If you prefer, you can initialize it in the **constants** file and then avoid passing the display as a parameter, using it directly from the constant.
The most important function is the welcome screen in the **home** file. This file allows the user to choose their name and then decide what they want to do with the Keycube.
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
The most important functions are:
* `displayio.Group()`: It creates a group, which is something that you can display.
* `display.root_group`: The root group is the group that will be displayed on the screen.
* `groupIMG.append(tile_grid)`: It adds something to the group.
* `display.refresh()`: It refreshes the screen.
* `groupTXT.pop()`: It removes the last element.
* `label.Label(FONT, text="Veuillez entrer votre nom:", color=0xFFFFFF, x=125, y=50)`: It is used to display text.  
In this file, we create two groups: one for the image and one for the text. It begins by displaying the image in the `groupIMG`. Then, we start to create the welcome screen in the `groupTXT`. This screen takes some time to load because we read names from a `.txt` file. To get the names, we use the function `loadNames()`.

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
To begin, it calls the function `load_users()` in the **login** file.
```python
def load_users():
    with open("users.txt", "r") as file:
        return [line.strip() for line in file.readlines()]
    return []
```
This function goes through a document, and for each line, it adds a string to a list. So, we have a list of all the names registered in this document. Then, we loop through the last three elements to display them. 
This function takes some time, and that's why we need an image to wait while all the names are loading. Once the names are loaded, we display some of the last names, along with a prompt asking the user for their name. 
In the future, we can add an option to choose one of the last names. But for now, the user can write their name. To do this, we use the function `writeName()`.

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
This function uses keyboard inputs to write them on the screen. It runs in a loop, which is broken if you press Enter, CTRL+C, or if you reach the character limit (currently set to 10).
The line `sys.stdin.read(1)` reads a single input from the keyboard. Then, we check if it is a special character, like Enter, CTRL+C, or Backspace. If it's Backspace, we erase the last character; otherwise, we simply add the character. 
At the end of the loop, the function returns the name. After this, we move on to the **main_screen** file.
Now, we are on the main screen of the Keycube. Here, we can choose what we want to do. In the future, we could add some parameters and a better way to display the choices. To create a good menu, I decided to draw some squares, and we choose one to launch another file.

```python
def create_cube(x, y, text, border):
    cube = displayio.Group()
    rect = Rect(x=x, y=y, width=50, height=50, outline=0xFFFFFF, stroke=border)
    text_label = label.Label(terminalio.FONT, text=text, color=0xFFFFFF, x=x+10, y=y+20)
    cube.append(rect)
    cube.append(text_label)
    return cube
```
This function is used to draw the cubes. You can choose the position where it is drawn, the text inside the cube, and the border thickness. It returns the cube.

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
We create the cubes in a list and then add them to the `root_group`. After that, we call the function `choose_cube(display, group, cubes)`.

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
The aim of this function is to choose a cube. To do this, we read the inputs and check if the left or right arrow keys are pressed. To indicate which cube is selected, we change the border thickness. 
Each cube has an index, so when you press Enter, the loop stops and it returns the index. Then, it launches a file based on the selected index.
The files that can be launched are the examples. They are simple ways to show you some important features, such as changing fonts or displaying an image.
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