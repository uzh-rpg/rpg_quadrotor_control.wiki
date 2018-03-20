Our [[SBUS bridge|SBUS-Bridge-Overview]] is intended to be used together with flight controllers which are used in first person view (FPV) racing.
More or less all common flight controllers used in FPV racing are able to receive SBUS commands and can therefore be used together with our SBUS bridge.
On these flight controllers we use the open-source [Betaflight firmware](https://github.com/betaflight/betaflight) since it is easily and transparently configurable.

#### Betaflight Configurator
To flash and use this firmware, you first need to install the [Betaflight Configurator](https://github.com/betaflight/betaflight-configurator) by following the steps in their installation instructions.

#### Flashing Betaflight Firmware
Before you start flashing the firmware, note that we provide the [parameters for version 3.1.7](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/master/bridges/sbus_bridge/fc_settings/lumenier_f4_aio_betaflight_rpg.txt) so make sure to install this version otherwise the parameters might not be compatible.
To flash the Betaflight Firmware onto your flight controller, first do the setup as described [here](https://github.com/martinbudden/betaflight/blob/master/docs/USB%20Flashing.md) and then follow this [tutorial](https://youtu.be/Gh-KxmzFiqA).

#### Apply our Parameters
Some of the [parameters](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/master/bridges/sbus_bridge/parameters/default.yaml) set in the SBUS bridge need to correspond to the settings made on the flight controller in the Betaflight Firmware.
We provide the Betaflight parameters that should be used together with the default settings of the SBUS bridge.
To apply these parameters, connect your flight controller to your computer with an USB cable, then start the Betaflight Configurator and press `Connect` in the top right corner.
Then navigate to the `CLI` tab which should bring you to the following view:

[[https://github.com/uzh-rpg/rpg_quadrotor_control/wiki/images/betaflight_configurator.png|alt=betaflight_configurator]]

Then copy all the text from the [parameter file we provide](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/master/bridges/sbus_bridge/fc_settings/lumenier_f4_aio_betaflight_rpg.txt) with the SBUS bridge, paste it into the command line in the `CLI` tab of the Betaflight Configurator and hit `Enter`.
Wait until all the parameters are set, then type `save` into the command line and hit `Enter`.
The flight controller will reboot and should be set up to be used with the SBUS bridge.
Note that the most important settings for working smoothly with our SBUS bridge are the rate curves which determine how SBUS commands are translated into body-rate commands in the firmware.
These curves are set by parameters as described above but can still be inspected in the `PID Tuning` tab in the Betaflight Configurator.
We require these curves to be linear and the respective maximum values to correspond to the the `max_roll_rate`, `max_pitch_rate`, and `max_yaw_rate` parameters set in the [SBUS bridge parameters](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/master/bridges/sbus_bridge/parameters/default.yaml) as indicated in the image below:

[[https://github.com/uzh-rpg/rpg_quadrotor_control/wiki/images/betaflight_rate_settings.png|alt=betaflight_rate_settings]]


If everything is connected as described in our [[wiring guide|SBUS-Wiring]], you should also be able to monitor what the SBUS bridge is sending by navigating to the `Receiver` tab in the Betaflight Configurator once the SBUS bridge is running.

#### Data Logging
Betaflight is able to log flight data which might help you for debugging and filter tuning etc.
To analyse flight data you may use the [Blackbox Log Viewer](https://github.com/betaflight/blackbox-log-viewer) which you can install by following their instructions. 
An example on how to log data, analyse it, and tune filters accordingly can be found in this [tutorial](https://youtu.be/iUASxYf-6sg). 
We recommend doing such a filter tuning once you build a new quadrotor.