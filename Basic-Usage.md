### RPG Quadrotor GUI

We provide a quadrotor GUI which looks as follows:

[[https://github.com/uzh-rpg/rpg_quadrotor_control/wiki/images/gui.png|alt=gui]]

##### Namespace and Connecting
This gui can be launch as it is done in our [basic simulation launch file](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/0e38d344585b369704b26c03306949e66da4d9f3/simulation/rpg_rotors_interface/launch/basics/base_quad_simulation.launch#L110).
We typically give every quadrotor a unique name and launch all quadrotor related nodes in a [quad namespace](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/0e38d344585b369704b26c03306949e66da4d9f3/simulation/rpg_rotors_interface/launch/basics/base_quad_simulation.launch#L49) to avoid interference between different quadrotors.
The quadrotor namespace needs to be set in the gui but should be loaded correctly already if the nodes are launched as in the [basic simulation launch file](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/master/simulation/rpg_rotors_interface/launch/basics/base_quad_simulation.launch#L110).
If the quad namespace is correct, press the `Connect` button to have the gui connecting.

Once the GUI is connected you should see some feedback appearing below.

##### Autopilot Commands

##### Feedback


### Gamepad

We are using [Logitech F710](https://www.logitechg.com/en-us/product/f710-wireless-gamepad#featuresAnchor) Gamepads to command quadrotors manually.
For the gamepad to work as intended it requires a `joy_node` and a `manual_flight_assistant` to be started as it is e.g. the case in our [basic simulation launch file](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/master/simulation/rpg_rotors_interface/launch/basics/base_quad_simulation.launch).
The gamepad needs to be set to `XInput` and then the inputs are mapped as follows:

[[https://github.com/uzh-rpg/rpg_quadrotor_control/wiki/images/gamepad.jpg|alt=gamepad]]

### Usage on Real Quadrotors

### How to use a Taranis Remote Control