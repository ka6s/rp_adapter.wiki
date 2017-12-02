This is what really makes it all come together. PiHPSDR was developed by John Melton, G0ORX/N6LYT. He is responsible for MOST of the HPSDR software out there OTHER than PowerSDR and KissConsole.

This all came from a talk that John gave. You can watch its yourself.

[John Melton YouTube Link](https://www.youtube.com/watch?v=U7QfP28YjCw&t=5s)

I saw this and became enthralled with the idea of using this for my homebrew system. All of the details of HOW to do that are either in this video or in the release documentation which can be found at:
[PiHPSDR Install Document](https://github.com/g0orx/pihpsdr/blob/master/release/documentation/pihpsdr-install.pdf)


John gives the mapping of the knobs and buttons in the last document. So all I had to do was duplicate that locally – no problem… right?

First I had to accumulate the pieces for the LCD+Raspberry Pi. There is nothing magic here – use the 7 inch LCD touch display for the Raspberry Pi and bolt them together per the documentation. You can find one location at the link below:

[AdaFruit 7" RP LCD Display Link](https://www.adafruit.com/product/2718)

What does PiHPSDR look like – well that is a moving target because it is under constant development.

![](https://github.com/ka6s/rp_adapter/blob/master/PiHPSDR_image.jpeg)

This is a screen capture from PiHPSDR running on my x86.
It gives you a good idea of what the basic interface looks like. However – it is just scratching the surface. Since my first introduction to the software the following has happened.

1) CAT functionality was added (did I mention that I started writing code to contribute ) ;-)

2) It handles 2 receivers. That isn’t obvious through this snap-shot, but it can display two full pan-adapter+waterfall pairs.

3) It is acquiring PureSignal functionality!

4) FreeDV is supported natively – it is ready for Digital Voice – already built in!

I can go on – and John is still adding to the functionality of the code. I am having a blast working with him.

Next:
