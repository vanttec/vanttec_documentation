Package
=======

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2026-12-24

.. contents::
  :depth: 2
  :local:


Overview
--------

``usv_interfaces`` is the ROS 2 (Humble) package that defines the custom messages of the USV. A message used by several packages lives here, so that none of them has to depend on another one only to read its topics. The package also contains four tools for the RViz toolbar.

* Repository: ``vanttec_usv``
* Path: ``src/usv_interfaces``
* Build type: ``ament_cmake``

It has no nodes, launch files or config files.


Contents
--------

Messages
********

The fields of each message are described in :doc:`usv_software_interfaces_messages`.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Message (``msg/``)
     - Purpose
   * - ``UsvLoc``
     - Position and attitude of the boat, published by ``localization``. See :doc:`../usv_software_localization/usv_software_localization_node`.
   * - ``Heading``
     - Heading from the magnetometer, published by ``mag_orientation``. See :doc:`../usv_software_localization/usv_software_localization_mag_orientation`.
   * - ``Object``, ``ObjectList``
     - Detected objects (buoys, markers, shapes) with position, color and type.
   * - ``Zbbox``, ``ZbboxArray``
     - Bounding boxes of the image detectors, in pixels.
   * - ``SystemStatus``
     - Summary of the state of the boat: SBG, CAN, camera, LiDAR, operation mode and mission.
   * - ``Waypoint``, ``WaypointList``
     - Goals sent by the mission handler.
   * - ``ClusteringSegmentation``
     - Parameters and results of a point cloud segmentation. No node in the repository uses it.

RViz tools
**********

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Tool (``src/rviz_tools/``)
     - Purpose
   * - ``GoalTool``, ``GoalFromTool``, ``GoalToTool``
     - Publish a pose chosen with the mouse on ``/goal_pose``, ``/goal_from`` and ``/goal_to``.
   * - ``CenterOnRobotTool``
     - Centers the camera on the boat.

The tools are compiled into the ``usv_rviz_tools`` library. ``plugins/plugin_description.xml`` lists them, which is how RViz finds them. How to use them is described in :doc:`usv_software_interfaces_rviz_tools`.


Dependencies
------------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Package
     - Used by
   * - ``rosidl_default_generators``
     - Messages: generates the C++ and Python code from the ``.msg`` files (build only)
   * - ``rosidl_default_runtime``
     - Messages: needed to use the generated code (run only)
   * - ``std_msgs``
     - ``UsvLoc``, ``Heading``, ``ZbboxArray`` (``Header``)
   * - ``builtin_interfaces``
     - ``Object`` (``Time``)
   * - ``geometry_msgs``
     - RViz tools (``PoseStamped``, ``TransformStamped``)
   * - ``rviz_common``, ``rviz_default_plugins``, ``rviz_rendering``
     - RViz tools: base classes and the arrow drawn while choosing a pose
   * - ``pluginlib``
     - RViz tools: registers them as plugins
   * - ``tf2``, ``tf2_ros``
     - RViz tools: quaternions and the transform of the boat
   * - Qt 5 (``qtbase5-dev``)
     - RViz tools: keyboard events and the ``Q_OBJECT`` macro

Seven packages of the repository depend on ``usv_interfaces``: ``usv_comms``, ``usv_control``, ``usv_localization``, ``usv_missions``, ``usv_robocommand``, ``usv_utils`` and ``visionsystemx``.

.. admonition:: TODO

   [FALTA] The messages share the package with the RViz tools, so any computer that needs a message, including the Jetson, must also have RViz and Qt installed to build it. Consider moving the tools to their own package. ``CMakeLists.txt:37-118``


Building
--------

From the root of the workspace:

.. code-block:: bash

   colcon build --packages-up-to usv_interfaces
   source install/setup.bash

To check that a message is available:

.. code-block:: bash

   ros2 interface show usv_interfaces/msg/UsvLoc

Packages that declare ``usv_interfaces`` in their ``package.xml`` are built after it, so ``colcon build`` already uses the right order.


Adding a message
----------------

1. Create ``msg/MyMessage.msg``. The file name uses ``CamelCase`` and the fields use ``snake_case``. Write the unit and the frame of each field in a comment:

   .. code-block:: text

      std_msgs/Header header

      float64 depth   # [m], positive down

2. Add it to the list in ``CMakeLists.txt``:

   .. code-block:: cmake

      rosidl_generate_interfaces(${PROJECT_NAME}
        ...
        "msg/MyMessage.msg"
        DEPENDENCIES std_msgs geometry_msgs builtin_interfaces
      )

   If the message uses types of a package that is not in ``DEPENDENCIES``, add it there, add its ``find_package`` and declare it as ``depend`` in ``package.xml``.

3. Build the package and source the workspace again, as in `Building`_.

4. In the package that uses the message, declare ``<depend>usv_interfaces</depend>`` in ``package.xml``. For C++, also add ``find_package(usv_interfaces REQUIRED)`` and ``usv_interfaces`` to the ``ament_target_dependencies`` of the node.

5. Include it. In C++ the header name is the message name in ``snake_case``:

   .. code-block:: cpp

      #include "usv_interfaces/msg/my_message.hpp"

      usv_interfaces::msg::MyMessage msg;

   .. code-block:: python

      from usv_interfaces.msg import MyMessage

.. warning::

   After changing the fields of an existing message, rebuild every package that uses it, on every computer (laptop, Jetson and ground station). Humble does not check that the publisher and the subscriber were built with the same definition, so an old build can read wrong values without any error. Rosbags recorded with the old definition are affected too.
