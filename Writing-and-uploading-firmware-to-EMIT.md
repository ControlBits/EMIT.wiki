## Structuring our MicroPython code

OK, so we are just about ready to start programming EMIT but before we write and upload our first code, it's worth having a brief discussion about structuring our MicroPython code.

When the ESP32 starts up for the first time, or after a reset/power-cycle, it executes our MicroPython code in a very structured way:

- First, the ESP32 runs a file called **'boot.py'**
- Then, it runs a second file called **'main.py'**

To help us structure our code efficiently, we'll use ***boot.py*** to:
- import the modules and packages we need
- set up variables and constants
- configure the hardware, and
- hold any hardware specific functions

This will then leave ***main.py*** for our main application code. 

Structuring our code in this way means the once EMIT has been set up correctly, you only need to work with the ***main.py*** file. In fact, if you prefer, you can download the example ***boot.py*** files from our GitHub repository leaving you free to jump into your main code development.

For the sake of this firmware development guide, we'll cover the development of the code needed in both files.

## Useful MicroPython resources

The last thing to share before we get started, is the official MicroPython document library, this will be an invaluable reference as you develop EMIT's firmware:
- General MicroPython information can be found at: [https://docs.micropython.org/en/latest/index.html](https://docs.micropython.org/en/latest/index.html)
- ESP32 Specific information can be found at: [https://docs.micropython.org/en/latest/esp32/quickref.html](https://docs.micropython.org/en/latest/esp32/quickref.html)

***OK, let's get started!***

## Writing our first code for EMIT

So, finally we're ready to write some (very simple) test code to check that our IDE and EMIT is all set up and ready to go. 

In this first example, we're simply going to make the Red LED on EMIT flash and print the code "LED ON" and "LED OFF" to the shell in the Thonny IDE. Let's start with importing the modules we'll use and setting up EMIT's Red LED pin:

As we said above, we'll do all set up in the ***boot.py*** file.

First, we need to import the modules we're going to use, in this case we need two modules:
- **machine** is required to set up the GPIO (General Purpose Input/Output) pins of the ESP32, and
- **time** which includes several time and timer related functions - we'll use this later to determine the 'ON' and 'OFF' time of the flashing LED

Both modules can be imported with a single line of code:  

````python
import machine, time
````

Next we need to configure the ESP32's GPIO pin that is connected to the Red LED - in this case it's GPIO 16.

MicroPython lets us assign our own variable names to hardware which really helps to make our code easier to understand. It this case, we'll create a variable called "RedLED" and use the 'machine' module we imported above to assign it to GPIO 16 and set the direction of the pin as an Output.

````python
RedLED = machine.Pin(16, machine.Pin.OUT)
````

Finally, we set the default value of the RedLED pin to 0 (OFF) - changing this to 1 would turn the LED ON.

````python
RedLED.value(0)
````


Our complete ***boot.py*** setup code (with some comments added) should look like this:

````python
# general board setup
import machine, time

# configure GPIO pins
RedLED = machine.Pin(16, machine.Pin.OUT)
RedLED.value(0)
````

**Hint: To make our code easier to read, we'll include lots of comments. In Python & MicroPython, a comment is identified by a leading '#' symbol. Anything after the first # will be ignored by the MicroPython interpreter.**


OK, let's move onto our main application code, which will be held in ***main.py***.

As we want our LED to flash ON and OFF continuously, we'll place all of our main application code within a 'while' loop using the line:  
````python
while True:
````

Next we want to wait for 1 second (using the time.sleep function which was imported with the time module) before turning the Red LED ON by assigning the value of '1' to the RedLED variable. 

At the same time, we also want to send the message "LED ON" to the Shell window, so that we can see that the code is running correctly. This is achieved with the following 3 lines of code:

````python
  time.sleep(1)     # wait 1 second 
    
  RedLED.value(1)   # turn RedLED ON
  print("LED ON")
````

Finally we want to wait for another 1 second, and then turn the Red LED OFF (by assigning the value of '0' to the RedLED variable); again sending a message "LED OFF" to the Shell window:

````python
  time.sleep(1)     # wait 1 second
  
  RedLED.value(0)   # turn RedLED OFF
  print("LED OFF")
````


Our complete ***main.py*** application code (with comments added) should look like this:

````python
# this is the main program loop
while True:

  time.sleep(1)     # wait 1 second 
    
  RedLED.value(1)   # turn RedLED ON
  print("LED ON")
  
  time.sleep(1)     # wait 1 second
  
  RedLED.value(0)   # turn RedLED OFF
  print("LED OFF")
````

**IMPORTANT NOTE: don't forget that the code we want to run within the 'while TRUE:' loop must be indented correctly. The Thonny IDE helps by automatically adding an indent to the first line after the while loop statement. Please check that all subsequent lines in the loop have the same level of indentation - if your code doesn't work first time, this is the first thing to check!**

OK, so now we're ready to upload the code we've just written to EMIT using the Thonny IDE and get that LED flashing! 


## Uploading our first code to EMIT

Open Thonny and in the main editing window, called "untitled" by default, copy and paste the ***boot.py*** code from below. 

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

  time.sleep(1)     # wait 1 second 
    
  RedLED.value(1)   # turn RedLED ON
  print("LED ON")
  
  time.sleep(1)     # wait 1 second
  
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

To do this, we need to reboot our ESP32 so that it will run through boot.py and main.py in the right sequence. To do this, simply press the tiny 'EN' button next to the USB connector.

Alternatively, if you prefer, you can do a soft-reboot through the IDE by ...

![EMIT Thonny soft reboot](https://controlbits.com/images/tutorials/thonny-soft-reboot.png)

All being well .. the Red LED on your EMIT development board should now be flashing and the words "LED ON" and "LED OFF" appearing in the shell window as shown below.
 
![EMIT example 1 running](https://controlbits.com/images/tutorials/example1-working.png)

**Congratulations!** you're now ready to move on to: [Measuring Temperature & Humidity]()