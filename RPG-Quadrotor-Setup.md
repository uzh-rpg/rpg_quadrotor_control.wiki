This page lists all the components required to assemble the quadrotor that we used in this video:

[![Differential Flatness of Quadrotor Dynamics Subject to Rotor Drag](http://img.youtube.com/vi/VIQILwcM5PA/hqdefault.jpg)](https://youtu.be/VIQILwcM5PA)

Together with the [[Components and Wiring|SBUS-Wiring]] guide and the configuration of the [[Betaflight Firmware|Betaflight-Firmware]] you should be able to replicate this high-performance quadrotor.

## Components
#### Hardware:
* Frame: [LUMENIER QAV-R](https://fpvracing.ch/en/frames/692-lumenier-raceblade-fpv-frame-6.html)
* Motors: [Cobra CM-2208/20 2000Kv](https://fpvracing.ch/en/motors/332-cobra-cm-220830-2000kv.html)
* Propellers: [DALPROP 6045](https://fpvracing.ch/en/propellers/849-dalprop-6045-2-x-cw-2-x-ccw-red.html)
* ESCs: [DYS XSD20A](https://fpvracing.ch/en/esc/1347-dys-xsd20a-mini-esc-with-blhelis-and-dshot.html)
* Flight Controller: [Lumenier F4 AIO](https://fpvracing.ch/en/flight-controller/1549-lumenier-f4-aio-flight-controller.html)
* Buzzer: [9mm Buzzer](https://www.banggood.com/5-PCS-Super-Loud-5V-Active-Alarm-Buzzer-Beeper-Tracker-95_5mm-for-Racing-Drone-p-1117207.html?rmmds=search&cur_warehouse=CN)
* Capacity: [330 uF, 50VDC Capacitor](https://fpvracing.ch/en/components/1533-330-uf-50vdc-capacitor.html)
* Battery: Any 3s Lipo ~1300mAh battery

#### Onboard Computer:
* Onboard Computer: [Up Board](http://www.up-board.org/up/)
* Wifi Dongle: [DWA-171](http://us.dlink.com/products/connect/wireless-ac-dual-band-usb-adapter/)

#### Onboard Computer Alternative (Needs voltage-level shifting on GPIOs and Serial Ports!):
* Onboard Computer: [Odroid XU4](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G143452239825)
* EMMC Card: [EMMC](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G145628174287)
* Level Shifter: [BOB-11771](https://www.digikey.ch/product-detail/en/sparkfun-electronics/BOB-11771/1568-1208-ND/5673794?cur=CHF&lang=en)

#### Flying in a Motion Capture System:
* Laird Module: [RM024 Series](https://www.lairdtech.com/products/rm024-series)
* Laird Breakout Board: [WRL-11373 ](https://www.digikey.ch/product-detail/en/sparkfun-electronics/WRL-11373/1568-1075-ND/5230944?cur=CHF&lang=en)
* Laird Dev-Kit: [DVK-RM024-CE](https://www.digikey.com/products/en?mpart=DVK-RM024-CE&v=776)

#### Might be useful:
* USB-Serial Converter: [TTL-232R-3V3-PCB](https://www.digikey.ch/product-detail/en/ftdi-future-technology-devices-international-ltd/TTL-232R-3V3-PCB/768-1018-ND/1836396?cur=CHF&lang=en)

## Comments:
* We chose to have a frame that is capable of taking 6inch propellers but any frame will do as long as you have enough space to mount everything. Most FPV frames are built for 5inch propellers though.
* Motors and propellers need to be compatible in the sense that the KV number of the motor must be something appropriate for the propeller being used. Our combination certainly works well.
* There are different ESCs on the market that should work equally well, the most important part is that they support DSHOT.
* By using this setup of motors, propellers, and ESCs you may use the thrust mapping parameters specified in the [default sbus bridge parameters](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/master/bridges/sbus_bridge/parameters/default.yaml). Otherwise they need to be re-identified.
* Also other flight controllers would work, we chose this one because it also integrates power distribution for the ESCs and enough 5V output. By using this flight controller you may directly make use of the provided [Betaflight parameters](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/master/bridges/sbus_bridge/fc_settings/lumenier_f4_aio_betaflight_rpg.txt). They might be different for other flight controllers!
* Any piezo buzzer should do, they can directly be connected to the flight controller to have some low level battery voltage warning.
* We put a capacity between the power input lines from the battery to smooth the voltage a bit since it might change a lot due to the active breaking of the ESCs.
* We us Up Boards which uses 3.3V for their signal levels which does not need to be shifted but only one serial port is available. Therefore, we use the mentioned serial to USB converter to use one of the USB ports for additional serial communication if necessary.
* Alternatively, we use Odroid XU4s with EMMC cards and the mentioned wifi module for feedback through wifi. Since they use 1.8V signal levels we use the indicated level shifter to get to 3.3V used with the laird and the flight controller. The Odroid XU4 provides access to two serial ports.
* We use laird modules to send commands to the quadrotors when flying in a motion capture system since this works more reliably and with more constant latency than wifi. It is basically similar to using a remote control. The development kit board is connected to a base computer to send control commands which are received by a Laird module plugged into a breakout board which is connected to a serial port on the onboard computer. The received control commands are then send to the SBUS bridge running on the onboard computer which communicates to the flight controller. Probably the laird modules could be configured for the SBUS protocol and then be connected to the flight controller directly, making the onboard computer obsolete for sending commands. In this case, the SBUS bridge would run directly on the base computer talking to the laird development board.
* Our setup does not have an IMU that we can read out!