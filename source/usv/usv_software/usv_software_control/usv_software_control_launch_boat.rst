Boat Launch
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

Starts the whole boat with one command, by including one launch file per package. Each package can be turned off with an argument.

* Package: ``usv_utils``
* File: ``launch/boat_launch.py``


Started launch files
--------------------

.. list-table::
   :header-rows: 1
   :widths: 20 45 35

   * - Argument
     - What it starts
     - Default
   * - ``can``
     - ``usv_can`` / ``can_launch.py``: CAN interface with the STM32
     - ``true``
   * - ``localization``
     - ``usv_localization`` / :doc:`localization_launch.py <../usv_software_localization/usv_software_localization_launch_localization>`: SBG driver and localization
     - ``true``
   * - ``missions``
     - ``usv_missions`` / ``mission_launch.py``: ``global_obstacle_register_node``, which publishes ``/obj_list`` and ``/obj_list_global``, and ``mission_handler_node``
     - ``true``
   * - ``control``
     - ``usv_control`` / :doc:`usv_control_launch.py <usv_software_control_launch_usv_control>`: planner, LOS and controller
     - ``true``
   * - ``vision``
     - ``visionsystemx`` / ``vision.launch.py``. Needs CUDA and the ZED SDK
     - ``false``

It always starts ``system_validation_node`` (``usv_utils``), which publishes ``/usv/status``.

The radio telemetry (``usv_comms``) is not included, because its nodes do not start yet. ``mission_handler_node`` sends its goals to ``/usv/goals``, which the A* planner does not read, so for now the goals are sent by hand.


Other arguments
---------------

.. list-table::
   :header-rows: 1
   :widths: 20 15 65

   * - Argument
     - Default
     - Description
   * - ``site``
     - ``default``
     - Site file, without the ``.yaml`` extension. The same one is passed to localization and to the planner, so they always share the datum.
   * - ``controller``
     - ``aitsmc``
     - ``aitsmc`` or ``classic_pid``.
   * - ``can_interface``
     - ``can_vtec``
     - SocketCAN interface connected to the STM32.


Usage
-----

.. code-block:: bash

   ros2 launch usv_utils boat_launch.py site:=presa

If the services of the Jetson are already running CAN and localization:

.. code-block:: bash

   ros2 launch usv_utils boat_launch.py site:=presa can:=false localization:=false

.. warning::

   On the Jetson, ``usv-can.service`` and ``localization_ros.service`` start their own nodes at boot (see :ref:`localization-service`). Stop them first or turn off those packages as above. Two SBG drivers cannot share the sensor.
