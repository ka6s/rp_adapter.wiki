Well – lets just say this has been the MAJOR stumbling block for this project multiple times. The initial thinking was take over some of the outputs from the Red Pitaya and control my filter board. To that end – I took over some of the GPIOs that hadn’t yet been assigned by Pavel (a major mistake on my part for future compatibility).

I had purchased the Receive Filter for the HPSDR HERMES card, so this dominated my thinking also. I needed to control 4 12V level outputs plus PTT to control this board. Enter my second board design which consisted of multiple level shifters that plugged directly into each board.

This is the first time that you can see most of the major components of the system in one place (including my 1W TX Amp – yet to be described.)
![](https://github.com/ka6s/rp_adapter/blob/master/Levelshifter.jpg)

You will notice that there are some boards not yet described yet.

1) The filter board to the right labeled as BPF (Band Pass Filter) https://eb104.ru/internet-magazin/sdr/bpf-dlya-sdr-hermes-anan

2) TX/RX -[ Tapr Link for T/R board](http://www.tapr.org/kits_trplus.html)

3) 1/2W (more like 1W) TX Amplifier – To be described next.

Within this picture you will see the realization of most of the original block diagram in one fashion.

What you can’t see -

The Red Pitaya application is broken up into two pieces. There is the FPGA code that implements the interface to the 2 A/D and 2 D/A channels that are the digital copy of the signals to/from the SMA connectors on the Red Pitaya. Then there is a program written in C called sdr-transceiver-hpsdr.c that implements the HPSDR protocol and talks to the SDR application running on the Linux system within Red Pitaya.

I wound up digging through that to modify it to talk to my level shifter board.

I also learned what happens when you un-plug the level shifter card from the Red Pitaya while you have 12V still connected. It is called letting the smoke out. That little whiff of smoke from my level shifter board was accompanied by a dead Red Pitaya!

That hurt!

Next: [Power Amp - 1 Watt](https://github.com/ka6s/rp_adapter/wiki/1-Watt-PA)

