Magnetometer Orientation Node
=============================

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2026-11-27

.. contents::
  :depth: 2
  :local:


Overview
--------

The magnetometer orientation node republishes the heading estimated by the EKF of the SBG ELLIPSE-2D as a single value. The node does not process magnetometer data itself: the SBG fuses the magnetometer with the inertial sensors, and the node only extracts the yaw from ``/sbg/ekf_quat`` and publishes it in :math:`[-\pi, \pi]`. It is intended for environments where the GNSS signal is weak or unavailable, such as indoor pools, where the position and velocity of the :doc:`localization node <usv_software_localization_node>` are not reliable.

* Package: ``usv_localization``
* Executable: ``mag_orientation``
* Source: ``usv_localization/src/mag_orientation.cpp``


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
   * - ``/sbg/ekf_quat``
     - ``sbg_driver/SbgEkfQuat``
     - Attitude (roll, pitch, yaw) and status flags.

Published topics
****************

.. list-table::
   :header-rows: 1
   :widths: 25 30 45

   * - Topic
     - Type
     - Usage
   * - ``usv/mag_heading``
     - ``usv_interfaces/Heading``
     - Heading of the USV with the SBG status flags. Published once per received ``/sbg/ekf_quat`` message.

``usv_interfaces/Heading`` fields:

.. list-table::
   :header-rows: 1
   :widths: 25 20 55

   * - Field
     - Type
     - Description
   * - ``header.stamp``
     - ``builtin_interfaces/Time``
     - Copied from the ``/sbg/ekf_quat`` message, i.e., the time the driver received the measurement.
   * - ``header.frame_id``
     - ``string``
     - ``"ned"``.
   * - ``status``
     - ``uint8``
     - SBG EKF solution mode (0 to 4).
   * - ``heading_valid``
     - ``bool``
     - Heading error below 1°.
   * - ``mag_ref_used``
     - ``bool``
     - Magnetometer used and valid in the solution for the last 3 s.
   * - ``yaw``
     - ``float64``
     - Yaw angle :math:`\psi` [rad] from the SBG EKF, in :math:`[-\pi, \pi]`.


Working Principle
-----------------

Attitude
********

Roll, pitch and yaw are extracted from the ``/sbg/ekf_quat`` quaternion with ``tf2::Matrix3x3::getRPY``. The yaw :math:`\psi` lies in :math:`[-\pi, \pi]` and follows the :ref:`NED convention <sbg-config-frames>`: :math:`\psi = 0` when the bow points north, positive clockwise. The north reference depends on the SBG heading source: magnetic north with the :ref:`magnetometer <sbg-config-magnetometer>`, true north with :ref:`dual antennas <sbg-config-gnss>`.

Only yaw is published in the ``usv/mag_heading`` topic, as roll and pitch are not used in the USV's control system.



Failure Behavior
----------------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Situation
     - Behavior
   * - No ``/sbg/ekf_quat`` messages received
     - The node does not publish any heading until the first message is received.
   * - ``/sbg/ekf_quat`` messages stop
     - The node stops publishing. It resumes with the next message, whether its status flags are valid or not. No warning is logged.
   * - Unreliable heading: ``solution_mode < 2``, ``heading_valid`` is ``false``, or ``mag_ref_used`` is ``false``
     - The heading is published anyway, with the flags in the message so subscribers can decide how to use it. The node also logs a warning every 5 s with the solution mode and both flags.
   * - Magnetic interference due to nearby metallic objects or magnetic fields.
     - With ``magnetometerRejectMode: 1``, the SBG rejects magnetometer measurements that are inconsistent with its current estimate, and ``mag_ref_used`` becomes ``false``. The heading is then propagated by integrating the gyroscope and drifts over time.

These conditions correspond to the ``status``, ``heading_valid`` and ``mag_ref_used`` fields of the message:

* ``solution_mode >= 2``: the EKF runs at least in AHRS mode (``2``), meaning a heading reference is available and the full orientation is estimated.
* ``heading_valid``: the estimated heading error is below 1°.
* ``mag_ref_used``: the magnetometer has been used and valid in the solution for the last 3 s.

.. note::

   A magnetometer calibration compensates hard iron and soft iron distortions that stay fixed relative to the sensor, including steel parts of the USV that can rotate the heading by tens of degrees. It cannot compensate distortions that change over time, such as wiring or thrusters with varying current, or sources that do not move with the USV, such as the steel structure of a pool.


Usage
-----

.. code-block:: bash

   ros2 launch usv_localization mag_orientation_launch.py

The launch file starts the SBG driver (``sbg_launch.py`` with ``config/sbg_device_uart.yaml``, see :doc:`usv_software_localization_sbg_config`) and the node.

.. note::

   A magnetometer calibration is mandatory when the magnetometer is the heading source. Perform it on site, with the sensor in its final position on the USV and all electronics powered on. Keep the sensor away from high-current equipment, radios and moving metal parts.


Verification
------------

1. Check that the heading is published at the expected rate:

   .. code-block:: bash

      ros2 topic hz /usv/mag_heading

   The rate should be approximately 200 Hz, since one message is published for every ``/sbg/ekf_quat`` message (``log_ekf_quat: 1``, see :ref:`SBG logs <sbg-config-logs>`).

2. Check that the values lie in :math:`[-\pi, \pi]`:

   .. code-block:: bash

      ros2 topic echo /usv/mag_heading

   The ``stamp`` must change in every message, and the flags must be consistent with the conditions in `Failure Behavior`_.

3. Check the convention by pointing the bow in each direction. Use a compass set to magnetic north, since the SBG measures magnetic heading.

   .. list-table::
      :header-rows: 1
      :widths: 40 60

      * - Bow pointing to
        - Expected value [rad]
      * - North
        - :math:`\approx 0`
      * - East
        - :math:`\approx \pi/2`
      * - South
        - :math:`\approx \pm\pi` (jumps between :math:`\pi` and :math:`-\pi`)
      * - West
        - :math:`\approx -\pi/2`

During the test, the node should not log the unreliable heading warning (see `Failure Behavior`_). If it does, check the magnetometer calibration.


Known Limitations
-----------------

* **Magnetic north.** With the magnetometer as heading source, the heading is referenced to magnetic north, not true north. The difference is the local magnetic declination.
* **Discontinuity at** :math:`\pm\pi`. When the bow points south, the value jumps between :math:`\pi` and :math:`-\pi`. Angle errors computed from this value must be wrapped, e.g., with :math:`\operatorname{atan2}(\sin e, \cos e)`.
* **External distortions.** The magnetometer calibration does not compensate sources that do not move with the USV, such as the steel structure of a pool (see :ref:`Magnetometer <sbg-config-magnetometer>`).
* **Yaw only.** Roll and pitch are computed but discarded.
