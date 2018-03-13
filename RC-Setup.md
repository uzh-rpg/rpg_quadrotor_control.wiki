## FrSky Taranis Setup

TODO: How to set up a [FrSky Taranis](https://www.frsky-rc.com/product/taranis-x9d-plus-2/) to be used with our framework

TODO: [Bind receiver](https://youtu.be/zcsCMYU7--M)

## FrSky XSR Receiver Hack

We recommend using a [FrSky XSR](https://www.frsky-rc.com/product/xsr/) receiver if you want to have to possibility to take over with a remote control while using our control framework.
But since the SBUS protocol is inverted, we first need to do a hack to get to the un-inverted SBUS signal.
This can be achieved by soldering a cable with a **330 Ohm** resistor to one leg of the inverter chip as shown in the image below.

[[https://github.com/uzh-rpg/rpg_quadrotor_control/wiki/images/xsr_uninverted_hack.jpg|alt=xsr_uninverted_hack]]

## Wiring
Once your Taranis and receiver are ready you can follow the [[SBUS Wiring Guide|SBUS-Wiring]] to connect everything.