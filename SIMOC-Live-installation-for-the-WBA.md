This page describes how to install SIMOC Live on the sensor array that you should have already received as a habitat participating in the [WBA](https://www.worldsbiggestanalog.com/).

The installation should take less than half an hour (depending on your Internet speed and how fast your SD card and reader are).

## Preparation

Before you start:
* Determine if you have a **Raspberry Pi Zero 2** or **Raspberry Pi Zero**:
  * Most of you should have a **Raspberry Pi Zero 2**. The [Raspberry Pi Zero 2](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/) has a black square SiP and a silver WiFi module, whereas the [Raspberry Pi Zero](https://www.raspberrypi.com/products/raspberry-pi-zero-w/) only has a black square SiP.  The model name is also written at the bottom.
* Download the ISO image:
  * Download the [WBA 64 bit ISO image](https://drive.google.com/file/d/10HS0Tiw9b9NvDVLdqL3034lusG4vXY5S/view?usp=drive_link) if you have a **Raspberry Pi Zero 2**, or
  * Download the [WBA 32 bit ISO image](https://drive.google.com/file/d/1hG2dCuhzXL7HEVFcIZSc3hy7GtbPJyVd/view?usp=drive_link) if you have a  **Raspberry Pi Zero**
* Download the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) and install it

## Image selection

After installing the **Raspberry Pi Imager**, open it and select:
* **Raspberry Pi Device**: `RASPBERRY PI ZERO 2 W` (or `RASPBERRY PI ZERO` if you have that)
* **Operating System**: select `Use custom` at the bottom of the list and then the image you downloaded (`wba.iso`)
* **Storage**: select the `SD card`
  * The SD card should have at least 16GB of storage to ensure proper installation and operation of SIMOC Live.

<img width="812" height="609" alt="Select the following options" src="https://github.com/user-attachments/assets/1876b28f-9003-45f9-8f72-1ccdedf570d8" />


## Customization

After clicking on the `NEXT` button, select `EDIT SETTINGS`.

<img width="812" height="609" alt="Click on EDIT SETTINGS" src="https://github.com/user-attachments/assets/bc9c39af-c5b1-49e5-8291-8270858addfc" />

In the **General** tab:
* Set hostname:
  * enter `habnameN` where `habname` should match the name of your habitat, be all lowercase without spaces or symbols, and end with a number (e.g. `sam1`, `lunares1`, `mdrs1`, etc.)
  * if you only have an array, use the number `1` (e.g. `sam1`), if you have multiple arrays use `1`, `2`, etc. (e.g. `sam1`, `sam2`, etc.)
* Set username and password:
  * the **username** must be `pi`
  * you can pick any **password**
* Configure wireless LAN:
  * enter the `SSID` and `Password` of the WiFi network in your hab
  * this will allow the sensor arrays to send data to our servers
* Set locale settings:
  * enter the `Time zone` that matches your location
  * enter `us` as keyboard layout

**Note:** write down the **hostname** and **password** you used.  You might need these later.

<img width="668" height="852" alt="Update the settings" src="https://github.com/user-attachments/assets/17d647ea-efab-4302-80d9-764133da66ce" />

In the **Services** tab:
* Check "Enable SSH"
* Select "Use password authentication"

<img width="668" height="586" alt="Enable password-based SSH authentication" src="https://github.com/user-attachments/assets/a06361c2-bc04-4050-9222-3a6655a4f6a3" />

**Note**: enabling SSH with password authentication will allow remote access to the sensor array.  If you leave the default password or if you pick a weak password, you risk exposing the sensor array and other machines in your network to attacks.  Pick a strong password in the "Set username and password", and write it down.  If needed, you might be asked to share it with the SIMOC team so that we can access the sensor array remotely to perform checks and maintenance.  If you would rather use the public-key authentication and/or if you have any security-related concerns about the configuration, contact the SIMOC team.


Click on `SAVE`, and then `YES`.

## Burning the image

When asked if you sure you want to continue, click on `YES`.  This will erase all the contents of the SD card and burn the image you selected (`wba.iso`).

<img width="812" height="609" alt="Click on YES" src="https://github.com/user-attachments/assets/29d5f6ca-3418-4651-b40f-41557d6ffb77" />

## SD Card installation

Once it's done, you can click on `CONTINUE` and then remove the SD card.

<img width="549" height="206" alt="Click on CONTINUE and remove the SD card" src="https://github.com/user-attachments/assets/11c81ccc-fa10-464a-9872-fb4754f86c69" />

Insert the SD Card in the Raspberry Pi Zero 2 and then power it on.  If you did everything correctly, it will start collecting data and transmitting them to mission control.

You can now send an email to the SIMOC team with the **hostname** you used so that we can let you know if we are receiving your data and enable your dashboard.

If you have any issues or questions you can contact the SIMOC team via email or ask on [the SIMOC Discord](https://discord.gg/WjjexqsGUB).

---

## Troubleshooting

### Pinging the array
* Check if you can ping the sensor array.  If you used e.g. `sam1` as hostname, try:
  ```
  ping sam1.local
  ```
* If the ping fails, you can try to find the IP of the sensor array from your router administration page and ping that -- sometimes it takes a bit before the hostname is recognized.
* If the sensor array doesn't show up in your router administration page, you might have entered the wrong SSID/password

### Accessing the local SIMOC Live dashboard
* If you can ping the sensor array, you can try to access the local dashboard by opening a browser on a PC connected to the same network and navigating to http://ip-of-the-array/ (use the IP that you saw when you pinged the sensor array).

### Connecting to the array
* If you can ping the array, you can try to SSH into it by doing:
  ```
  ssh pi@sam1.local
  ```
  or
  ```
  ssh pi@ip-of-the-array
  ```
* Once you are in, you can try the following command to see if there are any issues:
  ```
  sam services-info
  ```
* The command will report any issue and give you commands you can execute to inspect the logs.
