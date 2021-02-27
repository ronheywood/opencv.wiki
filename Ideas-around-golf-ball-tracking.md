# Golf Simulator software
There are a number of golf ball Launch monitors on the market, at various price points.
In 2020 due to the Covid lockdown restrictions placed on golfers, interest in, and demand for these units soared.

At the premium end of the market, sit [TrackMan 4](https://trackmangolf.com/products/trackman-4) starting at $19,995 and Foresight's [GC Quad](https://shop.foresightsports.com/products/gcquad-launch-monitor) starting at $11,000

Other vendors provide products suitable for use in simulator environments:

Uneekoor
Flightscope
Earnest Sports
SkyTrak
Mevo+

# Non simulator launch monitors

A number of cheaper radar based launch monitors are available which provide an accurate report on distance clubhead and ball speed, but none of these sub $1000 monitors offer a measurement of Spin Axis 

# Why no cheap spin axis?

Spin Axis is the hardest metric to measure, since we need to be able to detect 3 distinct features on the surface of the object, and on a 40mm golf ball moving laterally at up to and beyond 90 m/s, with an additional spin rate of up to and beyond 10000 rpm - this requires a shutter speed approaching 1/25000s

The most cost effective way of achieving this sort of tiny exposure time is by using Flash Duration technique (strobe lights) - ensuring that the slow shutter speed is mitigated by a high frequency light flash.
(The Foresight GC2 unit appears to use this technique)

You can see some of the data required by a popular golf simulation game here:
https://csc.protee-united.com/hc/en-us/articles/216279108-ProTee-Golf-2-0-SDK-API-v1-0

A more detailed setup guide can be found here:
https://golfsimulatorforum.com/forum/foresight-sports/16781-gc2-gsx-protee-inteface-setup-for-tgc-and-protee-2-0
