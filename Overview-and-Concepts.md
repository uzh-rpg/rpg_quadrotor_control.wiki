## Nomenclature
* **High-Level Control:** We call a controller that takes a state estimate and a reference state to control the position and velocity of a quadrotor high-level controller. In our framework this is the [position controller](https://github.com/uzh-rpg/rpg_quadrotor_control/tree/master/control/position_controller) which outputs so called [control commands](https://github.com/uzh-rpg/rpg_quadrotor_common/blob/master/quadrotor_common/include/quadrotor_common/control_command.h).
* **Low-Level Control:** The low-level controller receives the control commands from the high-level controller through a so called bridge and controls either body rates or attitude. In our case this is implemented in the [[Betaflight Firmware|Betaflight-Firmware]].
* **Autopilot:** The [autopilot](https://github.com/uzh-rpg/rpg_quadrotor_control/tree/master/control/autopilot) contains a [position controller](https://github.com/uzh-rpg/rpg_quadrotor_control/tree/master/control/position_controller) and a state machine and executes whatever the user requests form the quadrotor, such as going to a pose or executing a trajectory, etc.
* **Bridge:** A bridge is the interface between the autopilot and a low-level controller. In our framework, the [[SBUS bridge|SBUS-Bridge-Overview]] is the interface that takes [control command messages](https://github.com/uzh-rpg/rpg_quadrotor_common/blob/master/quadrotor_msgs/msg/ControlCommand.msg) from the autopilot and communicates them as SBUS messages to an FPV flight controller which runs a low-level controller in its [[Betaflight Firmware|Betaflight-Firmware]].

## State Estimate

* message type
* distinction in autopilot behavior based on frame id

## Autopilot

As the name suggests, the [autopilot](https://github.com/uzh-rpg/rpg_quadrotor_control/tree/master/control/autopilot) controls a quadrotor for you and accepts various user inputs.
It contains a state machine that switches [states](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/master/control/autopilot/include/autopilot/autopilot_states.h) depending on the action it should execute.
It will not allow you to switch between different command inputs in an unsafe way, e.g. it rejects any other commands while it is executing a trajectory.
The autopilot contains a [position controller](https://github.com/uzh-rpg/rpg_quadrotor_control/tree/master/control/position_controller) which implements the methods presented in our [RA-L 18 paper](http://rpg.ifi.uzh.ch/docs/RAL18_Faessler.pdf).

#### Subscribed Topics

* autopilot/state_estimate ([nav_msgs/Odometry](http://docs.ros.org/api/nav_msgs/html/msg/Odometry.html))
* low_level_feedback ([quadrotor_msgs/LowLevelFeedback](https://github.com/uzh-rpg/rpg_quadrotor_common/blob/master/quadrotor_msgs/msg/LowLevelFeedback.msg))
* autopilot/pose_command ([geometry_msgs/PoseStamped](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html))
* autopilot/velocity_command ([geometry_msgs/TwistStamped](http://docs.ros.org/api/geometry_msgs/html/msg/TwistStamped.html))
* autopilot/reference_state ([quadrotor_msgs/TrajectoryPoint](https://github.com/uzh-rpg/rpg_quadrotor_common/blob/master/quadrotor_msgs/msg/TrajectoryPoint.msg))
* autopilot/trajectory ([quadrotor_msgs/Trajectory](https://github.com/uzh-rpg/rpg_quadrotor_common/blob/master/quadrotor_msgs/msg/Trajectory.msg))
* autopilot/control_command_input ([quadrotor_msgs/ControlCommand](https://github.com/uzh-rpg/rpg_quadrotor_common/blob/master/quadrotor_msgs/msg/ControlCommand.msg))
* autopilot/start ([std_msgs/Empty](http://docs.ros.org/api/std_msgs/html/msg/Empty.html))
* autopilot/force_hover ([std_msgs/Empty](http://docs.ros.org/api/std_msgs/html/msg/Empty.html))
* autopilot/land ([std_msgs/Empty](http://docs.ros.org/api/std_msgs/html/msg/Empty.html))
* autopilot/off ([std_msgs/Empty](http://docs.ros.org/api/std_msgs/html/msg/Empty.html))

#### Published Topics

* control_command ([quadrotor_msgs/ControlCommand](https://github.com/uzh-rpg/rpg_quadrotor_common/blob/master/quadrotor_msgs/msg/ControlCommand.msg))

  Control command that is sent to the bridge.

* autopilot/feedback ([quadrotor_msgs/AutopilotFeedback](https://github.com/uzh-rpg/rpg_quadrotor_common/blob/master/quadrotor_msgs/msg/AutopilotFeedback.msg))

  Feedback message that is e.g. subscribed to by the [quadrotor gui](https://github.com/uzh-rpg/rpg_quadrotor_control/tree/master/gui/rqt_quad_gui) to display feedback as described in [[Basic Usage|Basic-Usage]].

#### Good to Know
  * Triggered on state estimate (needs to be throttled, careful with topic throttler)
  * How trajectory is interpolated
  * command feed through is disabled by default

## Autopilot Helper

The [autopilot helper](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/master/control/autopilot/include/autopilot/autopilot_helper.h) is a class that should be used for **any** interaction of a custom node with the autopilot.
It contains a subscriber to the [autopilot feedback](https://github.com/uzh-rpg/rpg_quadrotor_common/blob/master/quadrotor_msgs/msg/AutopilotFeedback.msg) and publishers to all the topics the autopilot subscribes to.
The autopilot helper provides methods to get basically any information that is contained in the [autopilot feedback message](https://github.com/uzh-rpg/rpg_quadrotor_common/blob/master/quadrotor_msgs/msg/AutopilotFeedback.msg) and it provides methods to send any kind of command that the autopilot accepts, such as velocity commands, pose commands, trajectories etc.

Check out our [integration test](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/master/test/rpg_quadrotor_integration_test/src/rpg_quadrotor_integration_test.cpp) for examples how the autopilot helper can be used.

## Bridge

A bridge is the interface that communicates control commands from the autopilot to the low level controller, such as our [[SBUS bridge|SBUS-Bridge-Overview]] that communicates with an FPV flight controller.
The interaction with the bridge happens to through ROS topics with the following conventions:

#### Subscribed Topics

* bridge/arm ([std_msgs/Bool](http://docs.ros.org/api/std_msgs/html/msg/Bool.html))

    In order to be allowed to forward control commands to the low-level controller, a bridge needs to once receive a boolean which is true on this topic.

* control_command ([quadrotor_msgs/ControlCommand](https://github.com/uzh-rpg/rpg_quadrotor_common/blob/master/quadrotor_msgs/msg/ControlCommand.msg))

  These are the control commands published by the autopilot.

* battery_voltage ([std_msgs/Float32](http://docs.ros.org/api/std_msgs/html/msg/Float32.html))

  The bridge should receive the measured battery voltage on this topic as a float value. In our case this is published by our [voltage reader](https://github.com/uzh-rpg/rpg_single_board_io/blob/master/include/rpg_single_board_io/voltage_reader.h) in case of measuring the battery voltage by an ADC on an onboard single board computer.

#### Published Topics

* low_level_feedback ([quadrotor_msgs/LowLevelFeedback](https://github.com/uzh-rpg/rpg_quadrotor_common/blob/master/quadrotor_msgs/msg/LowLevelFeedback.msg))

  This message contains all relevant feedback from the low level controller. It is also subscribed to by the autopilot and later contained in the [autopilot feedback message](https://github.com/uzh-rpg/rpg_quadrotor_common/blob/master/quadrotor_msgs/msg/AutopilotFeedback.msg) published by the autopilot.

Additionally, the SBUS bridge publishes the received SBUS commands from an RC receiver but they are only used as potential feedback and are not required by our framework.
If you implement your own bridge, **obey these conventions** to ensure compatibility with our framework.

## Trajectory Generation Framework

We provide a small [trajectory generation framework](https://github.com/uzh-rpg/rpg_quadrotor_control/tree/master/trajectory_planning), which is mostly used to generate polynomial trajectories.
It is in a state where it should be re-implemented form scratch but ain't nobody got time for this?
If you do, send me a pull request.

To generate trajectories, us the [trajectory generation helpers](https://github.com/uzh-rpg/rpg_quadrotor_control/tree/master/trajectory_planning/trajectory_generation_helper) which return sampled trajectories as [trajectory objects](https://github.com/uzh-rpg/rpg_quadrotor_common/blob/master/quadrotor_common/include/quadrotor_common/trajectory.h).
These can then e.g. directly be sent to the autopilot by calling the autopilot helper's [sendTrajectory](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/master/control/autopilot/include/autopilot/autopilot_helper.h) method.
Additionally to polynomials, the helpers allow you to design [circle trajectories](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/master/trajectory_planning/trajectory_generation_helper/include/trajectory_generation_helper/circle_trajectory_helper.h) (check out its [implementation](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/master/trajectory_planning/trajectory_generation_helper/src/circle_trajectory_helper.cpp) for explanations of the parameters).
Both of these trajectory helpers do not fill the orientation and heading fields of the sampled [trajectory points](https://github.com/uzh-rpg/rpg_quadrotor_common/blob/master/quadrotor_common/include/quadrotor_common/trajectory_point.h)!
You can add a heading trajectory to an existing trajectory object with the [heading trajectory helper](https://github.com/uzh-rpg/rpg_quadrotor_control/blob/master/trajectory_planning/trajectory_generation_helper/include/trajectory_generation_helper/heading_trajectory_helper.h). 

## Manual flight assistant

The [manual flight assistant](https://github.com/uzh-rpg/rpg_quadrotor_control/tree/master/utils/manual_flight_assistant) receives inputs from a joypad or a remote control to command the autopilot with velocity commands as described in [[Basic Usage|Basic-Usage]].

#### Subscribed Topics

* joy ([sensor_msgs/Joy](http://docs.ros.org/api/sensor_msgs/html/msg/Joy.html))

  Published by a [joy node](http://wiki.ros.org/joy) and used to manually command velocities to the quadrotor.

* received_sbus_message ([sbus_bridge/SbusRosMessage]())

  Published by the [[SBUS bridge|SBUS-Bridge-Overview]] and can be used to command the quadrotor as with a joypad with a remote control.

#### Published Topics

  * autopilot/start ([std_msgs/Empty](http://docs.ros.org/api/std_msgs/html/msg/Empty.html))

  Sends a start command to the autopilot. (Mapped as described in [[Basic Usage|Basic-Usage]])

  * autopilot/land ([std_msgs/Empty](http://docs.ros.org/api/std_msgs/html/msg/Empty.html))

  Sends a land command to the autopilot. (Mapped as described in [[Basic Usage|Basic-Usage]])

  * autopilot/velocity_command ([geometry_msgs/TwistStamped](http://docs.ros.org/api/geometry_msgs/html/msg/TwistStamped.html))

  Sends velocity commands to the autopilot.