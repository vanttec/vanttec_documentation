AITSMC Node
===========

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2027-01-02

.. contents::
  :depth: 2
  :local:


Overview
--------

The AITSMC node is a low-level controller that was already in use on the boat before the current team. It implements an adaptive integral terminal sliding mode controller (AITSMC): from a surge velocity setpoint and a heading setpoint it computes a surge force :math:`T_x` and a yaw moment :math:`T_z` using a model of the boat, and converts them into the commands of the left and right thrusters. The theory and the publications behind this controller are summarized in :doc:`usv_software_control_aitsmc`.

The node was inherited from previous generations of the team. This page describes what the current code does, including the parts that differ from the published controller.

* Package: ``usv_control``
* Executable: ``aitsmc_new_node`` (ROS node name: ``AITSMC_Node``)
* Source: ``src/usv_control/src/aitsmc_new_node.cpp`` (ROS node) and ``src/usv_control/libs/usv_libs/src/control/AITSMC_NEW.cpp`` (controller, in the ``usv_libs`` submodule)

.. warning::

   ``aitsmc_new_node`` and ``classic_pid_node`` publish to the same thruster topics. Never run both at the same time.


Interfaces
----------

The topic names below are the ones in the code. Without remappings, the node receives ``/setpoint/heading`` and ``/setpoint/velocity`` from ``los_steering_node``. This is how :doc:`los_aitsmc_launch.py <usv_software_control_launch_los_aitsmc>` starts it. :doc:`aitsmc_launch.py <usv_software_control_launch_aitsmc>`, for the joystick, remaps them to ``/guidance/desired_*``, like the older launch files that are not in use.

Subscribed topics
*****************

.. list-table::
   :header-rows: 1
   :widths: 27 28 45

   * - Topic
     - Type
     - Usage
   * - ``setpoint/velocity``
     - ``std_msgs/Float64``
     - Desired surge velocity :math:`u_d` [m/s].
   * - ``setpoint/heading``
     - ``std_msgs/Float64``
     - Desired heading :math:`\psi_d` [rad], NED.
   * - ``setpoint/angular_velocity``
     - ``std_msgs/Float64``
     - Desired yaw rate. Received but **not used** by the controller.
   * - ``usv/state/pose``
     - ``geometry_msgs/Pose2D``
     - Heading :math:`\psi` (``theta``) [rad].
   * - ``usv/state/velocity``
     - ``geometry_msgs/Vector3``
     - Surge :math:`u` (``x``), sway :math:`v` (``y``) [m/s] and yaw rate :math:`r` (``z``) [rad/s].
   * - ``usv/op_mode``
     - ``std_msgs/UInt16``
     - Operation mode. Only subscribed when ``reset_on_mode_change`` is ``true``. See `Known Limitations`_.

Published topics
****************

All topics are published every 10 ms (100 Hz).

.. list-table::
   :header-rows: 1
   :widths: 27 28 45

   * - Topic
     - Type
     - Content
   * - ``usv/left_thruster`` / ``usv/right_thruster``
     - ``std_msgs/Float64``
     - Thruster commands (port / starboard), clipped to :math:`[-60, 73]`.
   * - ``debug/Tx`` / ``debug/Tz``
     - ``std_msgs/Float64``
     - Surge force :math:`T_x` and yaw moment :math:`T_z` before mixing.
   * - ``debug/speed_error`` / ``debug/heading_error``
     - ``std_msgs/Float64``
     - :math:`e_u` and :math:`e_\psi`.
   * - ``debug/speed_sigma`` / ``debug/heading_sigma``
     - ``std_msgs/Float64``
     - Sliding surfaces :math:`s_u` and :math:`s_\psi`.
   * - ``debug/speed_gain`` / ``debug/heading_gain``
     - ``std_msgs/Float64``
     - Adaptive gains :math:`K_u` and :math:`K_\psi`.
   * - ``debug/heading_i_error``
     - ``std_msgs/Float64``
     - :math:`\dot e_{i,\psi}`, the integrand of the heading integral (not the integral itself).
   * - ``debug/heading_dot_error``
     - ``std_msgs/Float64``
     - Always ``0.0``: the value is never filled in the controller.

.. admonition:: TODO

   [VERIFICAR] The units and range of the thruster commands do not match the CAN interface: this node clips to :math:`[-60, 73]`, while ``usv_can`` (``individual_thrusters_node``) treats :math:`[-30, 36.5]` as the full range and saturates anything outside it. ``AITSMC_NEW.cpp:186-187``

.. _aitsmc-parameters:

Parameters
**********

All parameters are ``double`` (except ``reset_on_mode_change``) and are read once at startup. Several of them are declared but have no effect in the current code.

.. list-table::
   :header-rows: 1
   :widths: 27 18 55

   * - Parameter
     - Default
     - Effect
   * - ``k_alpha_u`` / ``k_alpha_psi``
     - ``0.5`` / ``0.5``
     - Growth rate of the adaptive gains (:math:`k_\alpha`).
   * - ``k_beta_u`` / ``k_beta_psi``
     - ``0.5`` / ``0.5``
     - Decay rate of the adaptive gains (:math:`k_\beta`).
   * - ``epsilon_u`` / ``epsilon_psi``
     - ``0.1`` / ``0.1``
     - Weight of the linear term of the control action (:math:`\varepsilon`).
   * - ``q_u``, ``p_u`` / ``q_psi``, ``p_psi``
     - ``3``, ``5``
     - Exponent :math:`q/p` of the terminal integral term.
   * - ``state_timeout``
     - ``0.5``
     - Maximum age of the pose and the velocity [s]. See `Failure Behavior`_.
   * - ``setpoint_timeout``
     - ``1.0``
     - Maximum age of the heading and velocity setpoints [s]. See `Failure Behavior`_.
   * - ``k_u`` / ``k_psi``
     - ``0.1`` / ``0.1``
     - **No effect.** Never read by the controller.
   * - ``tc_u`` / ``tc_psi``
     - ``2.0`` / ``2.0``
     - **No effect.** Used to compute :math:`\alpha`, which is then overwritten with fixed values.
   * - ``adaptive``
     - ``1.0``
     - **No effect.** Both branches that read it do the same, and the gains always adapt.
   * - ``reset_on_mode_change``
     - ``true``
     - Subscribes to ``usv/op_mode``. The reset it triggers does nothing.

The launch files take these values from :doc:`config/aitsmc_new.yaml <usv_software_control_config_controllers>`, which has the same values as the defaults of the code. The parameters without effect are left out of the file.

.. admonition:: TODO

   [FALTA] ``k_u``, ``k_psi``, ``tc_u``, ``tc_psi`` and ``adaptive`` have no effect, and :math:`\alpha_u`, :math:`\alpha_\psi`, :math:`\beta_\psi` are hardcoded. Either remove those parameters or make the hardcoded values parameters. ``AITSMC_NEW.cpp:95-103, 131``


Working Principle
-----------------

Every 10 ms the node checks the age of its inputs (see `Failure Behavior`_), builds the state and the setpoint from the last received messages and calls the controller. The controller computes the two errors, two sliding surfaces, two adaptive gains and the forces :math:`T_x` and :math:`T_z`, and mixes them into the thrusters. Every integral uses the trapezoidal rule with a fixed step :math:`h = 0.01` s.

Boat model
**********

The controller cancels the known dynamics of the boat (feedback linearization). The surge and yaw dynamics are written as :math:`\dot u = f_u + g_u T_x` and :math:`\dot r = f_\psi + g_\psi T_z`, with:

.. math::

   f_u = \frac{(m - Y_{\dot v})\, v r + X_{u|u|}\, |u| u + X_u u}{m - X_{\dot u}}, \qquad g_u = \frac{1}{m' - X_{\dot u}}

.. math::

   f_\psi = \frac{(Y_{\dot v} - X_{\dot u})\, u v + N_{r|r|}\, |r| r + N_r r}{I_z - N_{\dot r}}, \qquad g_\psi = \frac{1}{I_z - N_{\dot r}}

The coefficients come from the model of the previous VantTec boat (``USVModel::getBarcolomeo`` in ``datatypes.h``): :math:`X_{\dot u} = -2.25`, :math:`Y_{\dot v} = -23.13`, :math:`N_{\dot r} = -2.79`, :math:`N_{r|r|} = -3.49`, :math:`I_z = 4.1`. The damping depends on the speed:

* :math:`|u| \leq 1.2` m/s: :math:`X_u = -25`, :math:`X_{u|u|} = 0`.
* :math:`|u| > 1.2` m/s: :math:`X_u = 64.55`, :math:`X_{u|u|} = -70.92`.
* :math:`N_r = -0.52 \sqrt{u^2 + v^2}`.

.. admonition:: TODO

   [VERIFICAR] Two different masses are used: :math:`f_u` uses :math:`m = 40` kg (member of ``AITSMC_NEW``), while :math:`g_u` uses :math:`m' = 30` kg (from ``USVModel``). The mixing also uses the member values :math:`B = 0.41` and :math:`c = 1`, not :math:`c = 0.78` from ``USVModel``. The model is the one of the previous boat, not of the current hull. ``AITSMC_NEW.h:54-57``, ``datatypes.h:32-35``

Errors
******

.. math::

   e_u = u_d - u, \qquad e_\psi = \operatorname{wrap}_{[-\pi, \pi)}(\psi_d - \psi), \qquad \dot e_\psi = -r

The heading error is wrapped so that the boat turns the short way. :math:`\dot e_\psi = \dot\psi_d - r` with :math:`\dot\psi_d = 0`, because the desired yaw rate is not passed to the controller.

Terminal integral
*****************

Each error has an integral term with a fractional power, which makes the convergence finite-time near zero:

.. math::

   \dot e_i = \operatorname{sign}(e)\, |e|^{q/p}, \qquad e_i = \int \dot e_i\, dt

With :math:`q/p = 3/5`, small errors are amplified relative to a linear integral.

Sliding surfaces
****************

.. math::

   s_u = e_u + \alpha_u\, e_{i,u}

.. math::

   s_\psi = \dot e_\psi + \beta_\psi\, e_\psi + \alpha_\psi\, e_{i,\psi}

The heading surface is second order (it includes :math:`\dot e_\psi`) because the heading is controlled through the yaw moment, two integrations away. The constants are fixed in the code: :math:`\alpha_u = 10^{-4}`, :math:`\alpha_\psi = 0.01`, :math:`\beta_\psi = 10`. Because :math:`\alpha_u` is so small, :math:`e_{i,u}` changes very slowly: whatever value it takes at initialization (see `Initialization`_) stays in :math:`s_u` for a long time.

Adaptive gains
**************

The gain :math:`K` of each channel grows with the distance to the surface and decays with its own square:

.. math::

   \dot K = \sqrt{k_\alpha}\, \sqrt{|s|} - \sqrt{k_\beta}\, K^2

so it rises while the boat is away from the surface and settles at :math:`K = \left(k_\alpha |s| / k_\beta\right)^{1/4}` for a constant :math:`s`.

Control law
***********

The robust term drives the state to the surface:

.. math::

   u_a = -K \sqrt{|s|}\, \operatorname{sign}(s) - K \varepsilon\, s

and the forces cancel the model and add the robust term:

.. math::

   T_x = \frac{\dot u_d + \alpha_u \dot e_{i,u} - f_u - u_{a,u}}{g_u}

.. math::

   T_z = \frac{\dot r_d + \beta_\psi \dot e_\psi + \alpha_\psi \dot e_{i,\psi} - f_\psi - u_{a,\psi}}{g_\psi}

with :math:`\dot u_d = \dot r_d = 0` (fixed in the node).

Thrust mixing
*************

With :math:`B = 0.41` m the distance between thrusters and :math:`c = 1` a correction factor, the left (port) and right (starboard) commands are:

.. math::

   T_L = \frac{T_x}{2} + \frac{T_z}{B}, \qquad T_R = \frac{T_x}{2c} - \frac{T_z}{B c}

Each command is clipped to :math:`[-60, 73]` and published as ``usv/left_thruster`` and ``usv/right_thruster``.

Initialization
**************

* **First cycle:** the outputs are ``0.0`` and the adaptive gains are set to ``0``. The integrals are set to :math:`-e/\alpha` with :math:`\alpha = 0` (division by zero), which is harmless because they are overwritten on the next cycle (``AITSMC_NEW.cpp:173-176``).
* **Second cycle:** :math:`\alpha_u`, :math:`\alpha_\psi`, :math:`\beta_\psi` take their fixed values and the integrals are set to :math:`e_i = -e_0/\alpha`, so that the integral terms cancel the initial errors: :math:`s_u = 0` and :math:`s_\psi = \dot e_\psi + (\beta_\psi - 1)\, e_\psi`.

The node runs these two cycles in its constructor, with the state and the setpoints at zero, so :math:`e_0 = 0` and the integrals start at zero. Otherwise, a node restarted with the boat moving could take the real error as :math:`e_0`, and :math:`\alpha_u` is so small that the speed error would stay for hours. In simulation this happened in 1 of 3 restarts (110 % of the previous speed), and in none of 3 after the change.

Until the first ``setpoint/heading`` arrives, :math:`\psi_d` follows the current heading. :math:`u_d` starts at ``0.0``.

The initialization state is a ``static`` variable inside ``AITSMC_NEW::update`` (``AITSMC_NEW.cpp:89``): it happens **once per process**, not once per controller, and cannot be repeated without restarting the node.


Failure Behavior
----------------

The node saves the time when each input arrives. If one of them is too old, or has not arrived yet, it publishes ``0.0`` on both thrusters, skips the controller (the integrals and the adaptive gains stay frozen) and logs a warning at most once every 2 s. When the data comes back, the controller resumes by itself.

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Situation
     - Behavior
   * - No pose or velocity for ``state_timeout`` (0.5 s), or none received yet
     - Thrusters at ``0.0``. Warning: ``Thrusters at 0: state timeout``.
   * - No heading or velocity setpoint for ``setpoint_timeout`` (1.0 s), or none received yet
     - Thrusters at ``0.0``. Warning: ``Thrusters at 0: setpoint timeout``.
   * - Mode changes to autonomous
     - ``reset_controller()`` is called, but it is empty. If the first mode received is autonomous, it also counts as a change.

With the thrusters at ``0.0`` the boat does not brake: in simulation it advanced 1.2 to 1.4 m more. The times are measured with a monotonic clock, in real time, not in simulation time.

.. note::

   Anything that drives this node must publish **both** setpoints at least once per second. ``los_steering_node`` and the joystick do. A keyboard that publishes only when a key is pressed stops the boat 1 s after the last key.


Usage
-----

With the guidance, and the gains of ``config/aitsmc_new.yaml`` (see :doc:`usv_software_control_launch_los_aitsmc`):

.. code-block:: bash

   ros2 launch usv_control los_aitsmc_launch.py

Alone, with the default gains of the code:

.. code-block:: bash

   ros2 run usv_control aitsmc_new_node

Started this way it is also connected to ``los_steering_node``. To pass other gains, add them with ``--ros-args -p <name>:=<value>``.

At startup the node logs once the gains it is using (``AITSMC started | u: epsilon ..., k_alpha ..., k_beta ... | psi: ...``). Check them after editing the YAML: if the top key of the file does not match the name of the node, ROS 2 ignores the file without any warning.

To drive it with a joystick, see :doc:`usv_software_control_launch_aitsmc`.


Verification
------------

.. code-block:: bash

   ros2 topic hz /usv/left_thruster
   ros2 topic echo /debug/heading_error

* The thruster topics must be published at 100 Hz.
* With a heading setpoint to starboard (:math:`0 < \psi_d - \psi < \pi`), ``debug/heading_error`` must be positive and ``usv/left_thruster`` larger than ``usv/right_thruster``.
* ``debug/speed_gain`` and ``debug/heading_gain`` must stay bounded. A gain that keeps growing means that the boat cannot reach the surface (saturated thrusters or a wrong sign).


Known Limitations
-----------------

* **No reset.** ``reset_on_mode_change`` subscribes to ``usv/op_mode``, but ``reset_controller()`` is empty, and the initialization lives in a ``static`` variable. According to ``usv_can/launch/can_launch.py``, the CAN interface publishes the mode on ``/usv/telemetry/op_mode`` as ``UInt8``, not on ``usv/op_mode`` as ``UInt16``.
* **Windup outside autonomous mode.** The integrals have no limit (the clamp is commented out, ``AITSMC_NEW.cpp:81``) and the controller keeps running in manual mode, so the integrals and adaptive gains keep evolving and are never reset.
* **Fixed time step.** The integrals assume exactly 10 ms per cycle. The node uses a wall-clock timer, so jitter and simulation time are not taken into account.
* **Model of the previous boat**, with two different masses. See `Boat model`_.
* **Parameters without effect.** See `Parameters`_.
