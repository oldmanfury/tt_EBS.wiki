Welcome to the tt_EBS wiki!

Thanks to Steven Noreyko for finding the OLED, teaching me about piping in linux, and for dogging endless issues to get this oled thing working.

As far as mounting it - the [oscillosaurus panel](http://modularaddict.com/oscillosaurus-terminaltedium-panel) I used is a PCB.  I drilled four holes for a 0.1" header and counterbored them to remove any copper. On the backside I dremel tooled off the copper - don't want it shorting out.  I removed the pin header from the OLED (pain in the ass - clip it apart then take a pin at a time).

![OLED mounting](https://github.com/oldmanfury/tt_EBS/blob/master/IMAG0873.jpg)

I then inserted a stackable female arduino-style pin-header through the panel and then through the OLED.  I bent the female socket 90 degrees, taped it down on the back-side of the panel, and soldered the pins on the OLED.  I then used male pin header as a 4-prong plug and soldered it to a ribbon cable.

![OLED mounting 2](https://github.com/oldmanfury/tt_EBS/blob/master/IMAG0875.jpg)

I still need to epoxy the socket down - the OLED is a little loose.  If you have a metal panel - drill the holes too large , solder in the OLED, and fill the holes with epoxy.  And good luck - I recommend buying a few of these things in case you screw one up (I did).

The pins I used are numbers 1 (3v3), 3 (i2c_SDA), 5 (i2c_SDL), and 6 (GND)

![pinout](http://www.raspberrypi-spy.co.uk/wp-content/uploads/2014/07/Raspberry-Pi-GPIO-Layout-Model-B-Plus-rotated.png)

That's about it.
