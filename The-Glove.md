# The Glove

![m_back glove](https://github.com/giladeldor/GloveHero/assets/63351212/d5e972ff-0421-46bb-a8c9-0d9dfc5de3f8)
![m_front glove](https://github.com/giladeldor/GloveHero/assets/63351212/9bfe781f-55e2-4fa4-a6d0-8a0d43b4d4d2)


We took a mundane glove and placed on top of it an ESP32 controller, strips of LEDs, conductor pads, and conductor threads.   


The glove allows you to control an app that the game runs on, navigating the app with the inputs from your hands and playing the game itself.  


During the games, the strips of LEDs are giving you an indication of whether your inputs were good or not.

The game revolves around the basic controls of the game:

#add controls

The controls are being performed by connecting with the chosen finger and your thumb, all the fingers have conducted fabric in their tips - and when the fabrics touch, the measure capacitance changes, and the tap is recognized and this is how we know what is the need action.

If the app is not connected, the glove plays infinitely what is being detailed in [[Offline Mode|Offline-Mode]]