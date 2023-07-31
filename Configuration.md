# Glove Configuration
The parameters of the glove can be tweaked at `glove_hero_glove/lib/Parameters/Parameters.h`:

* `BAUD_RATE` - The rate used for serial communication with the ESP32 on the glove (debug only).

* `LED_PIN` - The pin used for controlling the LEDs on the glove.

* `NUM_PIXELS` - The number of pixels on the glove.

* `LED_BRIGHTNESS` - The brightness of the LEDs on the glove.

* The UUIDs used for the BLE service and characteristics:  
  * `SERVICE_UUID`  
  * `TOUCH_CHARACTERISTIC_UUID`  
  * `PINKY_LED_CHARACTERISTIC_UUID`  
  * `RING_LED_CHARACTERISTIC_UUID`  
  * `MIDDLE_LED_CHARACTERISTIC_UUID`  
  * `INDEX_LED_CHARACTERISTIC_UUID`  

* The pins used for the touch sensors on the glove:
  * `PINKY_PIN`  
  * `RING_FINGER_PIN`    
  * `MIDDLE_FINGER_PIN`  
  * `INDEX_PIN`  

# App Configuration
The constants of the app may be configured at `glove_hero_app/lib/utils/constants.dart`:

* `touchOffset` - The window in which we consider a touch to be "caught".
* `goodScore` - The score for a good touch.
* `badScore` - The score for a bad touch.
* `missScore` - The score for a miss.
* `goodColor` - The color for a good touch.
* `badColor` - The color for a bad touch.
* `missColor` - The color for a miss.
* `windowSize` - The window of time in which we show the touches on the screen. 
  Decrease this value to make the touches go faster.


