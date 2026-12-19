Package
=======

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2026-12-17

.. contents::
  :depth: 2
  :local:


Overview
--------

``usv_localization`` is the ROS 2 (Humble) package that provides the state of the USV from the SBG ELLIPSE-2D. It contains the nodes that process the SBG outputs, the launch files that start them together with the driver, and the driver configuration.

* Repository: ``vanttec_usv``
* Path: ``src/usv_localization``
* Build type: ``ament_cmake``


Contents
--------

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * - Type
     - Element
     - Documentation
   * - Node
     - ``localization`` (``src/localization_node.cpp``)
     - :doc:`usv_software_localization_node`
   * - Node
     - ``mag_orientation`` (``src/mag_orientation.cpp``)
     - :doc:`usv_software_localization_mag_orientation`
   * - Launch
     - ``launch/sbg_launch.py``
     - :doc:`usv_software_localization_launch_sbg`
   * - Launch
     - ``launch/localization_launch.py``
     - :doc:`usv_software_localization_launch_localization`
   * - Launch
     - ``launch/mag_orientation_launch.py``
     - :doc:`usv_software_localization_launch_mag_orientation`
   * - Config
     - ``config/sbg_device_uart.yaml``
     - :doc:`usv_software_localization_sbg_config`
   * - Config
     - ``config/sites/`` (site files, shared with ``usv_control``)
     - :doc:`usv_software_localization_launch_localization`
   * - Launch / Config
     - ``launch/fast_lio_launch.py``, ``launch/lio_sam_launch.py``, ``launch/lio_sam_velodyne_sbg_launch.py``, ``config/params.yaml``, ``config/velodyne.yaml``
     - Not documented yet (LiDAR-inertial odometry, not in use).

The ``launch`` and ``config`` directories are installed to ``share/usv_localization``, where the launch files read them.


Dependencies
------------

Dependencies actually used by the code of the package:

.. list-table::
   :header-rows: 1
   :widths: 25 45 30

   * - Package
     - Used by
     - Needed to
   * - ``rclcpp``
     - Both nodes
     - Build and run
   * - ``std_msgs``
     - Both nodes (``Float64``)
     - Build and run
   * - ``geometry_msgs``
     - ``localization`` (``Pose2D``, ``Vector3``)
     - Build and run
   * - ``sensor_msgs``
     - ``localization`` (``Imu``)
     - Build and run
   * - ``sbg_driver``
     - Both nodes (``SbgEkfQuat``, ``SbgEkfNav``) and ``sbg_launch.py`` (``sbg_device`` executable)
     - Build and run
   * - ``tf2``
     - Both nodes (``Matrix3x3::getRPY``)
     - Build and run
   * - ``tf2_geometry_msgs``
     - Both nodes
     - Build and run
   * - ``usv_interfaces``
     - ``localization`` (``UsvLoc``)
     - Build and run
   * - ``ros2launch``
     - All launch files
     - Run

``sbg_driver`` is built from the submodule in ``src/deps/sbg_ros2_driver``. ``usv_interfaces`` is a package of the same repository.

Declaration
***********

Every dependency in the table is declared in ``package.xml``: the ones needed to build as ``depend``, and the ones only needed at runtime as ``exec_depend``. ``CMakeLists.txt`` finds exactly the packages used by the two executables.

.. admonition:: TODO

   [FALTA] ``package.xml`` has no license. Confirm which license the team uses. ``package.xml:8``


Building
--------

From the root of the workspace, build the package together with the packages it depends on:

.. code-block:: bash

   colcon build --packages-up-to usv_localization
   source install/setup.bash

* ``--packages-up-to`` builds ``usv_localization`` and every package it declares as a dependency, in the right order.
* colcon searches for packages recursively from the workspace root, so it also finds ``sbg_driver`` in ``src/deps/sbg_ros2_driver``. It does not search inside a package or in folders with a ``COLCON_IGNORE`` file (``build/``, ``install/`` and ``log/`` have one). To check which packages it finds: ``colcon list``.

.. note::

   ``--packages-up-to`` only follows the dependencies declared in ``package.xml``.
