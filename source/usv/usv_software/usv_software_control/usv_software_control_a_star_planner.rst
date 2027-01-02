A* Planner Node
===============

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2027-01-02

.. contents::
  :depth: 2
  :local:


Overview
--------

The A* planner node computes a collision-free 2D path from the current position of the USV to a goal. It builds a cost grid in the local North-East-Down (NED) frame from the buoys and geofence of the site file and from the obstacles reported by perception, searches it with A*, simplifies the result and publishes it as a ``nav_msgs/Path``. The path is followed by ``los_steering_node``, which turns it into heading and velocity setpoints for the low-level controller.

The planner never works with latitude and longitude. All positions are in meters relative to the datum set by the :doc:`localization node <../usv_software_localization/usv_software_localization_node>`.

* Package: ``usv_control``
* Executable: ``a_star_planner_node``
* Source: ``src/usv_control/src/a_star_planner_node.cpp`` (ROS wrapper) and ``src/usv_control/src/planning/`` (algorithm, see `Internal structure`_)


Interfaces
----------

Subscribed topics
*****************

.. list-table::
   :header-rows: 1
   :widths: 25 30 45

   * - Topic
     - Type
     - Usage
   * - ``usv/loc``
     - ``usv_interfaces/UsvLoc``
     - Boat position :math:`(x, y)`, yaw :math:`\psi` and ``position_valid``. Published by the :doc:`localization node <../usv_software_localization/usv_software_localization_node>`.
   * - ``usv/planning/goal``
     - ``geometry_msgs/PoseStamped``
     - Goal in local NED [m]. Only ``pose.position.x`` and ``pose.position.y`` are read. Each message is added to a goal queue (see `Goal queue`_).
   * - ``/obj_list_global`` (parameter ``objects_topic``)
     - ``usv_interfaces/ObjectList``
     - Obstacles detected by perception. Default: the NED list of ``global_obstacle_register_node``.

Published topics
****************

.. list-table::
   :header-rows: 1
   :widths: 25 30 45

   * - Topic
     - Type
     - Content
   * - ``usv/planning/path``
     - ``nav_msgs/Path``
     - Simplified path in NED. First pose = exact boat position, intermediate poses = cell centers, last pose = exact goal. A path with **zero poses** means STOP (see `Failure Behavior`_). How the boat reacts to it depends on ``los_steering_node`` (see the TODO in `Publication`_). ``header.frame_id`` is the ``frame_id`` parameter.

Parameters
**********

The defaults below are the ones in the code. The values used on the boat come from two files, the general configuration and the site file, loaded in that order by the :doc:`launch file <usv_software_control_launch_a_star_planner>`. See :doc:`usv_software_control_config_a_star_planner`.

General parameters (same at every site):

.. list-table::
   :header-rows: 1
   :widths: 25 12 13 50

   * - Parameter
     - Type
     - Default
     - Description
   * - ``frame_id``
     - ``string``
     - ``"ned"``
     - Label of the ``Path`` header. It does not transform anything.
   * - ``publish_rate``
     - ``double``
     - ``2.0``
     - Rate of the planning loop [Hz]. Must be :math:`> 0`.
   * - ``loc_timeout``
     - ``double``
     - ``1.0``
     - Maximum time without ``usv/loc`` before STOP [s].
   * - ``require_valid_position``
     - ``bool``
     - ``true``
     - STOP while ``position_valid`` is ``false``. Set to ``false`` only in simulation.
   * - ``goal_reached_threshold``
     - ``double``
     - ``0.5``
     - Distance to the goal at which it is considered reached [m].
   * - ``resolution``
     - ``double``
     - ``0.2``
     - Cell size [m]. Computation grows with :math:`1/\text{res}^2`.
   * - ``boat_width``
     - ``double``
     - ``0.6``
     - Beam of the boat, including anything that sticks out [m].
   * - ``boat_length``
     - ``double``
     - ``1.0``
     - Length of the boat [m]. Only checked to be :math:`> 0`.
   * - ``safety_margin``
     - ``double``
     - ``0.3``
     - Extra clearance for localization and control error [m].
   * - ``influence_radius``
     - ``double``
     - ``1.5``
     - Distance from the obstacle edge up to which the cost gradient extends [m]. Must be larger than the lethal radius.
   * - ``decay``
     - ``double``
     - ``2.0``
     - Decay rate :math:`k` of the cost gradient [1/m].
   * - ``cost_weight``
     - ``double``
     - ``1.0``
     - Weight :math:`w` of the cell cost against distance in A*. ``0`` ignores the gradient.
   * - ``cost_threshold``
     - ``int``
     - ``100``
     - Maximum cell cost (``0``–``253``) that a shortcut segment may cross.
   * - ``objects_topic``
     - ``string``
     - ``"/obj_list_global"``
     - ``ObjectList`` topic of perception.
   * - ``objects_in_world``
     - ``bool``
     - ``true``
     - ``true``: object positions are in local NED. ``false``: they are relative to the sensor (:math:`x` to the bow, :math:`y` to starboard).
   * - ``sensor_x`` / ``sensor_y``
     - ``double``
     - ``0.0``
     - Position of the sensor on the boat (bow, starboard) [m]. Only used when ``objects_in_world`` is ``false``.
   * - ``obstacle_types`` / ``obstacle_radii``
     - ``string[]`` / ``double[]``
     - empty
     - Radius [m] for each ``Object.type``. Parallel lists of the same size.
   * - ``buoy_radius``
     - ``double``
     - ``0.15``
     - Radius [m] for a type that is not in ``obstacle_types``.
   * - ``merge_distance``
     - ``double``
     - ``1.0``
     - Maximum distance [m] at which a detection is matched to a known obstacle when the detection or the obstacle has no ``uuid``.
   * - ``obstacle_timeout``
     - ``double``
     - ``0.0``
     - Forget objects not seen for this long [s]. ``0`` = never.

Site parameters (one file per operating area):

.. list-table::
   :header-rows: 1
   :widths: 25 12 13 50

   * - Parameter
     - Type
     - Default
     - Description
   * - ``x_min`` / ``x_max``
     - ``double``
     - ``-50.0`` / ``50.0``
     - North limits of the grid [m]. Must cover the geofence.
   * - ``y_min`` / ``y_max``
     - ``double``
     - ``-50.0`` / ``50.0``
     - East limits of the grid [m]. Must cover the geofence.
   * - ``buoys``
     - ``double[]``
     - empty
     - Fixed buoys as ``[x1, y1, r1, x2, y2, r2, ...]`` [m].
   * - ``geofence``
     - ``double[]``
     - empty
     - Safe area as polygon vertices in order, ``[x1, y1, x2, y2, ...]`` [m]. At least 3 vertices. Empty = no geofence.

Every parameter is read once at startup. These invalid values stop the node at startup with an exception that explains the problem:

* ``resolution``, ``loc_timeout``, ``goal_reached_threshold``, ``publish_rate``, ``boat_width`` or ``boat_length`` :math:`\leq 0`.
* ``safety_margin`` or ``decay`` :math:`< 0`.
* ``x_min`` :math:`\geq` ``x_max`` or ``y_min`` :math:`\geq` ``y_max``.
* ``influence_radius`` not larger than the lethal radius.
* ``cost_threshold`` out of range.
* Radii :math:`\leq 0`, or lists of the wrong length.


Working Principle
-----------------

Every :math:`1/f` seconds, with :math:`f` = ``publish_rate``, the node runs the full pipeline: validate the inputs, update the obstacle layer, search with A* and simplify the path. The result is not always published (see `Publication`_).

Cost grid
*********

The operating area is a grid of cells of size ``resolution``, covering :math:`[x_{min}, x_{max}] \times [y_{min}, y_{max}]`. Cell :math:`(i, j)` contains the point :math:`(x, y)` when

.. math::

   i = \left\lfloor \frac{x - x_{min}}{\text{res}} \right\rfloor, \qquad j = \left\lfloor \frac{y - y_{min}}{\text{res}} \right\rfloor

Each cell stores a cost from ``0`` (free) to ``254`` (lethal, never entered by A*). Anything outside the grid is treated as lethal.

Inflation
*********

The boat is treated as a circle of radius :math:`w_{boat}/2`, so every obstacle is inflated by that radius plus a safety margin and half a cell (to account for discretization):

.. math::

   r_{lethal} = \frac{w_{boat}}{2} + m + \frac{\text{res}}{2}

where :math:`w_{boat}` is ``boat_width``, :math:`m` is ``safety_margin`` and :math:`\text{res}` is ``resolution``.

With the default values, :math:`r_{lethal} = 0.7` m. The node prints it at startup. For a cell whose center is at distance :math:`d` from the **edge** of an obstacle (distance to its center minus its radius):

.. math::

   c(d) =
   \begin{cases}
   254 & d \leq r_{lethal} \\
   \max\left(1,\ 253\, e^{-k (d - r_{lethal})}\right) & r_{lethal} < d \leq r_{influence} \\
   0 & d > r_{influence}
   \end{cases}

where :math:`k` is ``decay``. When two obstacles overlap, each cell keeps the higher cost. The gradient makes A* prefer to keep a distance from buoys even where it could pass closer.

Costmap layers
**************

* **Static layer.** Built once at startup from the site file: every ``buoys`` entry is inflated as above, and the ``geofence`` is stamped on top. Cells outside the polygon are lethal; cells inside get :math:`c(d)` with :math:`d` = distance to the nearest edge, so the wall of the geofence is inflated like a buoy. Point-in-polygon uses ray casting.
* **Dynamic layer.** Every time the tracked obstacles change (a new ``ObjectList``, or an object expires), the grid is rebuilt as the static layer plus the inflated tracked obstacles.

Obstacle tracking
*****************

Perception only sees what is in front of the boat. A buoy that leaves the field of view must not disappear from the map, or the planner would draw a path over it. The node therefore keeps a memory of obstacles in NED:

1. Padding entries are discarded: any negative ``color``, ``color`` ``5``, ``type`` ``"ignore"`` or ``"NaN"``.
2. If ``objects_in_world`` is ``false``, the position is moved to the origin of the boat, :math:`x_b` = ``obj.x + sensor_x``, :math:`y_b` = ``obj.y + sensor_y``, and rotated into NED with the latest pose from ``usv/loc``:

   .. math::

      x_N = x_{boat} + x_b \cos\psi - y_b \sin\psi

      y_E = y_{boat} + x_b \sin\psi + y_b \cos\psi

3. The radius comes from ``obstacle_types`` / ``obstacle_radii``, or ``buoy_radius`` if the type is not listed.
4. Each detection is matched to a known obstacle: first by equal ``uuid``; otherwise, the closest obstacle at a distance :math:`\leq` ``merge_distance``, only if the detection or the obstacle has no ``uuid`` (two different ``uuid`` are never merged). If nothing matches, a new obstacle is created. A matched obstacle takes the position and radius of the latest detection, and its ``uuid`` if it had none.
5. With ``obstacle_timeout > 0``, obstacles not seen for that long are removed.

A* search
*********

A* searches the grid with 8-connected moves. The cost of a step into cell :math:`n` is its length weighted by the cell cost:

.. math::

   g(n) = g(p) + \ell \left(1 + w\,\frac{c(n)}{253}\right), \qquad \ell \in \{\text{res},\ \sqrt{2}\,\text{res}\}

with :math:`w` = ``cost_weight``. The heuristic is the Euclidean distance to the goal, :math:`h(n) = \text{res}\,\lVert n - n_{goal} \rVert`, where :math:`n` and :math:`n_{goal}` are cell indices :math:`(i, j)`. Since every step costs at least its length, :math:`h` never overestimates (it is also consistent), and A* returns the cheapest path on the grid. The only exception is the lethal start below.

* Lethal cells are never expanded.
* A diagonal move is not allowed if either of the two cells it cuts through is lethal, so the path never squeezes between two lethal corners.
* **Lethal start.** The boat may already be inside a lethal zone (e.g., pushed by the wind next to a buoy). Stopping there is the worst option, so the start is always accepted: a breadth-first search over the 8 neighbors finds the free cell that is the fewest grid steps away, crossing lethal cells if needed, and A* continues from there. This is the only case in which the path crosses lethal cells.

Path simplification
*******************

The raw A* path has one vertex per cell. It is shortened greedily: from the current vertex, the node jumps to the farthest later vertex that can be reached in a straight line without crossing a cell with cost above ``cost_threshold``, and repeats from there. The line is checked at :math:`\max(|\Delta i|, |\Delta j|)` points rounded to the nearest cell, so it can clip the corner of a cell. The next vertex is always accepted, even without line of sight. Where the line of sight keeps breaking (e.g., inside a narrow gate) many vertices remain.

Goal queue
**********

Goals are not replaced: each message on ``usv/planning/goal`` is appended to a queue.

* A goal outside the grid, or on a lethal cell of the **static** layer, is discarded with a warning. That includes goals within :math:`r_{lethal}` of a fixed buoy or of the geofence wall, and outside the geofence.
* The first goal of the queue is the active one. When the boat is within ``goal_reached_threshold`` of it, it is removed and the next one becomes active.
* When the queue is empty, the node publishes STOP.

.. _a-star-publication:

Publication
***********

A STOP is published on every cycle while its cause lasts. A path is published when the active goal changes or after a STOP.

.. warning::

   **The boat resumes by itself after a STOP.** The active goal is kept during the STOP, so when the cause disappears (e.g., localization comes back) the path is published again and the boat moves without a new goal. In simulation it took 0.45 s. To cancel the goal, restart the planner.

.. admonition:: TODO

   [VERIFICAR] A* runs on every cycle, but the result is only published when the goal changes or after a STOP (``a_star_planner_node.cpp:338``). Consequences:

   * If perception adds an obstacle on the current path, the new path is computed but not published. ``src/README.md`` says that every cycle replans and publishes (test "f) Replanning while moving").
   * The publisher uses the default (volatile) QoS. If ``los_steering_node`` starts after the path was published, it gets nothing until the goal changes or a STOP happens.
   * The first pose of the published path stays the position of the boat at publication time.

   Decide which behavior is intended.

.. admonition:: TODO

   [VERIFICAR] A STOP does not necessarily stop the boat. In ``los_steering_node``, an empty path clears the points but not station keeping: if it was keeping station, it keeps steering to the old final waypoint at ``cruise_velocity`` while farther than 1 m. Otherwise it publishes heading ``0.0`` and velocity ``0.0``, and with ``classic_pid_node`` the boat turns in place to face north. ``los_steering_node.cpp:45-60, 70, 229-240``

.. admonition:: TODO

   [VERIFICAR] The next goal is only activated within ``goal_reached_threshold`` (0.5 m), but ``los_steering_node`` sets the velocity to 0 within 1.0 m of the final waypoint. With ``u_out_min: 0.0``, a boat that stops between 0.5 and 1.0 m never activates the next goal. ``a_star_planner_node.cpp:217``, ``los_steering_node.cpp:234-240``


Failure Behavior
----------------

Every failure publishes STOP: a ``Path`` with zero poses. The cause is logged as ``STOP: <reason>``, at most once every 2 s for all reasons together (one shared throttle), so a new reason may not be logged right away. The checks run in this order:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Situation
     - Log
   * - No goal received
     - ``STOP: sin goal``
   * - No ``usv/loc`` yet, or none for longer than ``loc_timeout``
     - ``STOP: sin pose o timeout``
   * - ``position_valid`` is ``false`` and ``require_valid_position`` is ``true``
     - ``STOP: posición no válida``
   * - Last goal of the queue reached (that cycle only; afterwards ``sin goal``)
     - ``STOP: sin goals pendientes``
   * - Boat outside the grid (goals outside are rejected when they arrive)
     - ``STOP: bote o goal fuera del mapa``
   * - A* finds no path (goal on a perception obstacle, gap closed by inflation, boat enclosed)
     - ``STOP: no se encontró camino``

Other cases:

* Goal outside the grid or on a fixed lethal cell: the goal is discarded when it arrives, with a warning. The queue is not affected.
* ``ObjectList`` relative to the boat (``objects_in_world: false``) before the first ``usv/loc``: the objects are discarded, with a warning every 2 s.
* ``ObjectList`` stops arriving: the known obstacles are kept (or removed after ``obstacle_timeout``).


Usage
-----

.. code-block:: bash

   ros2 launch usv_control a_star_planner_launch.py site:=sim

The launch file loads the general configuration and the site file (``default`` if ``site`` is not given, see :doc:`usv_software_control_launch_a_star_planner`). The localization node must be running with the same site, so that both share the datum.

Send a goal:

.. code-block:: bash

   ros2 topic pub --once usv/planning/goal geometry_msgs/msg/PoseStamped "{pose: {position: {x: 10.0, y: 0.0}}}"

Send a buoy by hand (NED), without ``global_obstacle_register_node`` running, so that the two publishers do not mix:

.. code-block:: bash

   ros2 topic pub --once /obj_list_global usv_interfaces/msg/ObjectList "{obj_list: [{x: 5.0, y: 0.0, type: 'round', uuid: 'test1'}]}"

Parameters are only read at startup: after editing a YAML, restart the node.


Verification
------------

.. code-block:: bash

   ros2 topic echo usv/planning/path

With ``site:=sim`` and the boat at the origin, a goal at :math:`(5, 0)` is in free water and must give a straight path with two poses (boat and goal). The startup log reports the lethal radius, the grid size and the number of buoys and geofence vertices loaded.

.. _a-star-unit-tests:

Unit tests
**********

The classes of the algorithm are tested without ROS (``test/``). ``test_scenarios.cpp`` runs the algorithm pipeline (inflation, A*, shortcut) with the values of the default YAML, hardcoded in the test, on 14 cases: free water, single buoy, wide and narrow gates, open channel, closed channel, slalom, wall with a gap, goal on a buoy, start next to a buoy, goal outside the geofence, dead end, dynamic layer and body-frame buoys. The tests do not run the node: the goal queue, the publication rules, the path message and the padding filter are not covered.

.. code-block:: bash

   colcon test --packages-select usv_control
   colcon test-result --verbose

.. _a-star-sim-scenarios:

Simulation scenarios
********************

Each scenario has a site file in ``usv_localization/config/sites/tests/`` (``s01_libre`` to ``s12_timeout``) with the goal and the expected result at the top. With the boat at the origin, the result must match the corresponding unit test (``s12_timeout`` has no unit-test twin):

.. code-block:: bash

   ros2 launch usv_control a_star_planner_launch.py site:=tests/s02_boya_unica


Internal structure
------------------

The algorithm is pure C++ (no ROS), in ``src/planning/`` and ``include/usv_control/planning/``. It is compiled as the ``planning_core`` library, which is linked to the node and to the unit tests.

.. list-table::
   :header-rows: 1
   :widths: 22 28 50

   * - Class
     - File
     - Responsibility
   * - ``GridMap``
     - ``grid_map.cpp``
     - Cost grid (``FREE = 0``, ``LETHAL = 254``) and conversion between meters and cells.
   * - ``CostmapBuilder``
     - ``costmap_builder.cpp``
     - Inflation of obstacles and of the geofence.
   * - ``ObstacleTracker``
     - ``obstacle_tracker.cpp``
     - Memory of perception obstacles, association and timeout. Also ``bodyToNed()``.
   * - ``AStarPlanner``
     - ``a_star_planner.cpp``
     - A* search and escape from a lethal start.
   * - ``PathPostProcessor``
     - ``path_post_processor.cpp``
     - Line-of-sight simplification.
   * - ``PlannerNode``
     - ``a_star_planner_node.cpp``
     - ROS wrapper: parameters, topics, goal queue and planning loop.


Known Limitations
-----------------

* **Circular footprint.** The boat is a circle of radius :math:`w_{boat}/2`. ``boat_length`` is not used, so the bow and stern may come closer to obstacles than the margin when the boat is not aligned with the path.
* **No heading or dynamics.** The path is purely geometric: it does not account for the turning radius or the current heading of the boat.
* **Goals can only be added.** There is no way to cancel or replace the queue other than reaching every goal or restarting the node. The ``frame_id`` of the goal is ignored: it is always taken as NED.
* **Goal validated against the static layer only.** A goal on a perception obstacle is accepted and then produces ``STOP: no se encontró camino`` until the obstacle disappears.
* **Narrow gates.** Inflation can close a gate that the boat could physically cross, and the gradient can make A* prefer to go around a narrow gate. Lower ``safety_margin`` or send the center of the gate as an intermediate goal.
* **Datum dependency.** Buoys, geofence and goals are relative to the datum. If the datum is not fixed, they shift between runs.
* **Obstacle memory never cleans itself.** With ``obstacle_timeout: 0.0``, a buoy re-reported with a new ``uuid``, or a detection that drifts beyond ``merge_distance``, becomes a second permanent obstacle. Only a restart clears it.
* **Static obstacles only.** ``Object.v_x`` and ``v_y`` are ignored: a moving boat is stamped at its last reported position.
* **No latency compensation.** Relative detections are transformed with the latest pose, even if ``usv/loc`` is stale or invalid (``ObjectList`` has no header).
* **Map border not inflated.** Without a geofence, only the cells outside the grid are lethal, so the path can run along the border of the map. Use a geofence inside the grid.
