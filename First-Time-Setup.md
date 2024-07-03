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
      * Make sure that the cable connecting the pico to your computer is capable of data transfer and not just power charging. I don't know how to test this other than if the pico shows up on the computer then it's the right type of cable, and if doesn't then it's the wrong type of cable.
   - Release the BOOTSEL button after connecting. Your Pico should appear as a USB mass storage device named "RPI-RP2".

3. **Install MicroPython:**
   - Download the latest MicroPython UF2 file from the Raspberry Pi website [here](https://micropython.org/download/RPI_PICO_W/).
      * Make sure that you grab the right version of MicroPython as it corresponds to your specific board. The link above is for the Pico W which is different than the Pico. Going to the MicroPython downloads page and finding your device is the best way to be sure you have the right software.
      * If you grab the wrong one, it's possible that certain aspects will still work while others will be broken. I mistakenly used the regular Pico UF2 package instead of the Pico W at first and flashing an external LED via a random GPIO pin worked but flashing the onboard LED didn't.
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

     led = Pin('LED', Pin.OUT)  # Built-in LED on the Pico WH
     # led = Pin(15, Pin.OUT)  # GPIO Pin 15 (bottom left pin on board).

     while True:
         led.on()
         sleep(1)
         led.off()
         sleep(1)
     ```
   - Note that when referring to the onboard LED you have to call it via "LED" instead of the pin number, which is how you would normally reference any of the other GPIO pins (see [this](https://forums.raspberrypi.com/viewtopic.php?t=336836) issue).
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


The error you’re encountering indicates that your user does not have the necessary permissions to access the serial port `/dev/ttyACM0`. This is a common issue on Linux systems, and it can be resolved by adding your user to the `dialout` group, which grants the necessary permissions.

Here are the steps to resolve this issue:

### Step 1: Add Your User to the Dialout Group

1. **Open a Terminal:**
   - You can open a terminal window by pressing `Ctrl+Alt+T`.

2. **Add Your User to the Dialout Group:**
   - Run the following command, replacing `<username>` with your actual username:
     ```bash
     sudo usermod -a -G dialout <username>
     ```

     For example, if your username is `john`, you would run:
     ```bash
     sudo usermod -a -G dialout john
     ```

3. **Reboot Your System:**
   - To apply the changes, you need to reboot your system. You can do this by running:
     ```bash
     sudo reboot
     ```

### Step 2: Verify the Changes

1. **After Rebooting:**
   - Once your system has rebooted, open a terminal again and run the following command to verify that you are now a member of the `dialout` group:
     ```bash
     groups
     ```

   - Look for `dialout` in the list of groups. If it’s there, you have the necessary permissions.

### Step 3: Connect to the Pico in Thonny

1. **Open Thonny:**
   - Launch Thonny after rebooting your system.

2. **Select the Interpreter:**
   - Go to `Run -> Select Interpreter` and choose "MicroPython (Raspberry Pi Pico)".

3. **Verify the Serial Port:**
   - Make sure the serial port is correctly set to `/dev/ttyACM0` or the appropriate port for your device.

4. **Run Your Code:**
   - You should now be able to connect to your Pico and run your code without encountering the permission denied error.

By following these steps, you should be able to resolve the permission issue and successfully connect to your Raspberry Pi Pico using Thonny.