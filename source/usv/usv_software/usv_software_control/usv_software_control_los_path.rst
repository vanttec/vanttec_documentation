Line of sight path following
=======================================

Author:
    * Mauricio Caballero

Last modified by:
    * Mauricio Caballero, 2026-12-01


The current line of sight path following algorithm is responsible for calculating the desired yaw angle and surge velocity to properly follow a path by minimizing cross track error. 
It works primarily by choosing a lookahead distance and aiming towards the point on the path that is that distance ahead on the path. However, to ensure the path is followed 
accurately, the algorithm also takes into account the distance of the USV to the closest point on the path. This is known as the cross track error, and the desired heading is 
compensated for this error, pointing towards a point closer on the path as the cross track error increases.

Requirements
--------------------

To function properly, this node assumes the following:

1. The path is a list of points, where each point has an x and y coordinate.
2. The list of points are in order of the path the USV should follow.
3. Recommended: The first point on the path is the USV's current position.

Interfaces
-----------------

Subscribed Topics
----------------------

.. list-table::
   :header-rows: 1
   :widths: 20 20 60

   * - Topic
     - Type
     - Usage

   * - ``usv/planning/path``
     - ``nav_msgs/msg/Path``
     - Ordered waypoint path for the USV to follow

   * - ``usv/state/pose``
     - ``geometry_msgs/msg/PoseStamped``
     - Current USV position and orientation used for cross-track error, lookahead geometry, and station-keeping

Published Topics
---------------------

.. list-table::
   :header-rows: 1
   :widths: 20 20 60

   * - Topic
     - Type
     - Usage

   * - ``/setpoint/heading``
     - ``std_msgs/msg/Float64``
     - Desired yaw / heading angle setpoint

   * - ``/setpoint/velocity``
     - ``std_msgs/msg/Float64``
     - Desired surge velocity setpoint

   * - ``/visualization/crosstrack``
     - ``visualization_msgs/msg/Marker``
     - RViz marker showing cross-track error between the USV and the closest point on the path

   * - ``/visualization/los_vector``
     - ``visualization_msgs/msg/Marker``
     - RViz marker showing the line-of-sight vector toward the lookahead target

Parameters
----------------

.. list-table::
   :header-rows: 1
   :widths: 30 10 60

   * - Parameter
     - Default
     - Description
 
   * - ``cruise_velocity``
     - ``0.6``
     - Default surge velocity setpoint (m/s) when tracking a path

   * - ``lookahead_distance``
     - ``2.0``
     - Base lookahead distance ahead along the path

   * - ``k_cte``
     - ``1.0``
     - Proportional gain for cross-track error

References
----------
- Fossen, T. I., Breivik, M., & Skjetne, R. (2003). Line-of-sight path following of underactuated marine craft. IFAC Proceedings Volumes, 6th IFAC Conference on Manoeuvring and Control of Marine Craft (MCMC 2003), Girona, Spain, 17-19 September, 1997, 36(21), 211–216. https://doi.org/10.1016/S1474-6670(17)37809-6

