# M5Stack Atom Polaroid Sx70R remote control

Turns an [M5Stack Atom Matrix](https://shop.m5stack.com/products/atom-matrix-esp32-dev-kit-v1-1) into a remote control for an Polaroid SX70 camera controlled by an [SX70R](https://sx70r.com/) board.

## Installation
Find MicroPyhon [here](https://micropython.org/download/M5STACK_ATOM/). You can use the online tool [here](https://esptool.spacehuhn.com/) to install it. Remember to install the image at 0X1000. 

 Once you have installed MicroPython you can use the [Thonny](https://thonny.org/) tool to copy all the code in this repository onto the Atom. 

You can deploy this code to other ESP32 MicroPython devices and it works. It also works on the Raspberry Pi PICO.

## Usage

When the Atom starts up it will look for an Sx70 to control. The lights on the Atom will be red until a device has been found, when they will turn green. Press the button on the Atom to trigger the shutter on the camera. 

Note that this system will not work if you use the [Atomic Battery Base](https://shop.m5stack.com/products/atomic-battery-base-200mah) to power your Atom. This is because the battery in the base gets in the way of the Bluetooth antenna in the Atom. However, it works well with the [Atom Tailbat](https://shop.m5stack.com/products/atom-tailbat?variant=32169047064666)


Enjoy.

Rob Miles
[www.robmiles.com](https://www.robmiles.com/)