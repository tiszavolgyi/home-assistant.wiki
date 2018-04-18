## **About the project**

I could not find any smart garden lighting controller which integrate properly with Home Assistant. The very few smart controllers on the market were very expensive with a limited feature set. That was the motivation to build my own. 


## **Hardware components**
* Sonoff 4CH PRO Wi-Fi Smart Switch
* FT232RL FTDI Mini USB to TTL Serial Converter - for flash the Tasmota software to the Sonoff switch
* 12V DC PSU - I used the EAGWELL 12V 30A 360W DC Universal Regulated Switching Power Supply
* Some Landscape lights
* Low voltage wires
* Power cable
* Weatherproof outdoor electrical box (if your controller will be outdoor)

## **Step by step building guide**

### Step 1. create my wiring diagram

![Wiring Diagram](https://community-home-assistant-assets.s3-us-west-2.amazonaws.com/optimized/3X/a/2/a2cb3dbccfd59bc202842483c54ed6b539a87ba8_1_690x414.jpg)

### Step 2. Prepare Sonoff, installing [Tasmota Software](https://github.com/arendst/Sonoff-Tasmota) 
Many good step-by-step tutorials available on YouTube. Since I was using the Sonoff 4CH Pro my steps were:

* Download [Tasmota Software](https://github.com/arendst/Sonoff-Tasmota) 
* Using atom editor with the platformio-ide extension
* Modify the wifi access in the Sonoff/user_config.h file
* Connect the Sonoff with the FT232RL FTDI Mini USB to TTL Serial Converter - Be sure that RX goes to TX and TX goes to RX! ![ ](https://community-home-assistant-assets.s3-us-west-2.amazonaws.com/original/3X/f/1/f1a44fc9e40a2fe6cc08912c7050499a5523e6e8.jpg)
* Turn Sonoff into firmware flash mode: connect the GPIO0 pin to the GND with a jumper and then turn on the module. Three lights should be on, if the blue LED indicates a WiFi activity, it means that the module is not in flash mode. We must start again. ![](https://projetsdiy.fr/wp-content/uploads/2017/09/sonoff-4ch-pro-esp8285-flash-mode.jpg)
* Open the platformio.ini file (located in your downloaded Tasmota software root folder) in atom editor and click the "PlatformIO/Upload" button
* Once you get a "Succesful" message just restart your device. Please note, if you test the device only one of the switch will work. That's all right, you need to configure the device first.
* Open the IP address of the device in a web browser and set up your Sonoff type and MQTT connection. This will be straightforward. 

### Step 3. Do all the wiring 
Do all the wiring based on the diagram above and install all the parts into the weatherproof outdoor electrical box. 

### Step 4. Install the electrical box, lights
Install the electrical box, the wires into the ground and the garden lights. I am not going to explain these steps since there are many videos on YouTube how to install outdoor lighting properly.

### Step 5. Setup your Home-Assistant and your automation

Example: 
```
################################
### Sonoff Switches
################################

  - platform: mqtt
    name: garden1
    state_topic: "cmnd/gardenlight/power1"
    command_topic: "cmnd/gardenlight/power1"
    payload_on: "ON"
    payload_off: "OFF"

  - platform: mqtt
    name: garden2
    state_topic: "cmnd/gardenlight/power2"
    command_topic: "cmnd/gardenlight/power2"
    payload_on: "ON"
    payload_off: "OFF"
```
 
