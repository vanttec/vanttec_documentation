Waypoint Publisher Node
=======================

Author:
  * Ámbar Aguilar

Last modified by:
  * Ámbar Aguilar, 2026-12-19

.. contents::
   :depth: 2
   :local:

Overview
--------

The waypoint publisher is a ROS 2 node responsible for
publishing goal coordinates for the USV. It supports automatic
waypoint publication from a predefined sequence and manual
waypoint publication through a subscribed topic.

* Package: ``usv_missions``
* Node: ``waypoint_publisher``
* Executable: ``waypoint_publisher``
* Source: ``src/usv_missions/src/waypoint_publisher.py``

Interfaces
----------

Subscribed topics
*****************

.. list-table::
   :header-rows: 1
   :widths: 30 30 40

   * - Topic
     - Type
     - Usage
   * - ``/waypoints_manuales``
     - ``geometry_msgs/msg/PoseStamped``
     - Receives manual waypoint coordinates.

Published topics
****************

.. list-table::
   :header-rows: 1
   :widths: 30 30 40

   * - Topic
     - Type
     - Usage
   * - ``/usv/planning/goal``
     - ``geometry_msgs/msg/PoseStamped``
     - Publishes goal coordinates for the USV.

Topic names are shown for the default root namespace.
Both interfaces use a queue depth of 10.

Parameters
----------

.. list-table::
   :header-rows: 1
   :widths: 25 20 15 40

   * - Parameter
     - Type
     - Default
     - Description
   * - ``usar_trayectoria``
     - Boolean
     - ``False``
     - Enables automatic waypoint publication.
   * - ``intervalo``
     - Double
     - ``1.0``
     - Time between automatic waypoint publications in seconds.
   * - ``coordenadas_x``
     - Double array
     - ``[0.0]``
     - List of X coordinates.
   * - ``coordenadas_y``
     - Double array
     - ``[0.0]``
     - List of Y coordinates.

These are the default values declared in the node.
They can be overridden through the YAML configuration file.

Working Principle
-----------------

Initialization
**************

The node reads its parameters, initializes the publisher
and subscriber, and creates a timer.

If automatic waypoint publication is disabled, the coordinate
lists are cleared and the node accepts manual waypoints.

Automatic waypoint publication
******************************

When ``usar_trayectoria`` is enabled, the node reads the
coordinate lists and publishes each X and Y pair at the
configured time interval.

An internal index keeps track of the next waypoint.

Once all waypoints have been published, the timer is cancelled
on its next callback. The node remains active and continues
receiving manual waypoints.

Manual waypoint publication
***************************

The node receives manual waypoints through
``/waypoints_manuales``.

Manual waypoints are accepted when automatic publication
is disabled or when all automatic waypoints have been published.

Only the X and Y position values are extracted from the
received message and published to ``/usv/planning/goal``.

Manual waypoints received during automatic publication
are ignored.

Main functions
**************

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Function
     - Description
   * - ``__init__()``
     - Initializes parameters, communication interfaces and timer.
   * - ``enviar_mensaje()``
     - Creates and publishes a PoseStamped message with X and Y coordinates.
   * - ``recibir_waypoints()``
     - Receives and processes manual waypoints.
   * - ``enviar_waypoint()``
     - Publishes the next automatic waypoint and updates the index.
   * - ``main()``
     - Initializes ROS 2 and keeps the node running until shutdown.

Failure Behavior
----------------

If the X and Y coordinate lists have different lengths
while automatic publication is enabled, the node prints
an error message and clears both lists.

Automatic waypoint publication is skipped, but manual
waypoint publication remains available.

Usage
-----

After building the package and sourcing the ROS 2 workspace,
the node can be executed directly:

.. code-block:: bash

   ros2 run usv_missions waypoint_publisher

To execute the node using the YAML configuration file:

.. code-block:: bash

   ros2 launch usv_missions waypoint_publisher.launch.py

Verification
------------

To monitor the published waypoints:

.. code-block:: bash

   ros2 topic echo /usv/planning/goal

To send a manual waypoint from another terminal:

.. code-block:: bash

   ros2 topic pub --once /waypoints_manuales geometry_msgs/msg/PoseStamped "{pose: {position: {x: 15.0, y: 20.0}}}"

When manual publication is available, the expected output
contains the X coordinate 15.0 and the Y coordinate 20.0.

This verifies waypoint communication, not the physical
movement of the USV.

Known Limitations
-----------------

* Automatic waypoint publication is time-based and does not
  verify whether the USV has reached the previous waypoint.
* Manual waypoints received during automatic publication
  are not stored for later execution.
* Only X and Y position coordinates are explicitly assigned
  to the published message.
* Parameters are read during initialization.
* The node publishes goal coordinates but does not perform
  path planning or obstacle avoidance.
