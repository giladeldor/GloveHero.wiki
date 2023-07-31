# Glove configuration
The parameters of the work of the ESP and the glove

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
