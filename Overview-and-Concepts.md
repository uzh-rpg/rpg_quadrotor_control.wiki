* Nomenclature: Autopilot, Bridge, Low-Level, High-Level
* Autopilot functionality
  * States (link to header)
  * Contains a position controller as described in paper (link RAL18)
  * What it can receive (commands, start, land, force hover, off)
  * Feedback messages
  * Triggered on state estimate (needs to be throttled, careful with topic throttler)
  * How trajectory is interpolated
  * command feed through is disabled by default
  * 
* Autopilot Helper functionality
* Bridge functionality
  * What it receives (arm, control command)
  * Feedback messages
* Trajectory generation framework
  * Should be re-implemented from scratch
  * Use helpers!
* Manual flight assistant