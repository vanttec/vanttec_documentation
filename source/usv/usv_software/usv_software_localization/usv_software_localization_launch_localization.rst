Localization Launch
===================

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2026-12-31

.. contents::
  :depth: 2
  :local:


Overview
--------

Starts the SBG driver and the :doc:`localization node <usv_software_localization_node>`, which publishes the state of the USV (``usv/loc``, ``usv/state/pose``, ``usv/state/velocity``). Optionally, it loads a site file with the node parameters, for example to use a fixed datum.

* Package: ``usv_localization``
* File: ``launch/localization_launch.py``


Started nodes
-------------

.. list-table::
   :header-rows: 1
   :widths: 30 30 40

   * - Node
     - Package / executable
     - Started by
   * - ``sbg_device``
     - ``sbg_driver`` / ``sbg_device``
     - Included :doc:`sbg_launch.py <usv_software_localization_launch_sbg>`
   * - ``localization_node``
     - ``usv_localization`` / ``localization``
     - This launch file

Both nodes print their output to the console (``output='screen'``).


Arguments
---------

.. list-table::
   :header-rows: 1
   :widths: 20 15 65

   * - Argument
     - Default
     - Description
   * - ``site``
     - ``''``
     - Name of a site file in ``usv_localization/config/sites/``, without the ``.yaml`` extension (e.g., ``presa``, ``sim``, ``tests/s04_puerta_2m``). Empty: no parameter file is loaded and the node uses its defaults (automatic datum).

The site file is read from the installed share directory of ``usv_localization``.

.. note::

   Site files describe a whole operating area: besides the ``localization_node`` datum, they hold the parameters of ``a_star_planner_node`` (map bounds, geofence, buoys), which are expressed in NED relative to that datum. They live in ``usv_localization``, and ``usv_control`` depends on this package to load them.


Configuration files
-------------------

* ``config/sbg_device_uart.yaml``, loaded by the included ``sbg_launch.py``. See :doc:`usv_software_localization_sbg_config`.
* ``config/sites/<site>.yaml``, only when ``site`` is set.

A site file holds the parameters of several nodes (e.g., ``a_star_planner_node``). The localization node only reads its own section:

.. code-block:: yaml

   localization_node:
     ros__parameters:
       use_fixed_datum: true
       datum_lat: 0.0      # [deg]
       datum_lon: 0.0      # [deg]
       origin_samples: 250

The meaning of each parameter and the procedure to obtain a fixed datum are described in the :doc:`node page <usv_software_localization_node>`.


.. _localization-service:

Automatic start on the boat
---------------------------

The Jetson runs ``localization_ros.service`` when it boots, and this service starts its own ``sbg_device``. Anything else that opens the sensor (a launch file started by hand, sbgCenter or the magnetometer calibration) conflicts with it.

Stop the service first and check that the port is free:

.. code-block:: bash

   sudo systemctl stop localization_ros.service
   sudo fuser -v /dev/ttyIMU      # must print nothing

It starts again with the next boot, or with:

.. code-block:: bash

   sudo systemctl start localization_ros.service

If two processes read the port at the same time, the driver prints many ``SBG_INVALID_FRAME`` errors and stops with ``SBG_TIME_OUT``.


Usage
-----

Automatic datum:

.. code-block:: bash

   ros2 launch usv_localization localization_launch.py

Parameters from a site file:

.. code-block:: bash

   ros2 launch usv_localization localization_launch.py site:=presa

To check that the node is publishing:

.. code-block:: bash

   ros2 topic hz /usv/state/pose

.. warning::

   Only one SBG driver can communicate with the sensor at a time. Do not run this launch file together with another launch file that also starts the driver (e.g., ``mag_orientation_launch.py`` or ``usv_utils/launch/boat_launch.py``).
