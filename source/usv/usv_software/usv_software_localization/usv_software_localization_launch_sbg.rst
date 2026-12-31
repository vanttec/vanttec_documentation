SBG Driver Launch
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

Starts only the SBG driver for the ELLIPSE-2D, configured with the ``usv_localization`` configuration file. It is the base launch file of the package: :doc:`localization_launch.py <usv_software_localization_launch_localization>` and :doc:`mag_orientation_launch.py <usv_software_localization_launch_mag_orientation>` include it. It can also be run on its own, for example to check the sensor or to record a rosbag of the SBG topics.

* Package: ``usv_localization``
* File: ``launch/sbg_launch.py``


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
     - This launch file

The node prints its output to the console (``output='screen'``). The topics it publishes are listed in :ref:`SBG logs <sbg-config-logs>` and :ref:`Standard ROS topics <sbg-config-ros-topics>`.


Arguments
---------

This launch file has no arguments.


Configuration files
-------------------

* ``config/sbg_device_uart.yaml``, read from the installed share directory of ``usv_localization``. See :doc:`usv_software_localization_sbg_config`.

Because this file sets ``confWithRos: true``, the driver writes its sensor configuration to the ELLIPSE-2D at startup (see :ref:`Configuration mode <sbg-config-confwithros>`).

.. note::

   ``usv_control`` has its own ``sbg_launch.py`` with a different configuration file, which does not write to the sensor. See :ref:`Other SBG configuration files <sbg-config-other-files>`.


Usage
-----

.. code-block:: bash

   ros2 launch usv_localization sbg_launch.py

To check that the driver is running:

.. code-block:: bash

   ros2 topic hz /sbg/ekf_quat

The rate should be approximately 200 Hz. At startup, the console shows which settings were written to the sensor (``... updated on the device``) and which are not supported (``... is not available for the connected device``).

.. warning::

   Only one SBG driver can communicate with the sensor at a time. Do not run this launch file together with another launch file that also starts the driver (e.g., ``localization_launch.py``, ``mag_orientation_launch.py`` or ``usv_utils/launch/boat_launch.py``). On the boat, a service already starts a driver when the Jetson boots: see :ref:`localization-service`.
