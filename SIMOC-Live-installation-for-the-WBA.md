This page describes how to install SIMOC Live on the sensor array that you should have already received as a habitat participating in the [WBA](https://www.worldsbiggestanalog.com/).

The installation should take less than half an hour (depending on your Internet speed and how fast your SD card and reader are).

## Preparation

Before you start:
* Download the [WBA ISO image](https://drive.google.com/file/d/10HS0Tiw9b9NvDVLdqL3034lusG4vXY5S/view?usp=sharing)
* Download the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) and install it

## Image selection

After installing the **Raspberry Pi Imager**, open it and select:
* **Raspberry Pi Device**: `RASPBERRY PI ZERO 2 W` (or `RASPBERRY PI ZERO` if you have that)
  * The [Raspberry Pi Zero 2](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/) has a black square SiP and a silver WiFi module, whereas the [Raspberry Pi Zero](https://www.raspberrypi.com/products/raspberry-pi-zero-w/) only has a black square SiP.  The model name is also written at the bottom.
* **Operating System**: select `Use custom` at the bottom of the list and then the image you downloaded (`wba.iso`)
* **Storage**: select the `SD card`
  * The SD card should have at least 16GB of storage to ensure proper installation and operation of SIMOC Live.

## Customization

After clicking on the `NEXT` button, select `EDIT SETTINGS`.

In the general tab enter:
* an hostname like `habnameN` (e.g. `sam1`):
  * the `habname` should match the name of your habitat, be all lowercase without spaces or symbols, and end with a number (e.g. `sam1`, `lunares1`, `mdrs1`, etc.)
  * if you only have an array, use the number `1` (e.g. `sam1`), if you have multiple arrays use `1`, `2`, etc. (e.g. `sam1`, `sam2`, etc.)
* the `SSID` and `Password` of the WiFi network in your hab
* the `Time zone` that matches your location

Click on `SAVE`, and then `YES`.

## Burning the image

When asked if you sure you want to continue, click on `YES`.  This will erase all the contents of the SD card and burn the image you selected (`wba.iso`).

## SD Card installation

Once it's done, you can click on `CONTINUE` and then remove the SD card.

Insert the SD Card in the Raspberry Pi Zero 2 and then power it on.  If you did everything correctly, it will start collecting data and transmitting them to mission control.