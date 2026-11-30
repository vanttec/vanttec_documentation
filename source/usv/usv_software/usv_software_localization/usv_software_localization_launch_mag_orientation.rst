Magnetometer Orientation Launch
===============================

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2026-11-27

.. contents::
  :depth: 2
  :local:


Overview
--------

Starts the SBG driver and the :doc:`magnetometer orientation node <usv_software_localization_mag_orientation>`, which publishes the heading of the USV. It is intended for operation without GNSS, such as indoor pool tests, where the magnetometer is the heading source.

* Package: ``usv_localization``
* File: ``launch/mag_orientation_launch.py``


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
   * - ``mag_orientation_node``
     - ``usv_localization`` / ``mag_orientation``
     - This launch file

Both nodes print their output to the console (``output='screen'``).


Arguments
---------

This launch file has no arguments.


Configuration files
-------------------

* ``config/sbg_device_uart.yaml``, loaded by the included ``sbg_launch.py``. See :doc:`usv_software_localization_sbg_config`.

The node itself has no parameters.


Usage
-----

.. code-block:: bash

   ros2 launch usv_localization mag_orientation_launch.py

To check that the heading is published:

.. code-block:: bash

   ros2 topic hz /usv/mag_heading

See the :doc:`node page <usv_software_localization_mag_orientation>` for the full verification procedure.

.. note::

   The magnetometer must be calibrated on site before relying on the heading. See :ref:`Magnetometer <sbg-config-magnetometer>`.

.. warning::

   Do not run this launch file together with another launch file that also starts the SBG driver (e.g., ``localization_launch.py`` or ``usv_utils/launch/boat_launch.py``). Two drivers would try to communicate with the same sensor.
