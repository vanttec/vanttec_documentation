Waypoints
=========

Author:
  * Ámbar Aguilar

Last modified by:
  * Ámbar Aguilar, 2026-12-07

The waypoint publisher is part of the ``usv_missions`` package.
It provides goal coordinates to the USV through the
``/usv/planning/goal`` topic.

The node supports two operating modes: automatic waypoint
publication using a predefined sequence of coordinates
configured in a YAML file, and manual waypoint publication
through a ROS 2 topic.

* :doc:`Nodes <usv_software_waypoints/usv_software_waypoints_nodes>`: waypoint publisher operation and interfaces.
* :doc:`Launch Files <usv_software_waypoints/usv_software_waypoints_launch_files>`: instructions for launching the node.
* :doc:`Config Files <usv_software_waypoints/usv_software_waypoints_config_files>`: waypoint coordinates and operating parameters.

.. toctree::
   :maxdepth: 2
   :caption: Sections
   :hidden:

   ./usv_software_waypoints/usv_software_waypoints_nodes
   ./usv_software_waypoints/usv_software_waypoints_launch_files
   ./usv_software_waypoints/usv_software_waypoints_config_files
