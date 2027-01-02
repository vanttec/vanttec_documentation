Package
=======

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2027-01-02

.. contents::
  :depth: 2
  :local:


Overview
--------

``usv_control`` is the ROS 2 (Humble) package that holds the guidance, control and path planning of the USV. It contains the low-level controllers that turn heading and velocity references into thruster commands, the line-of-sight guidance that produces those references from a path, and the A* planner that builds the path around the obstacles.

* Repository: ``vanttec_usv``
* Path: ``src/usv_control``
* Build type: ``ament_cmake``

The package also contains many nodes, launch files and scripts from previous years that are not used on the boat today. They are listed below and will be documented later, with lower priority.


Contents
--------

In use
******

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * - Type
     - Element
     - Documentation
   * - Node
     - ``a_star_planner_node`` (``src/a_star_planner_node.cpp``, with its classes in ``src/planning/`` and ``include/usv_control/planning/``)
     - :doc:`usv_software_control_a_star_planner`
   * - Node
     - ``aitsmc_new_node`` (``src/aitsmc_new_node.cpp``)
     - :doc:`usv_software_control_aitsmc_new`
   * - Node
     - ``classic_pid_node`` (``src/classic_pid_node.cpp``)
     - :doc:`usv_software_control_classic_pid`
   * - Node
     - ``los_steering_node`` (``src/los_steering_node.cpp``)
     - :doc:`usv_software_control_los_path`
   * - Launch
     - ``launch/usv_control_launch.py`` (planner, LOS and controller)
     - :doc:`usv_software_control_launch_usv_control`
   * - Launch
     - ``launch/a_star_planner_launch.py``
     - :doc:`usv_software_control_launch_a_star_planner`
   * - Launch
     - ``launch/los_classic_pid_launch.py``
     - :doc:`usv_software_control_launch_los_classic_pid`
   * - Launch
     - ``launch/los_aitsmc_launch.py``
     - :doc:`usv_software_control_launch_los_aitsmc`
   * - Launch
     - ``launch/aitsmc_launch.py`` (joystick)
     - :doc:`usv_software_control_launch_aitsmc`
   * - Config
     - ``config/a_star_planner.yaml``
     - :doc:`usv_software_control_config_a_star_planner`
   * - Config
     - ``config/classic_pid.yaml``, ``config/aitsmc_new.yaml``
     - :doc:`usv_software_control_config_controllers`
   * - Tests
     - ``test/`` (6 gtests of the A* planner)
     - :ref:`Unit tests <a-star-unit-tests>`
   * - Library
     - ``libs/usv_libs`` (submodule): ``AITSMC_NEW`` and ``ClassicPID``
     - `usv_libs`_

.. _usv_libs:

usv_libs
********

``libs/usv_libs`` is a git submodule with the controllers and the boat model as plain C++ classes, without ROS. The nodes only read the topics, call the class and publish the result. It is compiled as the ``usv_libs`` library and linked to every controller node.

.. list-table::
   :header-rows: 1
   :widths: 22 33 45

   * - Class
     - File (``src/``)
     - Used by
   * - ``AITSMC_NEW``
     - ``control/AITSMC_NEW.cpp``
     - ``aitsmc_new_node`` (in use, see :doc:`usv_software_control_aitsmc_new`)
   * - ``ClassicPID``
     - ``control/ClassicPID.cpp``
     - ``classic_pid_node`` (in use, see :doc:`usv_software_control_classic_pid`)
   * - ``AITSMC``
     - ``control/AITSMC.cpp``
     - ``aitsmc_node`` (not in use)
   * - ``ASMC``
     - ``control/ASMC.cpp``
     - ``asmc_node`` (not in use)
   * - ``PID``
     - ``control/PID.cpp``
     - ``pid_node`` (not in use)
   * - ``DynamicModel``
     - ``model/dynamic_model.cpp``
     - ``dynamic_model_node`` (not in use)
   * - ``WindAndWaves``
     - ``perturbances/wind_and_waves.cpp``
     - No node (wind and wave disturbance model)
   * - ``ControllerUtils`` (namespace)
     - ``utils/ControllerUtils.cpp``
     - No node (helpers to simulate ``ASMC`` with ``DynamicModel``, meant for the Python bindings)
   * - ``USVModel``, state and setpoint structs
     - ``control/datatypes.h``
     - The controllers above

The submodule also has its own gtests (``test/``, built as ``USV_Tests`` every time, which is why GTest is a build dependency) and Python bindings that are commented out in its ``CMakeLists.txt``.

Not in use
**********

Kept in the repository in case they become useful again. Each one is described briefly in :doc:`usv_software_control_not_in_use`.

* Nodes: ``aitsmc_node``, ``asmc_node``, ``pid_node``, ``los_node``, ``waypoint_handler_node``, ``a_star_avoidance_node``, ``mpc_node``, ``spline_publisher_node``, ``path_publisher_node``, ``dynamic_model_node``, ``kinematic_model_node``, ``usv_tf2_broadcaster_node``.
* Launch files: ``aitsmc_nmpc_sim_launch.py``, ``aitsmc_testing_launch.py``, ``all_launch.py``, ``control_sim_launch.py``, ``gazebo_control1_launch.py``, ``gazebo_control2_launch.py``, ``mpc_launch.py``, ``obstacles_mpc_launch.py``, ``pid_launch.py``, ``teleop_launch.py``, ``test_control_shape_follower_launch.py``.
* Config files: ``weights.yaml``, ``path_config.yaml``.
* Scripts: ``scripts/teleop/``, ``scripts/gui/``, ``scripts/acados/``, ``scripts/deprecated/``.
* Sources: ``src/deprecated/``, ``src/utils/CatmulRom``.
* Libraries: ``libs/a-star``, ``libs/fatrop``, ``libs/rockit`` (submodules).

.. note::

   ``mpc_launch.py``, ``gazebo_control2_launch.py`` and ``aitsmc_nmpc_sim_launch.py`` fail on ``develop``: they start ``mpc_node``, which is commented out in ``CMakeLists.txt`` because it requires acados. They are kept because the MPC may be used again, and they print a warning when launched. See :doc:`mpc_acados/mpc_acados` to build ``mpc_node``.

The ``config``, ``launch`` and ``scripts`` directories are installed to ``share/usv_control``.


Dependencies
------------

Dependencies used by the elements in use:

.. list-table::
   :header-rows: 1
   :widths: 25 45 30

   * - Package
     - Used by
     - Needed to
   * - ``rclcpp``
     - All nodes
     - Build and run
   * - ``std_msgs``
     - ``aitsmc_new_node``, ``classic_pid_node``, ``los_steering_node`` (``Float64``, ``UInt16``)
     - Build and run
   * - ``geometry_msgs``
     - All nodes (``Pose2D``, ``Vector3``, ``PoseStamped``)
     - Build and run
   * - ``nav_msgs``
     - ``a_star_planner_node``, ``los_steering_node`` (``Path``)
     - Build and run
   * - ``usv_interfaces``
     - ``a_star_planner_node`` (``UsvLoc``, ``ObjectList``)
     - Build and run
   * - Eigen 3
     - ``los_steering_node`` and ``usv_libs``
     - Build
   * - GTest
     - ``usv_libs`` (its ``CMakeLists.txt`` always builds its own tests)
     - Build
   * - ``ament_cmake_gtest``
     - Tests of the A* planner
     - Test
   * - ``usv_localization``
     - ``a_star_planner_launch.py`` (site files in ``config/sites/``)
     - Run
   * - ``launch``, ``launch_ros``, ``ros2launch``
     - Launch files
     - Run

``usv_libs`` and ``a-star`` are git submodules in ``libs/``. ``usv_interfaces`` and ``usv_localization`` are packages of the same repository.

Declaration
***********

Every package that ``CMakeLists.txt`` needs is declared in ``package.xml``: the ones used by the C++ code as ``depend``, and the ones only needed by the launch files and scripts as ``exec_depend``. The license is MIT, like the repository.


Building
--------

The package needs its submodules. After cloning the repository:

.. code-block:: bash

   git submodule update --init src/usv_control/libs/usv_libs src/usv_control/libs/a-star

Then, from the root of the workspace:

.. code-block:: bash

   MAKEFLAGS="-j4" colcon build --packages-up-to usv_control
   source install/setup.bash

* ``git submodule update --init`` downloads ``usv_libs`` and ``a-star``. ``CMakeLists.txt`` adds both with ``add_subdirectory``, so the build fails without them even though ``a-star`` is only used by a node that is not in use.
* ``MAKEFLAGS="-j4"`` compiles at most 4 files at a time. Without a limit, the build uses every core and can run out of memory.
* ``--packages-up-to`` builds ``usv_control`` and every package it declares as a dependency. Through ``usv_localization`` this includes ``sbg_driver``.
* colcon searches for packages recursively from the workspace root, so it also finds ``sbg_driver`` in ``src/deps/sbg_ros2_driver``. To check which packages it finds: ``colcon list``.

To run the tests of the A* planner:

.. code-block:: bash

   colcon test --packages-select usv_control
   colcon test-result --verbose
