[Haptics](https://en.wikipedia.org/wiki/Haptic_technology) is the study of the sense of touch. Creating a haptic device involves understanding the mechanical, electrical, programming, and psychophysics of a touch display.  

There are many reasons to want a haptics display, including for [fly-by-wire](https://en.wikipedia.org/wiki/Fly-by-wire) controls and replacing physical interfaces with digital displays.  

The fun part of haptics comes from the possibilities of [illusions](https://en.wikipedia.org/wiki/Tactile_illusion), which exist because your brain must interpret the data that comes from touch, and the interpretation makes certain assumptions which can be taken advantage of. We aren't necessarily trying to make device that do this, but keep in mind that half the equation here is the human, with specific touch sensitivity thresholds and update rates. Hands and fingers are very sensitive and very strong, so ideally we can create forces in the Newton range and update thousands of times per second.  

Classic haptic displays are force-feedback devices, like a joystick. The user interacts with a virtual world, and the device acts as a transformer, both the input to the virtual world and an output to the user. For example, the device could simulate a bump, a dip, or a detent. As the user moves the device, the force created by the device changes with the position and the velocity in the virtual world. There is probably a visual interface as well, which helps with the illusion of the interaction, as well as audio feedback.  

A good haptic display would provide a lot of force, with the capability of changing rapidly, while being transparent to the user. Of course these three things are opposed to each other. To get a lot of force, you probably need a high gear ratio, but gears add backlash, nonbackdrivability, and inertial problems. Rapid change involves low inertia and high PID update rates. Transparency requires tuning and a good understanding of a model of the system.  

We will use a standard sized RC Servo motor (removing it's controller), a 6V battery, an h-bridge, a current sensor, a magnetic encoder, a force sensor and amplifier, and 3d printed parts.  

The motor is highly geared, has mechanical end stops, and a potentiometer. It is a little hard to connect to the output shaft. It stalls at several amps.  

The battery has a short circuit current of 3A.  

The h-bridge has a maximum continuous current of 2A.  

The current sensor updates in the low kHz.  

The encoder updates at 1kHz.  

The force sensor will be difficult to connect to (mechanically and electrically), and it only updates at 80Hz.  

All of the parts are readily available and inexpensive, and relatively terrible for haptics! But we'll make it work.  

So for the next few assignments, keep in mind the following:  

* You'll use one microcontroller to do current control with the motor and h bridge
* You'll use your computer to create a visual (and maybe audio) display
* You'll use one microcontroller to read the position, velocity, and force on the device, calculate the desired force based on an equation for the haptic effect, and command a current and update the computer for the display. The microcontrollers will communicate with CAN, and the computer will communicate with one microcontroller with USB
* You'll build a mechanical joystick with 3d printed parts, holding a magnet on the motor shaft within 1mm of the encoder, and an interface about 5cm long containing the force sensor and a place for the user to touch
* You'll create a graphics package to display on your computer so you can see the virtual world

Everyone will create a different device, so we'll get to see the effects of different control strategies and mechanical geometries.  



