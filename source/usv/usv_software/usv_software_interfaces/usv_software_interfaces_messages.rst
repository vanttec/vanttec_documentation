Messages
========

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2027-01-02

.. contents::
  :depth: 2
  :local:


Overview
--------

Reference of every message in ``usv_interfaces/msg``: its fields, who publishes it and who reads it. Two frames appear in this page:

* **NED**: the local frame of :doc:`localization <../usv_software_localization/usv_software_localization_node>`. :math:`x` points north and :math:`y` east, in meters from the datum.
* **Body**: relative to the boat. :math:`x` points forward and :math:`y` to starboard, in meters.


Localization
------------

UsvLoc
******

Position, attitude and validity flags of the boat. The fields are described in :doc:`../usv_software_localization/usv_software_localization_node`.

* **Published by:** ``localization`` on ``usv/loc``.
* **Read by:** ``a_star_planner_node`` and the SiK radio telemetry.

Heading
*******

Heading of the boat when only the magnetometer is available (indoors). The fields are described in :doc:`../usv_software_localization/usv_software_localization_mag_orientation`.

* **Published by:** ``mag_orientation`` on ``usv/mag_heading``.
* **Read by:** no node in the repository yet.


Perception
----------

Perception works in two steps. The detectors find boxes in the image (``ZbboxArray``), and a second node adds the distance and turns each box into an object with a position (``ObjectList``):

.. code-block:: text

   image --> detector --ZbboxArray--> ranging node --ObjectList--> global_obstacle_register_node --ObjectList--> planner, missions
                                      (body frame)                                                (NED and body)

.. _interfaces-zbbox:

Zbbox and ZbboxArray
********************

``Zbbox`` is one bounding box in the image. ``ZbboxArray`` is the list of boxes of one frame.

.. list-table::
   :header-rows: 1
   :widths: 20 20 60

   * - ``Zbbox`` field
     - Type
     - Description
   * - ``x0``, ``y0``
     - ``int32``
     - Top-left corner [px].
   * - ``x1``, ``y1``
     - ``int32``
     - Bottom-right corner [px].
   * - ``prob``
     - ``float32``
     - Confidence of the detector, from 0 to 1.
   * - ``label``
     - ``int32``
     - Class number. Its meaning depends on the detector. For YOLO, it is the position in ``class_names`` of ``visionsystemx/config/yolo_models.yaml``.
   * - ``uuid``
     - ``string``
     - Identifier of the box. The detectors create a new one for every box in every frame, so it does not track an object over time.

.. list-table::
   :header-rows: 1
   :widths: 20 20 60

   * - ``ZbboxArray`` field
     - Type
     - Description
   * - ``header``
     - ``Header``
     - The stamp is the time when the node processes the image, not when it was captured.
   * - ``boxes``
     - ``Zbbox[]``
     - Detected boxes. Empty if there are none.

* **Published by:** ``yolo_tensorrt_node`` on ``/yolo/detections``, or ``sim_bbox_detector.py`` in simulation. ``shapes.py`` publishes on ``/shapes/detections``.
* **Read by:** ``lidar_bbox_range_node.py`` (distance from the LiDAR, the one started by ``vision.launch.py``) and ``beeblebrox`` (distance from the ZED camera).

.. admonition:: TODO

   [BUG] ``shapes.py`` builds its labels as a hexadecimal code starting at ``0x200`` (512), but both ranging nodes expect small class numbers (0 to 17). Every shape it detects ends up as ``ignore``. It has no effect today, because no launch file starts the script. ``visionsystemx/src/detectors/shapes/shapes.py:87-107``

.. _interfaces-object:

Object and ObjectList
*********************

``Object`` is one detected object. ``ObjectList`` is a list of them, in the field ``obj_list``.

.. list-table::
   :header-rows: 1
   :widths: 20 20 60

   * - ``Object`` field
     - Type
     - Description
   * - ``x``, ``y``
     - ``float64``
     - Position [m]. The frame depends on the topic, see `Topics and frames`_.
   * - ``v_x``, ``v_y``
     - ``float64``
     - Velocity [m/s]. Always 0 on the boat, because buoys are treated as static. Only the simulated moving obstacles of ``obstacle_publisher_node`` fill it.
   * - ``color``
     - ``int8``
     - See `Colors`_.
   * - ``type``
     - ``string``
     - See `Types`_.
   * - ``uuid``
     - ``string``
     - Identifier. Stable over time only after ``global_obstacle_register_node``, which names the objects ``obs_0``, ``obs_1``, etc.
   * - ``confidence``
     - ``float32``
     - Confidence of the detector, from 0 to 1. ``beeblebrox`` leaves it at 0.
   * - ``last_seen``
     - ``Time``
     - Last time the object was detected. The vision nodes leave it at 0, and ``global_obstacle_register_node`` fills it.

Topics and frames
^^^^^^^^^^^^^^^^^

``ObjectList`` has no header, so the message does not say in which frame its positions are. It has to be known from the topic:

.. list-table::
   :header-rows: 1
   :widths: 32 13 27 28

   * - Topic
     - Frame
     - Published by
     - Read by
   * - ``/bebblebrox/objects/yolo``, ``/bebblebrox/objects/shapes``
     - Body
     - ``lidar_bbox_range_node.py`` or ``beeblebrox``
     - ``global_obstacle_register_node``. ``system_validation_node`` reads only the first one
   * - ``/obj_list_global``
     - NED
     - ``global_obstacle_register_node``, or ``obstacle_publisher_node`` with simulated obstacles
     - ``a_star_planner_node``, ``obstacle_nearest_publisher``
   * - ``/obj_list``
     - Body
     - Same as ``/obj_list_global``. Only the objects in front of the boat
     - ``mission_handler_node``
   * - ``/obj_n_nearest_list``
     - NED
     - ``obstacle_nearest_publisher`` (the 3 nearest objects)
     - ``mpc_node``

.. admonition:: TODO

   [FALTA] ``ObjectList`` needs a ``std_msgs/Header`` with the frame and the time of the detections. Today a node subscribed to the wrong topic reads positions in another frame without any error, and the delay of a detection cannot be measured. It changes a message shared with perception, so it has to be agreed with them. ``ObjectList.msg:3``

.. admonition:: TODO

   [BUG] The telemetry is configured to send ``/objects``, which no node publishes. It should be ``/obj_list_global``. ``usv_comms/config/topics_config.yaml:135-142``. Changing it has no effect yet: the SiK nodes do not start, because of a syntax error in ``sik_base_node.py:31`` and the types ``Float32`` and ``UInt32`` missing from that file.

Colors
^^^^^^

.. list-table::
   :header-rows: 1
   :widths: 15 85

   * - Value
     - Color
   * - ``-1``
     - Ignore: not an object, see `Padding`_
   * - ``0``
     - Red
   * - ``1``
     - Green
   * - ``2``
     - Blue
   * - ``3``
     - Yellow
   * - ``4``
     - Black
   * - ``5``
     - Padding: not an object, see `Padding`_
   * - ``6``
     - White. Not published by any node yet
   * - ``7``
     - Light off. Not published by any node yet

Types
^^^^^

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Value
     - Meaning
   * - ``round``
     - Round buoy
   * - ``marker``
     - Tall marker or pole
   * - ``circle``, ``plus``, ``square``, ``triangle``, ``duck``
     - Shapes detected by vision. ``duck`` only from ``beeblebrox``
   * - ``boat``, ``picture``
     - Only in the simulated obstacles of ``usv_missions/config/obstacles.yaml``
   * - ``ignore``, ``NaN``
     - Not an object, see `Padding`_

Padding
^^^^^^^

Some nodes always publish a list of a fixed length and fill the empty places with objects that do not exist:

* The vision nodes use ``type = "ignore"`` at :math:`(0, 0)`, normally with ``color = -1``. They normally fill the list up to 10 entries.
* ``obstacle_nearest_publisher`` uses ``color = 5`` and ``type = "NaN"`` at :math:`(100, 100)`.

.. warning::

   A node that reads ``ObjectList`` must discard these entries first. Otherwise it sees an obstacle on top of the boat. ``a_star_planner_node`` checks all the cases:

   .. code-block:: cpp

      obj.color < 0 || obj.color == 5 || obj.type == "ignore" || obj.type == "NaN"


System
------

SystemStatus
************

Summary of the state of the boat, published at 10 Hz.

.. list-table::
   :header-rows: 1
   :widths: 24 16 60

   * - Field
     - Type
     - Description
   * - ``ekf_status``
     - ``uint8``
     - Solution mode of the SBG, from 0 (not initialized) to 4 (full navigation).
   * - ``gps_pos_status``
     - ``uint8``
     - Type of GNSS position. For example 0: no solution, 2: single point, 4: SBAS, 6 and 7: RTK.
   * - ``gps_hdt_status``
     - ``uint16``
     - Status of the dual-antenna heading. Bits 0 to 5 are the result (0: computed, 1: not enough satellites) and bit 6 says if the baseline is valid.
   * - ``can_stm_status``
     - ``bool``
     - ``true`` if ``/usv/op_mode`` arrived in the last 500 ms.
   * - ``camera_status``
     - ``bool``
     - ``true`` if an image arrived in the last 500 ms.
   * - ``lidar_status``
     - ``bool``
     - ``true`` if a point cloud arrived in the last 500 ms.
   * - ``op_mode``
     - ``uint16``
     - 0: autonomous, 1: teleoperated, 2: inactive.
   * - ``mission_id``
     - ``int8``
     - Mission that is running. 0 while traveling between missions.
   * - ``mission_state``
     - ``int8``
     - Step inside the mission. Its meaning depends on the mission.
   * - ``mission_status``
     - ``int8``
     - 1 when the mission is complete.
   * - ``obj_list``
     - ``Object[]``
     - Copy of the last ``/bebblebrox/objects/yolo``: body frame, with padding.

The complete lists of ``ekf_status``, ``gps_pos_status`` and ``gps_hdt_status`` are in the comments of ``SystemStatus.msg``.

* **Published by:** ``system_validation_node`` (``usv_utils``) on ``/usv/status``. ``boat_launch.py`` starts it.
* **Read by:** ``heartbeat_node`` (``usv_robocommand``), which only uses ``op_mode``.

.. note::

   The SBG fields, ``op_mode``, the mission fields and ``obj_list`` keep the last received value. If their topic stops, the message does not show it.


Missions
--------

Waypoint and WaypointList
*************************

``Waypoint`` is a goal pose. ``WaypointList`` is an ordered list of them, in the field ``waypoint_list``.

.. list-table::
   :header-rows: 1
   :widths: 20 20 60

   * - ``Waypoint`` field
     - Type
     - Description
   * - ``x``, ``y``
     - ``float64``
     - Position [m], in the frame of ``/usv/state/pose`` (NED).
   * - ``theta``
     - ``float64``
     - Heading [rad].

* **Published by:** ``mission_handler_node`` and ``teleop_mpc_node.py`` on ``/usv/goals``.
* **Read by:** ``waypoint_handler_node`` and ``a_star_avoidance_node``, both :doc:`not in use <../usv_software_control/usv_software_control_not_in_use>`.

.. admonition:: TODO

   [FALTA] ``mission_handler_node`` is not connected to the planner in use. It publishes a ``WaypointList`` on ``/usv/goals``, and ``a_star_planner_node`` expects a ``PoseStamped`` on ``usv/planning/goal``. The node that sends goals to the planner is :doc:`waypoint_publisher <../usv_software_waypoints/usv_software_waypoints_node>` (``usv_missions``), which does not use these messages. ``usv_missions/src/mission_handler_node.cpp:89``, ``usv_control/src/a_star_planner_node.cpp:48-49``


Not used by any node
--------------------

ClusteringSegmentation
**********************

No node in the repository publishes or reads it. From the names of its fields, it was made to tune a point cloud segmentation that removes the water plane and groups the remaining points.

.. list-table::
   :header-rows: 1
   :widths: 60 40

   * - Fields
     - Probable meaning
   * - ``voxel_grid_x``, ``voxel_grid_y``, ``voxel_grid_z``
     - Voxel size of the downsampling
   * - ``ksearch``, ``normal_distance_weight``, ``max_iterations``, ``distance_threshold``
     - Normal estimation and plane fitting
   * - ``cluster_tolerance``, ``min_cluster``, ``max_cluster``
     - Clustering limits
   * - ``original_size``, ``clean_size``, ``voxel_size``, ``plane_size``
     - Number of points after each step
   * - ``clusters``
     - Number of groups found
