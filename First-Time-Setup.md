# Introduction
I have a RPi Pico WH and I want to use it to blink an LED on and off. How do I do this?

Yes, you can use Visual Studio Code (VS Code) to program your Raspberry Pi Pico WH. Here's how to set it up:

### Step 1: Install VS Code
1. **Download and Install VS Code:**
   - Download VS Code from [here](https://code.visualstudio.com/).
   - Install it on your computer.

### Step 2: Install Python Extension for VS Code
1. **Open VS Code:**
   - Launch VS Code.

2. **Install Python Extension:**
   - Go to the Extensions view by clicking the square icon in the sidebar or pressing `Ctrl+Shift+X`.
   - Search for "Python" and install the extension provided by Microsoft.

### Step 3: Install Additional Extensions for Pico
1. **Install Pymakr Extension:**
   - In the Extensions view, search for "Pymakr" and install it. This extension helps manage MicroPython on microcontrollers.

### Step 4: Set Up MicroPython on Pico WH
1. **Download MicroPython UF2:**
   - If you haven't already, download the latest MicroPython UF2 file from [here](https://micropython.org/download/rp2-pico/).
   - Hold down the BOOTSEL button on your Pico WH while plugging it into your computer.
      * Make sure that the cable connecting the pico to your computer is capable of data transfer and not just power charging. I don't know how to test this other than if the pico shows up on the computer then it's the right type cable, and if doesn't then it's the wrong type of cable.
   - Drag and drop the UF2 file onto the "RPI-RP2" drive. The Pico will reboot as a serial device.

### Step 5: Configure VS Code for Pico
1. **Create a New Project:**
   - Open a new folder in VS Code where you want to save your project files.

2. **Open Command Palette:**
   - Press `Ctrl+Shift+P` to open the Command Palette.

3. **Search for "Pymakr > Global Settings":**
   - Select it and make sure the correct serial port is set. The port should be something like `/dev/ttyACM0` on Linux or `COMx` on Windows.

### Step 6: Write and Upload Code
1. **Create a New Python File:**
   - Create a new file named `main.py`.

2. **Write the LED Blinking Code:**
   - Copy and paste the following code into `main.py`:
     ```python
     from machine import Pin
     from time import sleep

     led = Pin(25, Pin.OUT)  # Built-in LED on the Pico WH

     while True:
         led.on()
         sleep(1)
         led.off()
         sleep(1)
     ```

3. **Upload the Code:**
   - Use the Pymakr toolbar (usually at the bottom of VS Code) to upload the code to your Pico.
   - Click the "Upload" button (upward arrow icon) to transfer the code to the Pico.

### Step 7: Verify and Observe
- Your Pico's built-in LED should now be blinking on and off at one-second intervals.

### Optional: External LED
1. **Connect the LED and Resistor:**
   - Set up the external LED and resistor as described in the previous answer.

2. **Modify the Code:**
   - Update the code to use the external LED:
     ```python
     from machine import Pin
     from time import sleep

     led = Pin(15, Pin.OUT)  # Change to the GPIO pin you're using

     while True:
         led.on()
         sleep(1)
         led.off()
         sleep(1)
     ```

3. **Upload the Modified Code:**
   - Use the Pymakr toolbar to upload the updated code to your Pico.

This setup should allow you to use VS Code to program your Raspberry Pi Pico WH and control the LED.