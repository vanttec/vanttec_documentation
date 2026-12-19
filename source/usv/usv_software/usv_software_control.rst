Control
=======

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2026-12-17

Control turns a goal into thruster commands. On the water this is harder than on land: wind and waves push the boat constantly, the hull drifts sideways, and there is no wheel odometry, so every estimate of position and velocity comes from the IMU and GNSS. Over the years the VantTec USV has used several control strategies, some of them published and tested at RoboBoat. The ``usv_control`` package holds the planner and the controllers that close the loop today.

The navigation chain on the boat is:

.. code-block:: text

   goal --> a_star_planner_node --> los_steering_node --> classic_pid_node   --> usv_can --> thrusters
               (path)                 (heading, velocity)    or aitsmc_new_node

* The :doc:`A* planner <usv_software_control/usv_software_control_a_star_planner>` draws a collision-free path to the goal around fixed buoys, perception obstacles and the geofence.
* ``los_steering_node`` follows that path with line-of-sight guidance and outputs a heading and a surge velocity setpoint.
* A low-level controller, either the :doc:`classic PID <usv_software_control/usv_software_control_classic_pid>` or the :doc:`AITSMC <usv_software_control/usv_software_control_aitsmc_new>`, turns those setpoints into the commands of the left and right thrusters. Only one of them runs at a time.

The planner, the guidance and the controllers read the pose, heading and velocity published by the :doc:`localization <usv_software_localization>` package.

* :doc:`Package <usv_software_control/usv_software_control_package>`: contents, dependencies and how to build it.
* :doc:`Nodes <usv_software_control/usv_software_control_nodes>`: the planner and the two controllers.
* :doc:`Launch Files <usv_software_control/usv_software_control_launch_files>`: how to start them.
* :doc:`Config Files <usv_software_control/usv_software_control_config_files>`: planner configuration and site files.
* :doc:`Not in Use <usv_software_control/usv_software_control_not_in_use>`: older nodes, launch files and scripts kept in the package.
* Control strategies: :doc:`AITSMC <usv_software_control/usv_software_control_aitsmc>` (theory and publications) and :doc:`MPC with acados <usv_software_control/mpc_acados/mpc_acados>` (installation guides).

.. toctree::
   :hidden:

   ./usv_software_control/usv_software_control_package
   ./usv_software_control/usv_software_control_nodes
   ./usv_software_control/usv_software_control_launch_files
   ./usv_software_control/usv_software_control_config_files
   ./usv_software_control/usv_software_control_not_in_use
   ./usv_software_control/usv_software_control_aitsmc
   ./usv_software_control/mpc_acados/mpc_acados
