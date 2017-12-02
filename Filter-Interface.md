When it became necessary to put aside the EB104.ru filters a new interface became necessary.

Along with that there were some missing but desirable functions that I hadn't implemented yet that I had with the EB104 boards.

1) SWR Measurement.
2) PTT keying for the external power amp

Additionally  - I wanted to have a sampling system for the amplifier to feed back into Red Pitaya for PureSignal.

The board also had to plug into my existing hardware - so I needed to use DB25 and DB15 connectors.

The board receives 5V from the main board, and destributes a TX and RX copy of the filter controls through 2 4x2 pin headers.

A FET design was used to create two PTT Switching connections.

An SWR bridge and Sampling circuit were added.

The picture below shows this board.

![](https://github.com/ka6s/rp_adapter/blob/master/swr.jpg)

The SWR circuit was "inadequate" and has never been debugged - I need to do another layout and take another whack at this function.

All the connectors to the filters, etc are on the back of the board.


