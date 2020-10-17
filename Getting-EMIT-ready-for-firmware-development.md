The processing power of the EMIT IoT development board, is provided by a low-cost, 30-Pin ESP32 DEVKITv1 module that includes the popular Espressif ESP32-WROOM-32 wireless IoT module with integrated dual-mode Wi-Fi and Bluetooth antenna.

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

OK, now you've downloaded MicroPython, let's flash it onto EMIT's ESP32. Thankfully, Thonny makes this easy!

Carefully plug the ESP32-DEVKITv1 module into the EMIT PCB, ensuring that all of the DEVKITv1 modules pins align to the socket strips in EMIT. The USB connector should be at the bottom edge of the EMIT board as shown below:

![ESP32-DEVKITV1-EMIT](https://controlbits.com/images/emit-v1_2-cropped-small.png)


Connect a USB cable between the ESP32-DEVKITv1 module and your PC/Laptop.

Open the Thonny IDE and select 'Tools' -> 'Options' from the main menu. This will display the options dialog box:


![Thonny options dialogue](https://controlbits.com/images/thonny-options.png)


In the options dialog, select the 'MicroPython (ESP32)' in the first ***interpreter*** drop-down.

Then select the ***Port*** that is connected to your ESP32-DEVKITv1 module's USB connector from the second drop-down. **Note: The DEVKITv1 has an onboard CP2102 USB to UART converter which should make it easier to identify the correct port from the drop-down.**

Finally, click the large 'Open the dialog for installing and upgrading MicroPython on your device' button, to show the next dialog box.


![Thonny options dialog](https://controlbits.com/images/thonny-install-firmware-dialog.png)

Ensure that the correct ***Port*** is shown in the first drop-down. Then, click the ***Firmware*** 'Browse' button and select the MicroPython Firmware you downloaded in Step 2 (above).

Make sure the 'Erase flash before installing' checkbox has been checked.

To start the MicroPython upload to the ESP32, carry out the following sequence:
1) Press and **HOLD** the BOOT button on the ESP32-DEVKITv1 module 
2) Click the Install button on the Thonny Install dialog box
3) Release the BOOT button

A new 'Installing firmware' dialog box should appear. This dialog will let you know the progress of the installtion process; starting with erasing the flash, installing the firmware and resetting the device.

Eventually, the Installing firmware dialog box will confirm that installation has been completed ... Success!!! 

![Thonny install complete](https://controlbits.com/images/thonny-install-done.png)





Click 'OK' to close the dialog, then click 'Close' on the Install ESP32 with esptool dialog. Finally, close the Thony Options by clicking 'OK'. 

Then click the STOP button on Thonny to STOP and RESTART Thonny's backend. If everything worked successfull, the ESP32 module should respond with a brief message in the Shell window:

![Thonny install success message](https://controlbits.com/images/thonny-install-success.png)

This message confirms the version of MicroPython that is now running on EMIT's ESP32.


## Step 4: Let's check everything is working

### A brief word about structuring our MicroPython code

OK, so we are just about ready to start programming EMIT but before we write and upload our first code, it's worth having a brief discussion about structuring our MicroPython code.

When the ESP32 boots up and executes MicroPython, it runs through a sequence of two files:

- First, the ESP32 runs a file called 'boot.py'
- Then, it runs a second file called 'main.py'

To help us structure our code efficiently, we'll use ***boot.py*** to:
- import the modules and packages we need
- set up variables and constants
- configure the hardware, and
- hold any hardware specific functions

This will then leave ***main.py*** for our main code base. Structuring our code in this way means the once EMIT has been set up correctly, you only need to work in the ***main.py*** file. In fact, if you prefer, you can download the example ***boot.py*** files from our GitHub repository leaving you free to jump into your main code development.

For the sake of this firmware development guide, we'll cover the development of the code needed in both files.

The last thing to share before we get started, is the official MicroPython document library, this will be an invaluable reference as you develop EMIT's firmware:
- General MicroPython information can be found at: [https://docs.micropython.org/en/latest/index.html](https://docs.micropython.org/en/latest/index.html)
- ESP32 Specific information can be found at: [https://docs.micropython.org/en/latest/esp32/quickref.html](https://docs.micropython.org/en/latest/esp32/quickref.html)

***OK, let's get started!***

### Writing our first code

So, finally we going to write some (very simple) test code to check that our IDE and EMIT is all set up and ready to go. In this first example, we're simply going to make the Red LED on EMIT flash and print the code "LED ON" and "LED OFF" to the shell in the Thonny IDE.

OK, so in Thonny, in the main editing window, currently called "untitled" copy and paste the ***boot.py*** code from below. We'll walk through and explain each line of code shortly, but for now let's just focus on getting that LED flashing! 

***boot.py***

````python
# general board setup
import machine, time

# configure GPIO pins
RedLED = machine.Pin(16, machine.Pin.OUT)
RedLED.value(0)
````

You should have something like this:

![EMIT example 1 boot.py unsaved](https://controlbits.com/images/tutorials/boot-unsaved.png)

Click the save button (the diskette icon) and you should be asked where you would like to save your code. 

![EMIT example 1 boot.py where to save](https://controlbits.com/images/tutorials/boot-where-to-save.png)

Click the "MicroPython Device" button and a new "Save to MicroPython device" dialog box will open.

![EMIT example 1 boot.py enter file name](https://controlbits.com/images/tutorials/boot-file-name.png)

Enter the file name, in this case 'boot.py' and click OK. A 'Saving' dialog box should briefly appear.

![EMIT example 1 boot.py saving dialog](https://controlbits.com/images/tutorials/boot-saving.png)

**HINT: sometimes your ESP32 might not be ready to receive your code and the progress box just sits there ... if that is the case, simply reboot the ESP32-DEVKITv1 module by pressing the tiny 'EN' button next to the USB connector.**

OK, that's ***boot.py*** uploaded, now repeat exactly the same steps for ***main.py*** ... 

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

Create a new file by clicking the 'new file' button (white page icon in the top, left-hand corner) and copy and past the main.py code (from above) into the new file window. 

![EMIT example 1 main.py unsaved](https://controlbits.com/images/tutorials/main-unsaved.png)

Click the save button (the diskette icon) and you should be asked where you would like to save your code. 

![EMIT example 1 main.py where to save](https://controlbits.com/images/tutorials/main-where-to-save.png)

Click the "MicroPython Device" button and a new "Save to MicroPython device" dialog box will open.

![EMIT example 1 main.py enter file name](https://controlbits.com/images/tutorials/main-file-name.png)

Enter the file name, in this case 'main.py' and click OK. 

**We're now ready to run our code for the first time!**

To do this, we need to reboot our ESP32 so that is will run through boot.py and main.py in the right sequence. To do this, simply press the tiny 'EN' button next to the USB connector.

Alternatively, if you prefer, you can do a soft-reboot through the IDE by ...

![EMIT Thonny soft reboot](https://controlbits.com/images/tutorials/thonny-soft-reboot.png)

The Red LED on your EMIT development board should now be flashing and the words "LED ON" and "LED OFF" appearing in the shell window as shown below ... congratulations you're now ready to develop firmware for EMIT!
 
![EMIT example 1 running](https://controlbits.com/images/tutorials/example1-working.png)