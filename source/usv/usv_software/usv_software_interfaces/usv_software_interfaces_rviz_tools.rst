RViz Tools
==========

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2026-12-24

.. contents::
  :depth: 2
  :local:


Overview
--------

``usv_interfaces`` adds four buttons to the RViz toolbar. Three of them publish a goal pose chosen with the mouse, and the fourth centers the camera on the boat.

.. list-table::
   :header-rows: 1
   :widths: 24 22 10 44

   * - Class
     - Name in RViz
     - Key
     - What it does
   * - ``GoalTool``
     - Simple Goal
     - ``g``
     - Publishes on ``/goal_pose`` (purple arrow)
   * - ``GoalFromTool``
     - GoalFrom
     - ``f``
     - Publishes on ``/goal_from`` (blue arrow)
   * - ``GoalToTool``
     - GoalTo
     - ``t``
     - Publishes on ``/goal_to`` (red arrow)
   * - ``CenterOnRobotTool``
     - Center on Robot
     - ``x``
     - Moves the camera to the frame ``usv``


Usage
-----

The tools are not in the saved configuration ``plan.rviz``, so they have to be added:

1. Build ``usv_interfaces`` and source the workspace **in the terminal where RViz will be opened**. Without it, RViz does not find the plugins.

   .. code-block:: bash

      source install/setup.bash
      rviz2

2. In the toolbar, press the **+** button and choose the tool under ``usv_interfaces``.
3. To keep it for the next time, save the configuration with *File > Save Config*.


Goal tools
----------

They work like the *2D Goal Pose* button of RViz: press the left button at the position, drag to choose the orientation and release. On release, the tool publishes one ``geometry_msgs/PoseStamped``:

* ``header.frame_id``: the *Fixed Frame* of RViz.
* ``pose.position``: the clicked point, with :math:`z = 0`.
* ``pose.orientation``: the angle of the arrow, measured from the :math:`x` axis of the *Fixed Frame*.

The values are not converted to another frame.

Their only subscriber is ``spline_publisher_node``, which is :doc:`not in use <../usv_software_control/usv_software_control_not_in_use>`: ``/goal_pose`` draws a spline from the boat to the goal, and ``/goal_from`` and ``/goal_to`` choose its start and its end.

.. note::

   ``GoalTool`` uses the same key (``g``) as *2D Goal Pose*. If both are in the toolbar, the key selects the one that was added last.


Sending goals to the A* planner
-------------------------------

None of these tools publishes on ``usv/planning/goal``, the topic of the :doc:`A* planner <../usv_software_control/usv_software_control_a_star_planner>`. Use the *2D Goal Pose* button of RViz with the configuration ``plan.rviz``, which already has its topic set to ``/usv/planning/goal``:

.. code-block:: bash

   rviz2 -d plan.rviz

1. Check that the *Fixed Frame* is ``ned``. The planner reads :math:`x` and :math:`y` as NED and ignores the ``frame_id`` of the goal, so in another frame the boat goes to a different point without any error.
2. Start ``los_steering_node`` and the controller **before** sending the first goal. The planner publishes each path only once, so a node that starts later does not receive it.
3. Press *2D Goal Pose* and click on the map. The button has to be pressed again for every goal.

.. note::

   Goals are queued, not replaced: a new goal starts only after the boat reaches the previous one. If the boat does not move and the setpoints are 0, the path was probably lost. Restart the planner to empty the queue and send the goal again.


Center on Robot
---------------

When it is selected, it looks up the transform from the *Fixed Frame* to ``usv``, moves the focal point of the camera there and goes back to the first tool of the toolbar. It centers the camera once; it does not follow the boat.

If the transform does not exist, the camera does not move and RViz prints ``Could not get robot transform``.

.. admonition:: TODO

   [FALTA] The frame ``usv`` is fixed in the code, and ``usv_localization`` does not publish any transform. Only old nodes publish that frame (``odom_converter_node``, ``usv_tf2_broadcaster_node`` and the model simulators). It should be a property of the tool. ``center_on_robot_tool.cpp:16``
