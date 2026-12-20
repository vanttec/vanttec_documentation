Waypoint Publisher Launch
=========================

Author:
  * Ámbar Aguilar

Last modified by:
  * Ámbar Aguilar, 2026-12-19

.. contents::
   :depth: 2
   :local:

Overview
--------

The waypoint publisher launch file starts the waypoint
publisher node and loads its configuration parameters
from a YAML file.

* Package: ``usv_missions``
* File: ``waypoint_publisher.launch.py``
* Source: ``src/usv_missions/launch/waypoint_publisher.launch.py``

Started nodes
-------------

.. list-table::
   :header-rows: 1
   :widths: 30 35 35

   * - Node
     - Package
     - Executable
   * - ``waypoint_publisher``
     - ``usv_missions``
     - ``waypoint_publisher``

Arguments
---------

This launch file does not declare any launch arguments.

Configuration files
-------------------

The launch file loads the ``waypoint_publisher.yaml`` file
from the configuration directory of the installed
``usv_missions`` package.

This configuration defines the operating mode,
publication interval and waypoint coordinates.

Working Principle
-----------------

1. Locate the share directory of the ``usv_missions`` package.
2. Obtain the path to the ``waypoint_publisher.yaml`` file.
3. Configure the waypoint publisher node with the YAML parameters.
4. Start the node and display its output in the terminal.

Usage
-----

After building the workspace and sourcing the ROS 2
environment and workspace, execute:

.. code-block:: bash

   ros2 launch usv_missions waypoint_publisher.launch.py

The waypoint publisher starts using the parameters
defined in the YAML configuration file.

Verification
------------

To verify that the node is running:

.. code-block:: bash

   ros2 node list

To monitor the published waypoints:

.. code-block:: bash

   ros2 topic echo /usv/planning/goal

.. note::

   If automatic waypoint publication is enabled,
   the node publishes the configured sequence at
   the specified time interval. After publishing
   the sequence, the node remains active to receive
   manual waypoints.
