The glove is built from the following components:
* Mundane glove.
* Conductive fabric strips.
* Conductive thread.
* 4 RGB LEDs.
* ESP32 micro-controller.

![m_back glove](https://github.com/giladeldor/GloveHero/assets/63351212/e4f80f7e-16fc-4afd-9d75-55c0b2ad622a)
![m_front glove](https://github.com/giladeldor/GloveHero/assets/63351212/72a19b48-cc03-4c5e-be69-b529821c33ac)

# Setup
Download and install `platform.io` and flash the code to the ESP32.
While not connected to the app, the glove will be in [[Offline Mode|Offline-Mode]].

# How To Use
Connecting the fitting finger to the thumb acts as an input for both the [[Offline Mode|Offline-Mode]] and [[the app|The-App]].

# BLE
The glove acts as a [BLE peripheral device](https://skills.microchip.com/android-development-process-for-bm70-rn4870/695181) and exposes characteristics that update when a touch is detected, and can be used to control the LEDs on the glove.
By exposing the glove as a BLE device we ensure that there is no tight coupling between the glove and the app, and the glove may be used for any other app.

# Touch Pins
By using the [touch pins](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/touch_pad.html) on the ESP32, we can detect changes in capacitance that occur when we touch any of the fingers with the thumb.  
The conductive pads on each finger (apart from the thumb) is connected to a touch pin with conductive thread, while the thumb is connected to the GND pin.
 
# LEDs
The leds on the glove are used to provide feedback to the user during single player mode.

# Modes
The glove has two modes of operation:

An [[Offline Mode|Offline-Mode]] - where the glove works alone and plays a mini-game that improves reaction-time and finger dexterity.

Connected mode - the glove is connected to a BLE central device and acts as a BLE peripheral.  
In this mode, the glove is used to control the app, navigation and gameplay.  
The LEDs are used to provide feedback about the quality of touches.

The navigation is as follows:

![m_controls-glove](https://github.com/giladeldor/GloveHero/assets/63351212/20e589cb-a7c7-4e9b-b545-3be72914db3b)

# Schematics
![image](https://github.com/giladeldor/GloveHero/assets/22302978/a9ba1236-8d9c-45b6-926d-525a30b219bd)

![image](https://github.com/giladeldor/GloveHero/assets/22302978/dcac5118-e9de-4c2a-9c64-24186c93ce90)
