A* Planner Launch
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

Starts the :doc:`A* planner node <usv_software_control_a_star_planner>` with its general configuration and the parameters of one site. It does not start localization: the :doc:`Localization Launch <../usv_software_localization/usv_software_localization_launch_localization>` must be running with the **same site**, so that the planner and the localization node share the datum.

* Package: ``usv_control``
* File: ``launch/a_star_planner_launch.py``


Started nodes
-------------

.. list-table::
   :header-rows: 1
   :widths: 30 35 35

   * - Node
     - Package / executable
     - Parameter files
   * - ``a_star_planner_node``
     - ``usv_control`` / ``a_star_planner_node``
     - ``a_star_planner.yaml``, then ``<site>.yaml``

The node prints its output to the console (``output='screen'``).


Arguments
---------

.. list-table::
   :header-rows: 1
   :widths: 20 15 65

   * - Argument
     - Default
     - Description
   * - ``site``
     - ``default``
     - Name of a site file in ``usv_localization/config/sites/``, without the ``.yaml`` extension (e.g., ``presa``, ``sim``, ``tests/s04_puerta_2m``).

.. warning::

   ``default.yaml`` sets ``require_valid_position: false``, like ``sim.yaml``: the planner runs even when the position is not valid. Without a GNSS fix, the localization node publishes :math:`x = y = 0`, and the planner takes that as the real position of the boat. It also has no geofence and no fixed buoys. At the dam use ``site:=presa``, which keeps ``require_valid_position: true``.


Configuration files
-------------------

Both files are read from the installed share directories, in this order:

1. ``usv_control/config/a_star_planner.yaml``: general parameters, the same at every site.
2. ``usv_localization/config/sites/<site>.yaml``: map bounds, geofence and fixed buoys of the site.

If a parameter appears in both files, the site file wins because it is loaded last. See :doc:`usv_software_control_config_a_star_planner` for the content of both files.

If the site file does not exist, the launch fails before starting the node.


Usage
-----

Simulation:

.. code-block:: bash

   ros2 launch usv_localization localization_launch.py site:=sim
   ros2 launch usv_control a_star_planner_launch.py site:=sim

On the boat, at the dam:

.. code-block:: bash

   ros2 launch usv_localization localization_launch.py site:=presa
   ros2 launch usv_control a_star_planner_launch.py site:=presa

Without a site (loads ``default.yaml``):

.. code-block:: bash

   ros2 launch usv_control a_star_planner_launch.py

Test scenarios (see :ref:`Simulation scenarios <a-star-sim-scenarios>`):

.. code-block:: bash

   ros2 launch usv_control a_star_planner_launch.py site:=tests/s02_boya_unica

To check that the node started correctly, look at the startup log: it reports the lethal radius, the grid size, and the number of buoys and geofence vertices loaded.

.. note::

   Parameters are only read at startup. After editing a YAML, restart the launch. With ``colcon build --symlink-install`` there is no need to rebuild. A **new** site file must be installed first: ``colcon build --packages-select usv_localization``.
