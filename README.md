Part 2, Question 1

During the flashing process, the program of choice is moved into the microcontroller's
persistant memory. If the program previously existed, the flashing process erases the old
program and writes the new one as machine-executable binary to its specific memory address 
in Flash memeory that is maintained by the controller's memory map.

When the project is built, one the files made is a .elf file under a "Binaries" directory.
From cleaning and building the project, I noticed some files that kept being removed and added
in this process were some .o and .d files in Debug/Startup, a .elf, .list and .map file in
the Debug folder, and some .cyclo, .o, .d, and .su versions of main, syscalls, and sysmem under
Debug/Src.
 
It is written to the Flash Memory of the MCU.

The IDE can communicate with the board thanks to an ST-LINK probe for programming and debugging.
It is able to connect via the USB cable.

The Serial Wire Debug tool is used to help the ST-LINK probe flash the compiled binary onto the
board.

Part 3
1. The User LEDs are User LED 1, 2, and 3 (green, blue, red). 
2. For LD1, the pin can either be PA5 or PC7, in this case it is PC7 since SB124 is on and 
SB123 is off on this board. LD2's pin is PB7 and LD3's pin is PB14.
3. These pins are configured as GPIO pins because their Mode/MODER bits can be configured
such that it can be set as an input pin or an output pin. Thus through code we can either
manually set a pin to high or low or read its state.
4. Since we need to maunally configure these pins to achieve the lighting functionality, they
should be configured as output pins. This will allow us to use software to drive them high
or low and control when to turn on or off the LED via the ODR register.


