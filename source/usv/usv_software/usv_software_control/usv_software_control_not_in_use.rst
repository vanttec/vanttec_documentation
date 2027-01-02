Not in Use
==========

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2027-01-02

.. contents::
  :depth: 2
  :local:


Overview
--------

``usv_control`` keeps many nodes, launch files and scripts from previous generations of the team that are not used on the boat today. This page is a catalog: for each element, what it does and how it connects to the rest, read from the code. It is meant to help decide whether something is worth recovering. If an element becomes useful again, it gets its own page like the elements :doc:`in use <usv_software_control_package>`.

Every node below is compiled with the package, except ``mpc_node``. Nothing here has been tested by the current team.


Low-level controllers
---------------------

All of them publish ``usv/left_thruster`` and ``usv/right_thruster``, like the controllers in use. Only one controller can run at a time.

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * - Executable
     - What it does
     - Inputs
   * - ``aitsmc_node``
     - Previous version of the :doc:`AITSMC <usv_software_control_aitsmc_new>`, with a first-order sliding surface that controls the **yaw rate** instead of the heading (``control/AITSMC.cpp`` in ``usv_libs``). Runs at 100 Hz.
     - ``setpoint/velocity``, ``setpoint/angular_velocity``, ``usv/state/pose``, ``usv/state/velocity``, ``usv/op_mode``
   * - ``asmc_node``
     - Adaptive sliding mode controller (``control/ASMC.cpp``), the predecessor of AITSMC. Also has a *pivot* setpoint (``setpoint/pivot``). It only drives the thrusters in autonomous mode (``usv/op_mode == 0``) and while ``usv/waypoint/arrived`` is ``false``, and recreates the controller when the mode switches to autonomous. ``waypoint_handler_node`` publishes its arrival on ``/usv/wp_arrived``, not on ``usv/waypoint/arrived``. Runs at 100 Hz.
     - ``setpoint/velocity``, ``setpoint/heading``, ``setpoint/pivot``, ``usv/state/pose``, ``usv/state/velocity``, ``usv/waypoint/arrived``, ``usv/op_mode``
   * - ``pid_node``
     - PID on heading and velocity with the structure of ``aitsmc_new_node`` (same debug topics, same mode subscription), using ``control/PID.cpp``. It is not the :doc:`classic PID <usv_software_control_classic_pid>` written by the current team. Runs at 100 Hz.
     - ``setpoint/velocity``, ``setpoint/heading``, ``setpoint/angular_velocity``, ``usv/state/pose``, ``usv/state/velocity``, ``usv/op_mode``


Guidance and path generation
----------------------------

.. list-table::
   :header-rows: 1
   :widths: 22 43 35

   * - Executable
     - What it does
     - Topics
   * - ``los_node``
     - Line-of-sight guidance over a cubic spline: evaluates the spline published by ``spline_publisher_node`` and outputs heading and velocity setpoints. 10 Hz.
     - In: ``/usv/state/odom``, ``/mpc/spline_params``, ``/mpc/spline_t``, ``/mpc/spline_t_la``. Out: ``/guidance/desired_heading``, ``/guidance/desired_velocity``, ``/usv/current_path_ref``
   * - ``waypoint_handler_node``
     - Receives a list of goals and builds a smooth path between them with Bézier curves, choosing the next point at a lookahead distance. Behavior tuned per mission id. Does not avoid obstacles. 100 Hz.
     - In: ``/usv/state/pose``, ``/usv/goals``, ``/usv/mission/id``. Out: ``/usv/path_to_follow``, ``/usv/current_path_ref``, ``/usv/wp_arrived``, ``/goals_markers``
   * - ``a_star_avoidance_node``
     - Earlier A* planner over a grid of obstacle cells, using the ``libs/a-star`` submodule. Replaced by the :doc:`A* planner <usv_software_control_a_star_planner>`. 10 Hz.
     - In: ``/usv/state/pose``, ``/usv/obstacle_margins_map``, ``/usv/goals``. Out: ``/usv/path_to_follow``
   * - ``spline_publisher_node``
     - Builds a Catmull-Rom spline through the mission goals (``src/utils/CatmulRom``) and publishes its parameters for ``mpc_node`` and ``los_node``. 10 Hz.
     - In: ``/usv/goals/pose_array``, ``/usv/state/odom``, ``/goal_pose``, ``/goal_to``, ``/goal_from``. Out: ``/usv/path_ref``, ``/mpc/spline_*``, markers
   * - ``path_publisher_node``
     - Test path generator: straight line, sine or zigzag, configured by ``config/path_config.yaml``. 50 Hz.
     - In: ``/usv/state/pose``, ``/usv/mission/id``. Out: ``/usv/path_to_follow``, ``/usv/current_path_ref``


Model predictive control
------------------------

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - Element
     - What it is
   * - ``mpc_node``
     - Nonlinear MPC that follows the spline of ``spline_publisher_node`` and avoids the nearest obstacles (``/obj_n_nearest_list``), solved with acados (``scripts/acados/`` generates the solver). Publishes the thrusters and ``/guidance/desired_*``, plus solution debug topics. Weights in ``config/weights.yaml``. **Not compiled**: it is commented out in ``CMakeLists.txt`` because it requires acados. Installation guides: :doc:`mpc_acados/mpc_acados`.
   * - ``src/deprecated/``
     - Two older versions of ``mpc_node``, with fatrop/rockit (Nov 2024) and fatrop (Sep 2025). Not compiled.
   * - ``scripts/acados/``
     - ``asv_dynamics.py`` (boat model) and ``asv_mpc.py`` (problem definition and solver generation).
   * - ``scripts/deprecated/``
     - Problem definitions for the fatrop and rockit versions.
   * - ``libs/fatrop``, ``libs/rockit``
     - Optimization libraries (submodules) used by the deprecated versions.


Simulation
----------

.. list-table::
   :header-rows: 1
   :widths: 22 43 35

   * - Executable
     - What it does
     - Topics
   * - ``dynamic_model_node``
     - 3-DOF dynamic model of the boat (``model/dynamic_model.cpp`` in ``usv_libs``). Closes the loop with any controller without Gazebo. A thruster silent for 200 ms is set to zero. The random thrust disturbance is multiplied by ``0``, so it is disabled. 100 Hz.
     - In: ``usv/left_thruster``, ``usv/right_thruster``, ``/initialpose``. Out: ``usv/state/pose``, ``usv/state/velocity``, ``/usv/state/odom``, ``/usv/disturbances``, ``usv/pose_path``
   * - ``kinematic_model_node``
     - Kinematic model: integrates velocity and yaw rate setpoints with a first-order response. 100 Hz.
     - In: ``input/velocity``, ``input/angular_velocity``. Out: ``output/pose``, ``output/vel``, ``output/odom``
   * - ``usv_tf2_broadcaster_node``
     - Publishes the ``world → <usv_name>`` transform from ``/<usv_name>/state/pose`` and the path followed by the boat.
     - In: ``/usv/state/pose``. Out: TF, ``usv/pose_path``


Launch files
------------

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - File
     - What it starts
   * - ``usv_control_launch.py``
     - Only ``aitsmc_new_node`` is active. Everything else (MPC, waypoint handler, models, SBG, CAN, teleop, RViz, Foxglove) is commented out.
   * - ``all_launch.py``
     - ``aitsmc_new_node``, ``usv_control``'s own ``sbg_launch.py``, a ``can_launch.py`` and the vision launch. The CAN launch is looked up in ``usv_control/launch/``, where it does not exist (it is in ``usv_can``), so the launch fails.
   * - ``sbg_launch.py``
     - SBG driver with ``config/sbg_device.yaml`` and ``imu_converter_node``. Replaced by the :doc:`localization launch files <../usv_software_localization/usv_software_localization_launch_files>`.
   * - ``pid_launch.py``
     - ``pid_node``, with the setpoints remapped to ``/guidance/desired_*``.
   * - ``control_sim_launch.py``
     - ``aitsmc_new_node`` and ``dynamic_model_node``: closed loop without Gazebo.
   * - ``aitsmc_testing_launch.py``
     - Two ``dynamic_model_node`` and two ``aitsmc_new_node`` side by side, teleop and Foxglove.
   * - ``aitsmc_nmpc_sim_launch.py``
     - Dynamic model, ``aitsmc_new_node``, ``mpc_node``, waypoint handler, mission handler, obstacles and RViz.
   * - ``gazebo_control1_launch.py``
     - Gazebo, killswitch, odometry converter, RViz and Foxglove. No node of ``usv_control``.
   * - ``gazebo_control2_launch.py``
     - ``aitsmc_new_node``, ``mpc_node``, waypoint handler, mission handler and obstacles, for Gazebo.
   * - ``mpc_launch.py``
     - ``mpc_node``, ``spline_publisher_node`` and ``mpc_gui.py``.
   * - ``obstacles_mpc_launch.py``
     - Obstacle publisher of ``usv_missions`` and ``obstacle_nearest_publisher``.
   * - ``teleop_launch.py``
     - ``teleop_can_node.py`` (the joystick node is commented out).
   * - ``test_control_shape_follower_launch.py``
     - ``path_publisher_node`` with ``config/path_config.yaml``.

``mpc_launch.py``, ``gazebo_control2_launch.py`` and ``aitsmc_nmpc_sim_launch.py`` start ``mpc_node``, which is not compiled on ``develop``, so they print a warning and fail. :doc:`mpc_acados/mpc_acados` explains how to build it.


Config files and scripts
------------------------

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - File
     - Content
   * - ``config/weights.yaml``
     - MPC weights per policy (``path_tracking``, ``speed``, ``avoidance``, ``dyn_avoidance``), tuned for Gazebo.
   * - ``config/path_config.yaml``
     - Shape of the test path of ``path_publisher_node``.
   * - ``config/sbg_device.yaml``
     - Old SBG driver configuration. The current one is :doc:`../usv_software_localization/usv_software_localization_sbg_config`.
   * - ``scripts/teleop/teleop_can_node.py``
     - Keyboard control of the thrusters: publishes ``/usv/left_thruster`` and ``/usv/right_thruster`` directly.
   * - ``scripts/teleop/teleop_aitsmc_node.py``
     - Joystick or keyboard: publishes ``/guidance/desired_heading`` and ``/guidance/desired_velocity`` for the AITSMC.
   * - ``scripts/teleop/teleop_mpc_node.py``
     - Joystick: places goals and publishes them on ``/usv/goals`` for the MPC.
   * - ``scripts/gui/mpc_gui.py``
     - Qt window with sliders that set the MPC weights through the ``/mpc_node/set_parameters`` service.
