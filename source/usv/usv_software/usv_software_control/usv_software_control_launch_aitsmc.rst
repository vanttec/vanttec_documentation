AITSMC Launch
=============

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2026-12-31

.. contents::
  :depth: 2
  :local:


Overview
--------

Starts the :doc:`AITSMC node <usv_software_control_aitsmc_new>` to drive the boat with a joystick. It remaps the setpoints to the ``/guidance/desired_*`` topics, where the joystick node publishes them. It does not start the joystick, localization or the CAN interface.

To follow a path, use :doc:`usv_software_control_launch_los_aitsmc` instead.

* Package: ``usv_control``
* File: ``launch/aitsmc_launch.py``


Started nodes
-------------

.. list-table::
   :header-rows: 1
   :widths: 30 35 35

   * - Node
     - Package / executable
     - Parameter files
   * - ``AITSMC_Node``
     - ``usv_control`` / ``aitsmc_new_node``
     - ``aitsmc_new.yaml``

The launch file does not set a node name, so the node keeps the name from the code, ``AITSMC_Node``.


Arguments
---------

None.


Remappings
----------

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Node topic
     - Remapped to
   * - ``setpoint/velocity``
     - ``/guidance/desired_velocity``
   * - ``setpoint/heading``
     - ``/guidance/desired_heading``

Both topics are published by ``teleop_aitsmc_node.py``, started by ``usv_utils/launch/test_aitsmc_joy_launch.py``. With these remappings the node does **not** receive the setpoints of ``los_steering_node``.


Configuration files
-------------------

* ``config/aitsmc_new.yaml``: gains of the controller, the same ones used by ``los_aitsmc_launch.py``. See :doc:`usv_software_control_config_controllers`.


Usage
-----

With the localization node running (``usv/state/pose``, ``usv/state/velocity``), start the controller and the joystick, each one in its own terminal:

.. code-block:: bash

   ros2 launch usv_control aitsmc_launch.py
   ros2 launch usv_utils test_aitsmc_joy_launch.py

To check the remapped topics:

.. code-block:: bash

   ros2 node info /AITSMC_Node

.. warning::

   Do not run this launch file together with another controller (``classic_pid_node`` or ``los_aitsmc_launch.py``): all of them publish to ``usv/left_thruster`` and ``usv/right_thruster``.
