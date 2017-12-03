One of those 3 problems with using the Red Pitaya as a transceiver was the fact that no one would hear you if you relied on just the whopping 10uW from the Red Pitaya to something that an intermediate amplifier can use.

Enter the 1W PA from TAPR. I did NOT invent this -but rather boldly stole it from the HPSDR Pennylane transmitter design.

[HPSDR Penny Link](http://openhpsdr.org/penny.php)

I did do a custom layout (more than one eventually) to implement it.

What I like about this is – I UNDERSTAND IT! Remember the original goal was to build something I can repair myself!

![](https://github.com/ka6s/rp_adapter/blob/master/OneWattPa.jpeg)

his is the first image capture I’ve done from Kicad. The basics of the diagram tell the story.

This is essentially a Class B push-pull amplifier implemented with an Op-Amp in an inverting Amplifier configuration for the Op-Amp. There isn’t anything particularly magical here. Better yet – it is tested – I KNEW it works. All I had to do was replicated it – that turned out to be not a problem.

Other things to note about this – the transformers are from Minicircuits. The bad news – you have to buy 20 at a time – the good news – you have to buy 20 at a time. I now have a life time supply of these two transformers!

Next: [Power System](https://github.com/ka6s/rp_adapter/wiki/Power)

