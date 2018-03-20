### RPG Quadrotor GUI

### Gamepad

We are using [Logitech F710](https://www.logitechg.com/en-us/product/f710-wireless-gamepad#featuresAnchor) Gamepads to command quadrotors manually.
For the gamepad to work as intended it requires a `joy_node` and a `manual_flight_assistant` to be started as it is e.g. the case in our [basic simulation launch file](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/master/simulation/rpg_rotors_interface/launch/basics/base_quad_simulation.launch).
The gamepad needs to be set to `XInput` and then the inputs are mapped as follows:
[[https://github.com/uzh-rpg/rpg_quadrotor_control/wiki/images/gamepad.jpg|alt=gamepad]]

### Usage on Real Quadrotors

### How to use a Taranis Remote Control