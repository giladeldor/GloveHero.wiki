# The Glove

![m_front glove](https://github.com/giladeldor/GloveHero/assets/63351212/41dc1548-52bd-4f2c-a311-9b416e621918) ![m_back glove](https://github.com/giladeldor/GloveHero/assets/63351212/75ff0a6f-d399-4301-ab39-f09a75b191d2)


We took a mundane glove and placed on top of it an ESP32 controller, strips of LEDs, conductor pads, and conductor threads.   


The glove allows you to control an app that the game runs on, navigating the app with the inputs from your hands and playing the game itself.  


During the games, the strips of LEDs are giving you an indication of whether your inputs were good or not.

The game revolves around the basic controls of the game:

#add controls

The controls are being performed by connecting with the chosen finger and your thumb, all the fingers have conducted fabric in their tips - and when the fabrics touch, the measure capacitance changes, and the tap is recognized and this is how we know what is the need action.

If the app is not connected, the glove plays infinitely what is being detailed in [[Offline Mode|Offline-Mode]]