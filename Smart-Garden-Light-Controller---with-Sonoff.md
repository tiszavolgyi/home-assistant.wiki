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

* Download Tasmota software
* Using atom editor with the platformio-ide extension
* Modify the wifi access in the Sonoff/user_config.h file
* Connect the Sonoff with the FT232RL FTDI Mini USB to TTL Serial Converter
* 

 
