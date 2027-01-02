Controller Gains Config
=======================

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2027-01-02

.. contents::
  :depth: 2
  :local:


Overview
--------

Each low-level controller reads its gains from its own file in ``usv_control/config/``. The meaning of each parameter is in the page of the node.

.. list-table::
   :header-rows: 1
   :widths: 25 25 50

   * - File
     - Node (top key)
     - Loaded by
   * - ``classic_pid.yaml``
     - ``classic_pid_node``
     - :doc:`los_classic_pid_launch.py <usv_software_control_launch_los_classic_pid>`
   * - ``aitsmc_new.yaml``
     - ``AITSMC_Node``
     - :doc:`los_aitsmc_launch.py <usv_software_control_launch_los_aitsmc>` and :doc:`aitsmc_launch.py <usv_software_control_launch_aitsmc>`

Two rules when editing them:

* **The top key must be the name of the node, not of the executable.** For the AITSMC they are different: the executable is ``aitsmc_new_node`` and the node is ``AITSMC_Node``. If the key does not match, ROS 2 ignores the file without any warning and the node uses its defaults.
* **Write every number with a decimal point** (``4.0``, not ``4``). The parameters are declared as ``double``, and an integer stops the node at startup.


Classic PID
-----------

``classic_pid.yaml`` has the same values as the defaults of the code, listed in :doc:`usv_software_control_classic_pid`. They are **not tuned** yet: with ``ki`` and ``kd`` at ``0.0``, both controllers are proportional only.


AITSMC
------

``aitsmc_new.yaml`` has the same values as the defaults of the code, which are the ones used on the boat:

.. list-table::
   :header-rows: 1
   :widths: 40 30 30

   * - Parameter
     - Surge (``_u``)
     - Heading (``_psi``)
   * - ``epsilon``
     - ``0.1``
     - ``0.1``
   * - ``k_alpha``
     - ``0.5``
     - ``0.5``
   * - ``k_beta``
     - ``0.5``
     - ``0.5``
   * - ``q`` / ``p``
     - ``3.0`` / ``5.0``
     - ``3.0`` / ``5.0``

It also sets ``state_timeout`` (``0.5`` s) and ``setpoint_timeout`` (``1.0`` s), which stop the thrusters when the data is old.

``k_u``, ``k_psi``, ``tc_u``, ``tc_psi`` and ``adaptive`` are left out because they have no effect in the code (see :ref:`the parameters of the node <aitsmc-parameters>`).


Applying a change
-----------------

The launch files read the installed copy of the file, and the nodes read their parameters only at startup:

.. code-block:: bash

   colcon build --packages-select usv_control
   source install/setup.bash

Then restart the launch file.
