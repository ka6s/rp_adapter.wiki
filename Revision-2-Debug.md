To solve the mechanical issues I went to revision 2 below

![](https://github.com/ka6s/rp_adapter/blob/master/rev2.jpg)

This is the first version that has everything mounted.

What you don’t see is that I had issues with the surface mount here. This board was never fully functional. I got the LPU, PA, LNA, PsoC working – but the PsoC signaling wasn’t getting over to the level-shifted outputs. What is so hard to make 3.3V to 12V – you would think not a big deal – but iwas. I burned out the parts in a fashion similar to the level shifters on my original design. These parts are NOT tough.

Then I found that surface mount isn’t my thing. Later assembly efforts came in with the PSoC shorted and unrepairable. Each of these boards has about $100 in parts involved so building multiple copies wasn’t high on my list.

I DID fix the mechanical issues with Red Pitaya – Notice the big cut out in the lower middle of the board! That was to become a fixture of my board designs. The big whole and the lower cut-out are needed to get the RP as close as possible to the shield card. This is necessary to deal with a power drop that is present otherwise. I run a 5V connection from the shield card to the Red Pitaya to power the RP. This wasn’t reliable with even a 1 inch extension. This has to be as short as possible!

Another issue is that the LPU regulators get REAL hot – between that and the RP eventually becoming heat sensitive – fans are a requirement. ANY air movement here take the entire issue away -but without it – you will burn yourself on those heat sinks!

Next: [Revision 3](https://github.com/ka6s/rp_adapter/wiki/Revision-3)