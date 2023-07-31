# The Glove

![m_back glove](https://github.com/giladeldor/GloveHero/assets/63351212/e4f80f7e-16fc-4afd-9d75-55c0b2ad622a)
![m_front glove](https://github.com/giladeldor/GloveHero/assets/63351212/72a19b48-cc03-4c5e-be69-b529821c33ac)

We took a mundane glove and placed on top of it an ESP32 controller, strips of LEDs, conductor pads, and conductor threads.   


The glove allows you to control an app that the game runs on, navigating the app with the inputs from your hands and playing the game itself.  


During the games, the strips of LEDs are giving you an indication of whether your inputs were good or not.

The game revolves around the basic controls of the game:

![m_controls-glove](https://github.com/giladeldor/GloveHero/assets/63351212/93e6ee22-cd7c-40fc-a432-139a3ffdf3a7)

The controls are being performed by connecting with the chosen finger and your thumb, all the fingers have conducted fabric in their tips - and when the fabrics touch, the measure capacitance changes, and the tap is recognized and this is how we know what is the need action.

If the app is not connected, the glove plays infinitely what is being detailed in [[Offline Mode|Offline-Mode]]