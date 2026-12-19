AITSMC Launch
=============

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2026-12-16

.. contents::
  :depth: 2
  :local:


Overview
--------

Starts the :doc:`AITSMC node <usv_software_control_aitsmc_new>` with its gains and remaps its setpoints to the ``/guidance/desired_*`` topics. It does not start localization, guidance or the CAN interface.

* Package: ``usv_control``
* File: ``launch/aitsmc_launch.py``

.. admonition:: TODO

   [FALTA] The docstring at the top of the file says that it launches the MPC node. ``aitsmc_launch.py:1-3``


Started nodes
-------------

.. list-table::
   :header-rows: 1
   :widths: 30 35 35

   * - Node
     - Package / executable
     - Parameters
   * - ``AITSMC_Node``
     - ``usv_control`` / ``aitsmc_new_node``
     - Inline in the launch file

The launch file does not set a node name, so the node keeps the name from the code, ``AITSMC_Node``. A parameter YAML for it would need that name as its top key.


Arguments
---------

None.


Remappings
----------

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Node topic
     - Remapped to
   * - ``setpoint/velocity``
     - ``/guidance/desired_velocity``
   * - ``setpoint/heading``
     - ``/guidance/desired_heading``
   * - ``setpoint/angular_velocity``
     - ``/guidance/desired_angular_velocity``

``/guidance/desired_heading`` and ``/guidance/desired_velocity`` are published by ``los_node`` and ``mpc_node`` (not in use) and by ``teleop_aitsmc_node.py`` (joystick tests). Nothing publishes ``/guidance/desired_angular_velocity``, which the node ignores anyway. ``los_steering_node``, the guidance that follows the path of the :doc:`A* planner <usv_software_control_a_star_planner>`, publishes ``/setpoint/heading`` and ``/setpoint/velocity``.

.. admonition:: TODO

   [VERIFICAR] With these remappings, ``aitsmc_new_node`` does not receive the setpoints of ``los_steering_node``. The remappings match the old guidance (``los_node``, ``mpc_node``), not the current chain. To use the AITSMC with ``los_steering_node``, start the node without remappings (see the Usage section of the :doc:`node page <usv_software_control_aitsmc_new>`). ``aitsmc_launch.py:15-19``


Parameters
----------

The gains are written inline, as a list of dictionaries:

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Parameter
     - Value
     - Note
   * - ``k_alpha_u`` / ``k_alpha_psi``
     - ``1.0`` / ``1.0``
     -
   * - ``k_beta_u`` / ``k_beta_psi``
     - ``0.5`` / ``0.75``
     -
   * - ``epsilon_u`` / ``epsilon_psi``
     - ``0.3`` / ``0.5``
     -
   * - ``q_u``, ``p_u`` / ``q_psi``, ``p_psi``
     - ``3.0``, ``5.0``
     - Same as the defaults.
   * - ``k_u`` / ``k_psi``
     - ``1.0`` / ``0.2``
     - No effect in the current code.
   * - ``tc_u`` / ``tc_psi``
     - ``2.0`` / ``2.0``
     - No effect in the current code.
   * - ``adaptive``
     - ``1.0``
     - No effect in the current code.

See :ref:`the parameters of the node <aitsmc-parameters>` for the meaning of each one.

.. admonition:: TODO

   [FALTA] Move the gains to a YAML in ``config/``, so that they can be tuned without editing the launch file.


Usage
-----

.. code-block:: bash

   ros2 launch usv_control aitsmc_launch.py

The localization node must be running (``usv/state/pose``, ``usv/state/velocity``) and something must publish the setpoints on ``/guidance/desired_*``. To check the remapped topics:

.. code-block:: bash

   ros2 node info /AITSMC_Node

.. warning::

   Do not run this launch file together with ``classic_pid_node``: both publish to ``usv/left_thruster`` and ``usv/right_thruster``.
