Classic PID Node
================

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2026-12-31

.. contents::
  :depth: 2
  :local:


Overview
--------

The classic PID node is a low-level controller for the USV. It receives a heading setpoint and a surge velocity setpoint, compares them with the state published by the :doc:`localization node <../usv_software_localization/usv_software_localization_node>`, and computes the thrust of the left and right thrusters with two independent PID controllers: one for the heading (turning thrust) and one for the surge velocity (forward thrust).

In the navigation chain, the setpoints come from ``los_steering_node``, which follows the path of the :doc:`A* planner <usv_software_control_a_star_planner>`. The thruster commands are sent to the motors by the CAN interface (``usv_can``).

* Package: ``usv_control``
* Executable: ``classic_pid_node``
* Source: ``src/usv_control/src/classic_pid_node.cpp`` (ROS node) and ``src/usv_control/libs/usv_libs/src/control/ClassicPID.cpp`` (PID, in the ``usv_libs`` submodule)

.. warning::

   ``classic_pid_node`` and ``aitsmc_new_node`` publish to the same thruster topics. Never run both at the same time.


Interfaces
----------

Subscribed topics
*****************

.. list-table::
   :header-rows: 1
   :widths: 25 30 45

   * - Topic
     - Type
     - Usage
   * - ``setpoint/heading``
     - ``std_msgs/Float64``
     - Desired heading :math:`\psi_d` [rad], NED (0 = north, positive clockwise).
   * - ``setpoint/velocity``
     - ``std_msgs/Float64``
     - Desired surge velocity :math:`u_d` [m/s].
   * - ``usv/state/pose``
     - ``geometry_msgs/Pose2D``
     - Heading :math:`\psi` (``theta``) [rad]. :math:`x` and :math:`y` are not used.
   * - ``usv/state/velocity``
     - ``geometry_msgs/Vector3``
     - Surge velocity :math:`u` (``x``) [m/s] and yaw rate :math:`r` (``z``) [rad/s].

Published topics
****************

Both topics are published on every cycle of the control loop (``rate``), also while the controller is stopped (with ``0.0``).

.. list-table::
   :header-rows: 1
   :widths: 25 30 45

   * - Topic
     - Type
     - Content
   * - ``usv/left_thruster``
     - ``std_msgs/Float64``
     - Left thruster command, in :math:`[T_{min}, T_{max}]`.
   * - ``usv/right_thruster``
     - ``std_msgs/Float64``
     - Right thruster command, in :math:`[T_{min}, T_{max}]`.

.. admonition:: TODO

   [VERIFICAR] Units of the thruster commands. ``usv_can`` (``individual_thrusters_node``) maps :math:`[-30, 36.5]` to the motor command, which suggests Newtons, but it is not stated anywhere. ``thruster_max`` here is ``36``, not ``36.5``.

Parameters
**********

All parameters are read once at startup.

.. list-table::
   :header-rows: 1
   :widths: 25 12 13 50

   * - Parameter
     - Type
     - Default
     - Description
   * - ``rate``
     - ``double``
     - ``50.0``
     - Frequency of the control loop [Hz]. If it is :math:`\leq 0`, an error is logged and ``50.0`` is used.
   * - ``kp_psi`` / ``ki_psi`` / ``kd_psi``
     - ``double``
     - ``4.0`` / ``0.0`` / ``0.0``
     - Gains of the heading PID.
   * - ``psi_out_max``
     - ``double``
     - ``16.0``
     - Saturation of the turning thrust: :math:`\tau_t \in [-\tau_{t,max}, \tau_{t,max}]`.
   * - ``kp_u`` / ``ki_u`` / ``kd_u``
     - ``double``
     - ``12.0`` / ``0.0`` / ``0.0``
     - Gains of the surge velocity PID.
   * - ``u_out_min`` / ``u_out_max``
     - ``double``
     - ``0.0`` / ``20.0``
     - Saturation of the forward thrust: :math:`\tau_f \in [\tau_{f,min}, \tau_{f,max}]`. With ``0.0`` the boat never thrusts backwards to slow down.
   * - ``thruster_min`` / ``thruster_max``
     - ``double``
     - ``-30.0`` / ``36.0``
     - Limits of each thruster command: :math:`[T_{min}, T_{max}]`.
   * - ``state_timeout``
     - ``double``
     - ``0.5``
     - Maximum age of the pose and velocity before the thrusters are set to zero [s].
   * - ``setpoint_timeout``
     - ``double``
     - ``1.0``
     - Maximum age of the heading and velocity setpoints before the thrusters are set to zero [s].

The node stops at startup with an exception if ``psi_out_max`` :math:`\leq 0`, ``u_out_min`` :math:`\geq` ``u_out_max``, ``thruster_min`` :math:`\geq` ``thruster_max``, or any of the timeouts is :math:`\leq 0`.

With the default gains (``ki`` and ``kd`` equal to ``0``), both controllers are proportional only.

.. admonition:: TODO

   [FALTA] The gains are not tuned. The defaults are a starting point: tune both controllers (including ``ki`` and ``kd``) on the boat and update the defaults.


Working Principle
-----------------

On every cycle of the loop (every :math:`1/f` seconds, with :math:`f` = ``rate``), the node checks that the state and the setpoints are recent, computes both errors, runs both PIDs, mixes their outputs into the two thrusters and publishes them.

Errors
******

The heading error is wrapped to :math:`[-\pi, \pi]`, so that the boat always turns the short way:

.. math::

   e_\psi = \operatorname{atan2}\left(\sin(\psi_d - \psi),\ \cos(\psi_d - \psi)\right)

For example, with :math:`\psi_d = 170^\circ` and :math:`\psi = -170^\circ`, the raw difference is :math:`340^\circ`, but :math:`e_\psi = -20^\circ`. In NED, :math:`e_\psi > 0` means that the boat has to turn to starboard (clockwise).

The surge velocity error is :math:`e_u = u_d - u`.

PID
***

Each controller computes, with :math:`\Delta t` the measured time since the previous cycle:

.. math::

   \tau = \operatorname{sat}\left(k_p\, e + k_i \sum e\,\Delta t + k_d\, \dot e\right)

where :math:`\operatorname{sat}` clips the output to its limits. The two controllers differ in how they obtain :math:`\dot e`:

* **Heading.** The derivative is taken from the measured yaw rate: :math:`\dot e_\psi = -r`. For a constant setpoint, :math:`\dot e_\psi = -\dot\psi = -r`. Using :math:`r` instead of differentiating :math:`e_\psi` avoids amplifying the noise of the heading, the jump of :math:`e_\psi` when it wraps around :math:`\pm\pi`, and the spike when :math:`\psi_d` changes (derivative kick). The sign is consistent because :math:`r` comes from ``usv/state/velocity`` in the FRD frame (:math:`r > 0` when turning to starboard), the same direction in which :math:`\psi` grows in NED.
* **Surge velocity.** The derivative is the finite difference of the error, :math:`\dot e_u = (e_u - e_{u,prev}) / \Delta t`. It is ``0`` on the first cycle after a reset. Unlike the heading, it has derivative kick: a step in :math:`u_d` (e.g., from ``0`` to the cruise velocity) gives a spike of :math:`k_d\,\Delta u_d/\Delta t` for one cycle. It has no effect while ``kd_u`` is ``0``.

**Anti-windup.** The integral is only updated when the output is not saturated (conditional integration). While the output is at its limit, the integral is frozen, which limits windup. It is frozen even when the error would reduce it, so it does not remove overshoot completely. With :math:`k_i = 0` the integral is never accumulated.

If :math:`\Delta t \leq 0`, only the proportional term is used and the integral is not updated.

Thrust mixing
*************

The forward thrust :math:`\tau_f` and the turning thrust :math:`\tau_t` are combined for a differential-thrust boat:

.. math::

   T_L = \tau_f + \tau_t, \qquad T_R = \tau_f - \tau_t

A positive :math:`\tau_t` pushes more on the left side and turns the bow to starboard. Each command is then clipped to :math:`[T_{min}, T_{max}]`.

With the default limits, :math:`\tau_{f,max} + \tau_{t,max} = 20 + 16 = 36 = T_{max}` and :math:`\tau_{f,min} - \tau_{t,max} = -16 > T_{min}`, so the final clipping never acts: the outputs are already bounded by the saturation of each PID.

Setpoint initialization
***********************

The thrusters stay at ``0.0`` until both ``setpoint/heading`` and ``setpoint/velocity`` have been received.


Failure Behavior
----------------

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Situation
     - Behavior
   * - No ``usv/state/pose`` or no ``usv/state/velocity`` received yet
     - Both thrusters at ``0.0``, both PIDs reset. Warning every 2 s that says which one is missing: ``Thrusters at 0, waiting for state: pose <ok|missing> | velocity <ok|missing>``.
   * - Pose or velocity older than ``state_timeout``
     - Both thrusters at ``0.0``, both PIDs reset. Warning every 2 s: ``pose_age: <s> | vel_age: <s>``. The controller resumes automatically when the state is recent again.
   * - ``setpoint/heading`` or ``setpoint/velocity`` not received yet, or older than ``setpoint_timeout``
     - Both thrusters at ``0.0``, both PIDs reset. Warning every 2 s: ``Thrusters at 0: no recent setpoints``. The controller resumes automatically when both are recent again.
   * - NaN or infinity in the state or in a setpoint
     - The message is ignored, with a warning every 2 s. If they keep coming, the corresponding timeout sets the thrusters to ``0.0``.
   * - State marked as invalid by localization
     - The controller keeps running. See the note below.

With the thrusters at ``0.0`` the boat drifts: it does not brake or hold its position.

.. note::

   The node does not check the validity of the state, by design. The localization node publishes ``usv/state/pose`` even when ``heading_valid`` is ``false``, and logs its own warning (``DATOS NO CONFIABLES``). It also keeps its last attitude if only ``/sbg/ekf_quat`` stops, so ``state_timeout`` detects that localization stopped publishing, not that its data is wrong.

While running, the node logs every 2 s the state, setpoints, errors, PID outputs and thruster commands (``psi | u | r | psi_d | u_d | e_psi | e_u | t_forward | t_turn | left | right | left_cmd | right_cmd``).


Usage
-----

With the guidance, and the gains of ``config/classic_pid.yaml`` (see :doc:`usv_software_control_launch_los_classic_pid`):

.. code-block:: bash

   ros2 launch usv_control los_classic_pid_launch.py

Alone, passing the gains as parameters:

.. code-block:: bash

   ros2 run usv_control classic_pid_node --ros-args -p kp_psi:=4.0 -p kp_u:=12.0

The localization node must be running (``usv/state/pose`` and ``usv/state/velocity``), and something must publish the setpoints, normally ``los_steering_node``. To test the controller alone, publish the setpoints by hand, each one in its own terminal. They must be published continuously (``-r 10``): with ``--once``, they expire after ``setpoint_timeout``.

.. code-block:: bash

   ros2 topic pub -r 10 /setpoint/heading std_msgs/msg/Float64 "{data: 1.57}"
   ros2 topic pub -r 10 /setpoint/velocity std_msgs/msg/Float64 "{data: 0.5}"


Verification
------------

.. code-block:: bash

   ros2 topic echo /usv/left_thruster
   ros2 topic hz /usv/right_thruster

* The thruster topics must be published at ``rate``.
* With the boat stopped, a heading setpoint to starboard (:math:`0 < \psi_d - \psi < \pi`) must give ``left > right``.
* Stopping the localization node must set both thrusters to ``0.0`` within ``state_timeout`` plus one loop period, and log the ``pose_age`` warning.
* Stopping the setpoints must set both thrusters to ``0.0`` within ``setpoint_timeout`` plus one loop period.


Known Limitations
-----------------

* **Validity of the state not checked.** See the note in `Failure Behavior`_.
* **Decoupled controllers.** Heading and velocity are controlled independently and their outputs are simply added. There is no model of the boat and no priority between turning and moving forward when a thruster saturates.
* **No reverse.** With ``u_out_min: 0.0`` the velocity controller can only push forward: the boat slows down by drag.
* **Wall timer.** The loop runs on a wall-clock timer while :math:`\Delta t` is measured with the ROS clock. In simulation with ``use_sim_time``, :math:`\Delta t` follows the simulation time, not the loop period.
* **Gains not tuned.** The default gains make both controllers proportional only. See the TODO in `Parameters`_.
* **Gains not validated.** Any value of the gains is accepted, including negative ones, which make the controller push away from the setpoint.
