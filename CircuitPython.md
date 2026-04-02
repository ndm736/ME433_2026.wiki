The RP2350 on the Pico has enough speed and RAM, and the Pico breakout has enough flash memory, to run a trimmed down version of Python called Micropython. The project has been forked and renamed CircuitPython by the company [Adafruit](https://www.adafruit.com/) to support all of the [breakout boards](https://www.adafruit.com/category/35) they produce.   

Most students learn Python before they learn C, so it can be faster to learn to prototype embedded projects with CircuitPython. The equivalent code, written in C, would run much faster, but if you are just reading buttons and controlling LEDs and RC Servos, CircuitPython can get you far rather fast.  

Take a look at the following [tutorial](https://ndm736.github.io/mechatronics/python_pico.html) to see how to install CircuitPython onto the Pico and run some sample code.  

Later, we'll try to compare the speeds of similar C and Python code, and create our own Python packages from C codeto try to get the best of both worlds.  