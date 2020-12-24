## Step 1 (Optional): Customize the button mapping and deadzone

If you build the firmware directly from the repository, you will get:

* The default deadzone, which is OK for most Playstation controllers.
* The default button mapping, which is OK for most games.

If you want to change them, use the Ruby tools available in the "tools" folder. They will generate assembly files that need to be copied over the original ones before building the firmware.

## Step 2: Build the firmware

If you want to build the firmware from the source, the easiest way is using MPLAB (available for free).

Open the project, right click on main.asm and click "Assemble". Right click in the project and click "Make". Then you can create the .hex file using File -> Export.

Now sure if it this will work straightforward on MPLAB X.

## Step 3: Flash the firmware

There are some options to flash your PIC16F688 microcontroller:
* (recommended) 3rd party USB programmers. I use a DIY-K150 which I paid US$10 on eBay.
* Official programmers, the safest and most expensive option.
* 3rd party RS-232 programmers. You will need an old computer with a serial port to use that (RS-232->USB converter will most likely not work).

## Step 4: Build the hardware

You can build the adaptor using the following schematic:

![](https://raw.githubusercontent.com/wiki/aefermiano/psxton64adapter/scheme.png)

The components indicated in the diagram are the following:

* PIC16F688.
* C1, C2 = 33pF. You don't need much precision for these capacitors, so you can use other values around this. What really define these values is the crystal you are using.
* OSC = HC49S. Other 20mhz quartz crystal models should work too. Please notice N64 protocol is assyncronous, so adaptor relies on the clock precision to work. Internal clock is not fast enough!
* LED1, LED2 = 20mA LEDs, any color you want.
* R1, R2 = 150ohm. If you're not using 20mA LEDs, you can calculate the resistors considering a 3.3V voltage.
* 3 PINs connector = N64 port connector looking at the connector in the controller (male), not the connector of the console. You can get a connector three ways:
     * (recommended) Buy an N64 controller extension cord and cut off the female side.
     * Get a damaged N64 controller you won't use anymore and cut out the cord to use it.
     * Use the trick shown in [this site](https://web.archive.org/web/20180819150442/http://cnt.at-ninja.jp/n64_dpp/N64%20controller.htm) - cut the controller cord in half and put an intermediary connector. This way you will be able to use the cord in the adaptor and in the original controller. I don't like to mutilate working controllers, but it's your choice.
* 9 PINs connector = Playstation port looking at the connector in the controller (male), not the connector of the console. You have the same options above to get a connector, except that this time you are interested in the female side.

LED1 + R1 indicates when the adaptor is connected and the console is turned on. You don't need it in the circuit to make it work, but I recommend keeping it.

LED2 + R2 is used for button mapping preset indication. Not necessary, but useful if you keep it.

Here is a picture of a (poorly) assembled adaptor:

![](https://raw.githubusercontent.com/wiki/aefermiano/psxton64adapter/circuit.jpg)