Control Launch
==============

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2027-01-02

.. contents::
  :depth: 2
  :local:


Overview
--------

Starts the whole control chain with one command: the :doc:`A* planner <usv_software_control_a_star_planner>`, the :doc:`line-of-sight guidance <usv_software_control_los_path>` and one low-level controller. It does not start localization or the CAN interface. To start the whole boat, use the :doc:`Boat Launch <usv_software_control_launch_boat>`.

* Package: ``usv_control``
* File: ``launch/usv_control_launch.py``


Started nodes
-------------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Node
     - Started by
   * - ``a_star_planner_node``
     - Included :doc:`a_star_planner_launch.py <usv_software_control_launch_a_star_planner>`
   * - ``los_steering_node``
     - Included launch file of the chosen controller
   * - ``AITSMC_Node``, with ``controller:=aitsmc``
     - Included :doc:`los_aitsmc_launch.py <usv_software_control_launch_los_aitsmc>`
   * - ``classic_pid_node``, with ``controller:=classic_pid``
     - Included :doc:`los_classic_pid_launch.py <usv_software_control_launch_los_classic_pid>`


Arguments
---------

.. list-table::
   :header-rows: 1
   :widths: 20 15 65

   * - Argument
     - Default
     - Description
   * - ``site``
     - ``default``
     - Site file of the planner, in ``usv_localization/config/sites/``, without the ``.yaml`` extension. It must be the same one used by localization.
   * - ``controller``
     - ``aitsmc``
     - Low-level controller: ``aitsmc`` or ``classic_pid``. Any other value stops the launch with an error.


Usage
-----

.. code-block:: bash

   ros2 launch usv_localization localization_launch.py site:=presa
   ros2 launch usv_control usv_control_launch.py site:=presa

With the classic PID:

.. code-block:: bash

   ros2 launch usv_control usv_control_launch.py site:=presa controller:=classic_pid

Send the goals after the planner logs ``STOP: sin goal``.

.. warning::

   Do not run this launch file together with another controller or with the launch files it includes: the thruster topics would have two publishers.
