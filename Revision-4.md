Version 4 – I got rid of the wires, and have the CODEC mounting in place. The picture below shows it clearly.. It is the vertical connector in the lower right just to the left of the smaller DB15 connector. (Low pass filter connection).

![](https://github.com/ka6s/rp_adapter/blob/master/ver4.jpg)

The radio has been simplified down to its essentials here. Power on the left of the board. The TR system on the top. The uppor right corn is the LNA, the right side is dominated by the filter connection, and the lower edge has the Keying interface (dit/dah) connection. Red Pitaya plugs in the middle under the card.

You can’t see the 1W Power amp to the top left due to the taller heat sinks.

About this time I started having issues with the EB104 receive filter. It seemd to have become deaf?

At this point – I decided to change the filters – and found a different solution entirely. The big problem was that they were 5V based signaling?

Turns out NOT to be a problem. I just changed out the 12V regulator to a 5V regulator.

With the change over to 5V - a new interface was required - dexcribed in Filter Interface to provide connectivity to the newly acquired filter cards and 10W Amplifier.  The 10W Amp already had a "pre-amp" in it, so I didn't require the original 1W PA - built in to purchased 10W amp.  The amp is still part of the design, but not required to be populated.

This link to ebay shows the HF Band Pass filter used:  [BPF Filter](https://www.ebay.com/itm/HF-BPF-band-pass-filter-RTL-SDR-HERMES-ODYSSEY-HiQSDR-Red-Pitaya-transceiver/332074659425?hash=item4d51312e61:g:LTUAAOSwHsRYDJ1I)

![](https://www.ebay.com/itm/HF-BPF-band-pass-filter-RTL-SDR-HERMES-ODYSSEY-HiQSDR-Red-Pitaya-transceiver/332074659425?hash=item4d51312e61:g:LTUAAOSwHsRYDJ1I)

![](https://www.ebay.com/itm/HF-BPF-band-pass-filter-RTL-SDR-HERMES-ODYSSEY-HiQSDR-Red-Pitaya-transceiver/332074659425?hash=item4d51312e61:g:LTUAAOSwHsRYDJ1I)

This link to ebay shows the Low Pass filter used:[LPF](https://www.ebay.com/itm/LPF-HF-for-SDR-HERMES-Odyssey-HiQSDR-WSPR-Raspberry-Pi-20W-Low-Pass-Filter/332034841144?hash=item4d4ed19a38:g:BLIAAOSwn7JYCnTU)

This link to ebay shows the [10 W Amplifier](https://www.ebay.com/itm/10W-HF-PA-10-watts-13-5v-HF-amplifier-for-HAM-radio-CW-SSB-FM-digital/332237134236?hash=item4d5ae0599c:g:LcEAAOSwux5YNJ3f)

he only problem I had with these boards is hat the 10W Amplifier shut down when it was keyed - I added some significant bypass filtering at the power input to the board and the problem was solved.

I scanned the EB104 filters and found these to be about 20db better for insertion loss - but this is likely a problem with MY EB104.ru BPF board.

All of these boards are from the same provider and are all the same physical size allowing them to be stacked!

Next: