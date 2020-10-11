# Getting EMIT ready for firmware development

The processing power of the EMIT development board, is provided by a low-cost, 30-Pin ESP32 DEVKITv1 module that includes the popular Espressif ESP32-WROOM-32 wireless IoT module with integrated dual-mode Wi-Fi and Bluetooth antenna.

Firmware for the ESP32 can be developed in MicroPython or C++. This guide is focused on developing firmware for EMIT using ***MicroPython***.

When working with MicroPython on the ESP32 we only really have two IDEs to choose from: 
- Thonny
- uPyCraft 

The Thonny IDE is available for Windows, Mac & Linux so is easily accessible to everyone, it is also the only IDE being actively developed; so for this development guide, we'll be using Thonny.

## Step 1: Download and install the Thonny IDE

The first thing you'll need to do is download and install the Thonny IDE from the Thonny website: [https://thonny.org/](https://thonny.org/)

Thonny provide detailed installation guides for each operating system; just choose and follow the guide that matches your operating system:
- [Windows](https://github.com/thonny/thonny/wiki/Windows)
- [Mac](https://github.com/thonny/thonny/wiki/MacOSX)
- [Linux](https://github.com/thonny/thonny/wiki/Linux)


## Step 2: Download MicroPython for the ESP32

Next we need to download MicroPython for the ESP32 from the MicroPython download directory: [https://MicroPython.org/download/esp32](https://micropython.org/download/esp32)

There are multiple versions of MicroPython available, for this guide, we recommend using the latest 'Stable' version of ESP-IDF v3.x. (the non-SPIRAM version).

![micropython version](https://controlbits.com/images/micropython-version.png)



## Step 3: Flash MicroPython onto EMIT's ESP32

OK, now you've downloaded MicroPython, lets flash it onto EMIT's ESP32. Thanksfully, Thonny makes this easy!

Carefully plug the ESP32-DEVKITv1 module into the EMIT PCB, ensuring that all of the DEVKITV1 modules pins align to the socket strips in EMIT. The USB connector should be at the bottom edge of the EMIT board as shown below:

![ESP32-DEVKITV1-EMIT](https://controlbits.com/images/emit-v1_2-cropped-small.png)


All you need to do is connect a USB cable between the ESP32-DEVKITv1 module and your PC/Laptop.

Open the Thonny IDE and select 'Tools' -> 'Options' for the main menu. This will display the options dialog box:


![Thonny options dialogue](https://controlbits.com/images/thonny-options.png)


In the options dialog, select the 'MicroPython (ESP32)' ***interpreter*** in the first drop-down.

Then select the ***Port*** that is connected to your ESP32-DEVKITV1 module's USB connector from the second drop-down. **Note: The DEVKITV1 has an onboard CP2102 USB to UART converter which should make it easier to identify the correct port from the drop-down.**

Finally, click the 'Open the dialog for installing .... ' button, to show the next dialog box.


![Thonny options dialog](https://controlbits.com/images/thonny-install-firmware-dialog.png)

Ensure that the correct ***Port*** is shown in the first drop-down. Then, click the ***Firmware*** 'Browse' button and select the MicroPython Firmware you downloaded in Step 2 (above).

Make sure the 'Erase flash before installing' checkbox has been checked.

To start the MicroPython upload to the ESP32, carry out the following sequence:
1) Press and **HOLD** the BOOT button on the ESP32-DEVKITV1 module 
2) Click the Install button on the Thonny Install dialog box
3) Release the BOOT button

A new 'Installing firmware' dialog box should appear. This dialog will let you know the progress of the installtion process; starting with erasing the flash, installing the firmware and resetting the device.


![Thonny install complete](https://controlbits.com/images/thonny-install-done.png)



Eventually, the Installing firmware dialog box will confirm that installation has been completed ... Success!!! 

Click 'OK' to close the dialog, then click 'Close' on the Install ESP32 with esptool dialog. Finally, close the Thony Options by clicking 'OK'. 

Then click the STOP button on Thonny to STOP and RESTART Thonny's backend. If everything worked successfull, the ESP32 module should respond with a brief message in the Shell window:

![Thonny install success message](https://controlbits.com/images/thonny-install-success.png)

This brief message confirms the version of MicroPython that is now running on EMIT's ESP32.


## Step 4: Let's check everything is working

**A brief word about structuring our MicroPython code:**

OK, so we are just about ready to start programming EMIT but before we write and upload our first code, it's worth having a brief discussion about structuring our MicroPython code.

When the ESP32 boots up and executes MicroPython, it runs through a sequence of two files:

- First, the ESP32 runs a file called 'boot.py'
- Then, it runs a second file called 'main.py'

 


Here's some test code to get us started:

***boot.py***

````python
# general board setup
import machine, time

# configure GPIO pins
RedLED = machine.Pin(16, machine.Pin.OUT)
RedLED.value(0)
````


***main.py***

````python
# this is the main program loop
while True:

  time.sleep(1)     # wait 1 seconds 
    
  RedLED.value(1)   # turn RedLED ON
  print("LED ON")
  
  time.sleep(1)     # wait 1 seconds
  
  RedLED.value(0)   # turn RedLED OFF
  print("LED OFF")
````
