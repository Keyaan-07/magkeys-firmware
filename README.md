# Magkeys Firmware

[Magkeys](https://github.com/Ahad732/Magkeys) is a custom 2-part magnetically attached keyboard that uses a raspberry pi pico W on the main part which attaches to a magnetically connector via a 4-pin UART connection, which has an RP2040 for managing the numpad. 

The firmware is pretty simple. It uses KMK to manage the keys matrix. The same code applies to both the right and the left half. 

## Upload guide
- clone the repo or download and extract it. 
- download the repo for flashing circuitpython [here](https://circuitpython.org/downloads). select raspberry pi pico w and flash the .uf2
- Hold the BOOTSEL button and drag and drop the uf2 file to the RPI-RP2 drive just formed. 
- copy the [/kmk/kmk](/kmk/kmk/) folder into the drive, which is now labelled CIRCUITPY. Copy the main.py file too and label it as code.py!
- repeat the same for the second half. 