# Introduction
I have a RPi Pico WH and I want to use it to blink an LED on and off. How do I do this?

Great! Getting started with the Raspberry Pi Pico WH is an exciting journey. Here's a step-by-step guide to help you get your Pico WH to flash an LED on and off constantly:

### Step 1: Gather Materials
- Raspberry Pi Pico WH
- Micro USB cable
- Breadboard
- Jumper wires
- LED
- Resistor (220 ohms recommended)

### Step 2: Set Up Your Development Environment
1. **Install Thonny IDE:**
   - Thonny is a popular Python IDE that supports the Raspberry Pi Pico.
   - Download and install Thonny from [here](https://thonny.org/).
   - On Linux Mint I was able to just do:
```
sudo apt update
sudo apt upgrade
sudo apt install thonny
```

2. **Connect Your Pico WH:**
   - Hold down the BOOTSEL button on your Pico WH while plugging it into your computer using the Micro USB cable.
      * Make sure that the cable connecting the pico to your computer is capable of data transfer and not just power charging. I don't know how to test this other than if the pico shows up on the computer then it's the right type cable, and if doesn't then it's the wrong type of cable.
   - Release the BOOTSEL button after connecting. Your Pico should appear as a USB mass storage device named "RPI-RP2".

3. **Install MicroPython:**
   - Download the latest MicroPython UF2 file from the Raspberry Pi website [here](https://micropython.org/download/rp2-pico/).
   - Drag and drop the UF2 file onto the "RPI-RP2" drive. The Pico will reboot and appear as a serial device.

### Step 3: Write the Code
1. **Open Thonny:**
   - Start Thonny and select "MicroPython (Raspberry Pi Pico)" from the interpreter (bottom-right corner of the Thonny window).

2. **Connect to Pico WH:**
   - Go to `Run -> Select Interpreter` and choose the appropriate USB port for your Pico.

3. **Code to Blink an LED:**
   - Copy and paste the following code into Thonny:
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

4. **Save and Run:**
   - Save the file on the Pico with a name like `main.py`.
   - Click the "Run" button (green play button) in Thonny to execute the code.

### Step 4: Verify and Observe
- If everything is set up correctly, you should see the built-in LED on the Pico WH flashing on and off at one-second intervals.

### Optional: External LED
1. **Connect the LED and Resistor:**
   - Place the LED on the breadboard.
   - Connect the anode (longer leg) of the LED to a GPIO pin on the Pico WH (e.g., GP15).
   - Connect the cathode (shorter leg) of the LED to one end of the resistor.
   - Connect the other end of the resistor to the ground (GND) pin on the Pico WH.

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

### Additional Resources
- [Raspberry Pi Pico Documentation](https://www.raspberrypi.org/documentation/pico/getting-started/)
- [MicroPython Documentation](https://docs.micropython.org/en/latest/rp2/quickref.html)

This should get you started with your Raspberry Pi Pico WH. Enjoy experimenting!