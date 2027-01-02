LOS + Classic PID Launch
========================

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2027-01-02

.. contents::
  :depth: 2
  :local:


Overview
--------

Starts the :doc:`line-of-sight guidance <usv_software_control_los_path>` together with the :doc:`classic PID <usv_software_control_classic_pid>`. The guidance turns the path of the planner into heading and velocity setpoints, and the controller turns those setpoints into thruster commands. It does not start localization, the planner or the CAN interface.

* Package: ``usv_control``
* File: ``launch/los_classic_pid_launch.py``


Started nodes
-------------

.. list-table::
   :header-rows: 1
   :widths: 30 40 30

   * - Node
     - Package / executable
     - Parameter files
   * - ``los_steering_node``
     - ``usv_control`` / ``los_steering_node``
     - None (defaults of the code)
   * - ``classic_pid_node``
     - ``usv_control`` / ``classic_pid_node``
     - ``classic_pid.yaml``

There are no remappings: the guidance publishes ``/setpoint/heading`` and ``/setpoint/velocity``, and the controller subscribes to them.


Arguments
---------

None.


Configuration files
-------------------

* ``config/classic_pid.yaml``: gains of the controller. See :doc:`usv_software_control_config_controllers`.


Usage
-----

.. code-block:: bash

   ros2 launch usv_control los_classic_pid_launch.py

The full chain also needs localization and the planner, each one in its own terminal:

.. code-block:: bash

   ros2 launch usv_localization localization_launch.py site:=presa
   ros2 launch usv_control a_star_planner_launch.py site:=presa

To check that the guidance and the controller are connected, ``ros2 topic info /setpoint/heading`` must report one publisher and one subscription.

.. note::

   Start this launch file **before** sending the goal. The planner publishes the path only when the goal changes or after a STOP, so a guidance node that starts later never receives it. If that happens, send another goal or restart the planner.

.. warning::

   Do not run this launch file together with another controller: all of them publish to ``usv/left_thruster`` and ``usv/right_thruster``.

.. warning::

   Set ``k_cte`` to ``0.0`` after every start. With the default (``1.0``) the boat drifts to starboard of the path: 8.4 m in a 40 m run in simulation. See :doc:`usv_software_control_los_path`.

   .. code-block:: bash

      ros2 param set /los_steering_node k_cte 0.0
