A* Planner Config
=================

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2026-12-31

.. contents::
  :depth: 2
  :local:


Overview
--------

The parameters of the :doc:`A* planner node <usv_software_control_a_star_planner>` are split in two files, loaded by the :doc:`A* Planner Launch <usv_software_control_launch_a_star_planner>`:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - File
     - Content
   * - ``usv_control/config/a_star_planner.yaml``
     - **General** parameters: boat, inflation, perception, A*, shortcut, rates. The same at every site.
   * - ``usv_localization/config/sites/<site>.yaml``
     - **Per-site** parameters: map bounds, geofence and fixed buoys, in NED relative to the datum of the same file.

The rule used to split them: what depends on the place goes in the site file; everything else goes in the general file. Values derived from others (number of cells, lethal radius) are computed in the code, not written in the YAML. The meaning of each parameter is in the :doc:`node page <usv_software_control_a_star_planner>`.


General configuration
---------------------

``config/a_star_planner.yaml``:

.. list-table::
   :header-rows: 1
   :widths: 30 20 50

   * - Parameter
     - Value
     - Notes
   * - ``frame_id``
     - ``"ned"``
     -
   * - ``publish_rate``
     - ``2.0`` Hz
     -
   * - ``loc_timeout``
     - ``1.0`` s
     -
   * - ``require_valid_position``
     - ``true``
     - Overridden to ``false`` in ``sim.yaml`` and ``default.yaml``.
   * - ``resolution``
     - ``0.2`` m
     - The number of cells depends on the bounds of the site: 500 × 500 for ``sim`` and ``default`` (±50 m), 150 × 150 for ``presa`` (±15 m).
   * - ``boat_width`` / ``boat_length``
     - ``0.6`` / ``1.0`` m
     - Size of the current hull.
   * - ``safety_margin``
     - ``0.3`` m
     - Gives :math:`r_{lethal} = 0.7` m.
   * - ``influence_radius`` / ``decay``
     - ``1.5`` m / ``2.0`` 1/m
     -
   * - ``objects_topic`` / ``objects_in_world``
     - ``"/obj_list_global"`` / ``true``
     - NED list of ``global_obstacle_register_node``.
   * - ``obstacle_types``
     - ``["round", "marker", "boat", "picture"]``
     - Types published by the register.
   * - ``obstacle_radii``
     - ``[0.25, 0.25, 0.5, 0.25]`` m
     - See TODO below.
   * - ``buoy_radius``
     - ``0.15`` m
     -
   * - ``sensor_x`` / ``sensor_y``
     - ``0.0`` / ``0.0`` m
     - Unused while ``objects_in_world`` is ``true``.
   * - ``merge_distance``
     - ``1.0`` m
     -
   * - ``obstacle_timeout``
     - ``0.0`` s
     - Obstacles are never forgotten.
   * - ``cost_weight``
     - ``1.0``
     -
   * - ``cost_threshold``
     - ``100``
     -
   * - ``goal_reached_threshold``
     - ``0.5`` m
     -

.. admonition:: TODO

   [FALTA] ``obstacle_radii`` are provisional: they are the sizes of the RViz markers of the register, not of the real objects. Measure the real buoys. ``a_star_planner.yaml:29``


Site files
----------

Site files live in ``usv_localization`` because they also hold the datum of the :doc:`localization node <../usv_software_localization/usv_software_localization_node>`. Each node only reads the section with its name:

.. code-block:: yaml

   localization_node:
     ros__parameters:
       use_fixed_datum: true
       datum_lat: 0.0          # [deg]
       datum_lon: 0.0          # [deg]

   a_star_planner_node:
     ros__parameters:
       x_min: -15.0            # [m] North
       x_max: 15.0
       y_min: -15.0            # [m] East
       y_max: 15.0
       geofence: [x1, y1, x2, y2, x3, y3]   # [m] vertices in order
       buoys: [x1, y1, r1, x2, y2, r2]      # [m]

The buoys and the geofence are relative to the datum of the same file. If the datum changes, they must be measured again.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - File
     - Content
   * - ``default.yaml``
     - Used when no ``site`` is given to the planner launch. ``require_valid_position: false``, map of ±50 m, no fixed buoys and no geofence. It has no ``localization_node`` section.
   * - ``sim.yaml``
     - Gazebo. Automatic datum, ``require_valid_position: false``, map of ±50 m. No fixed buoys and no geofence: obstacles come only from perception.
   * - ``presa.yaml``
     - Dam. Template: map of ±15 m, no datum, geofence or buoys yet.
   * - ``tests/s01_libre.yaml`` … ``tests/s12_timeout.yaml``
     - Test scenarios for Gazebo, each with its goal and expected result at the top.

.. admonition:: TODO

   [FALTA] ``presa.yaml`` is still a template: fill in the datum, the map bounds, the geofence and the buoys at the dam.

Writing arrays
**************

ROS 2 infers the type of an array parameter from its values:

* Write every number with a decimal point (``5.0``, not ``5``). An array that mixes integers and doubles is rejected.
* Do not write empty lists (``[]``): the type cannot be inferred. If there are no buoys or no geofence, comment out the line.

Creating a site
***************

1. Copy ``presa.yaml`` with the name of the new site and install it: ``colcon build --packages-select usv_localization``.
2. Fix the datum as described in *Obtaining a fixed datum* in the :doc:`localization node page <../usv_software_localization/usv_software_localization_node>`, with the boat stationary at a recognizable spot (e.g., the dock).
3. With the datum fixed, ``usv/loc`` already gives NED. Take the boat to each corner of the safe area (``geofence``) and to each buoy (``buoys``) and write down :math:`x, y`. ``usv/loc`` gives the position computed by the SBG, not the position of the bow: if you touch the buoy with the bow, correct by the distance between the bow and the sensor.
4. Set ``x_min`` … ``y_max`` so that they cover the geofence with a few meters to spare.
5. Launch the planner with ``site:=<site>`` and check the startup log.
6. Send a test goal and tune ``safety_margin`` and ``cost_weight`` if needed.
