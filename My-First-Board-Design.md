# My First Board Design

The very first design I chose to implement was a carrier board for an 9:1 UnUn component.

First – you need a CAD package -which one to use?

Well, I’m cheap! So Free was about the right price. I had some familiarity with some of the GEDA – and didn’t want to go that route due to previous experience. I came across KiCAD.

[Kicad Link](http://kicad-pcb.org/)

This combined the ability to do schematics capture and board layout at the same time. Then – there is the training available!

[YouTube KiCad Tutorial](https://www.youtube.com/watch?v=iTyi3RvNoB0)

If this doesn’t do it for you – look around further on Youtube for Kicad related videos. There are dozens!

I went through this series and learned enough to build my first board with Kicad!

The image to the below shows my first effort with board design. You’ll note that the board contains an input, and output and an UnUn!

![](https://github.com/ka6s/rp_adapter/blob/master/unun.jpg)

That is ALL it contains. 

To this day – this single little board is at the heart of my transceiver.

My tests with it showed that I could get about a 10db improvement in detected signal by having this in-line. That is essentially a for-free improvement, i.e. no active amplification of the signal.

I learned a lot from this single project.

1) How to use Kicad schematics capture.

2) How to layout components with the Kicad Library tool. They didn’t have the footprints for the right angle SMA connectors that I wanted to use.

3) How to export a design from Kicad.

4) Where to get the board built! That seems a simple matter, but there are lots of choices on line, and not all are equal. You can tell by the color of the board where this prototype was made:

[OshPark Link](https://oshpark.com/)

his lead to other questions:

1) Should I have a pre-amp?

2) Wha about pre-filtering?

3) How do you control the pre-filtering?

Next: [Low Noise Amplifier](https://github.com/ka6s/rp_adapter/wiki/The-LNA)