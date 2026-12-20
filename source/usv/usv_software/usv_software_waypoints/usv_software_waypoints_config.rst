Waypoint Configuration
======================

Author:
   * Ámbar Aguilar

Last modified by:
   * Ámbar Aguilar, 2026-12-19

.. contents::
   :depth: 2
   :local:

Overview
--------

The waypoint configuration file defines the operating
parameters and predefined coordinates used by the
waypoint publisher node.

* Package: ``usv_missions``
* File: ``waypoint_publisher.yaml``
* Source: ``src/usv_missions/config/waypoint_publisher.yaml``

Parameters
----------

.. list-table::
   :header-rows: 1
   :widths: 25 20 15 40

   * - Parameter
     - Type
     - Node default
     - Description
   * - ``usar_trayectoria``
     - Boolean
     - False
     - Enables automatic waypoint publication.
   * - ``intervalo``
     - Double
     - 1.0
     - Time interval between waypoint publications in seconds.
   * - ``coordenadas_x``
     - Double array
     - [0.0]
     - X coordinates of the predefined waypoints.
   * - ``coordenadas_y``
     - Double array
     - [0.0]
     - Y coordinates of the predefined waypoints.

Configuration Example
---------------------

The following configuration defines a triangular
sequence of waypoints.

.. code-block:: yaml

   waypoint_publisher:
     ros__parameters:
       intervalo: 5.0
       usar_trayectoria: true
       coordenadas_x: [0.0, 10.0, 5.0, 0.0]
       coordenadas_y: [0.0, 0.0, 8.0, 0.0]

Automatic Mode
--------------

When ``usar_trayectoria`` is set to ``true``, the node
publishes the configured waypoints sequentially according
to the specified time interval.

Both coordinate arrays must contain the same number
of elements. Each pair of coordinates represents one
waypoint.

After publishing the predefined sequence, the node
remains active and accepts manual waypoints.

Manual Mode
-----------

To disable automatic waypoint publication, set
``usar_trayectoria`` to ``false``.

The node accepts manual waypoints through the
``/waypoints_manuales`` topic and publishes their
coordinates to ``/usv/planning/goal``.

Usage
-----

After installing the required external dependencies
and sourcing the ROS 2 environment, build the package
and its workspace dependencies.

Then source the workspace before launching the node.

.. code-block:: bash

   colcon build --packages-up-to usv_missions
   source install/setup.bash
   ros2 launch usv_missions waypoint_publisher.launch.py

.. note::

   The publication interval determines when each waypoint
   is sent, regardless of whether the USV has reached
   the previous waypoint.
