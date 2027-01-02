Localization Node
=================

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2027-01-02

.. contents::
  :depth: 2
  :local:


Overview
--------

The localization node condenses the outputs of the SBG ELLIPSE2-D into a single, consistent vehicle state for the control and planning layers. It converts the geodetic position reported by the SBG EKF into a local North-East-Down (NED) frame, extracts the attitude from the EKF quaternion, and expresses the vehicle velocity in the body frame.

* Package: ``usv_localization``
* Executable: ``localization``
* Source: ``src/usv_localization/src/localization_node.cpp``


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
   * - ``/sbg/ekf_nav``
     - ``sbg_driver/SbgEkfNav``
     - Latitude, longitude and NED velocity. Triggers every publication.
   * - ``/sbg/ekf_quat``
     - ``sbg_driver/SbgEkfQuat``
     - Attitude (roll, pitch, yaw) and status flags.
   * - ``/imu/data``
     - ``sensor_msgs/Imu``
     - Yaw rate :math:`r` (``angular_velocity.z``). Built by the driver from the SBG logs, see :ref:`Standard ROS topics <sbg-config-ros-topics>`.

Published topics
****************

All topics are published at the rate of ``/sbg/ekf_nav`` (main loop of the ELLIPSE, 200 Hz, with ``log_ekf_nav: 1``; see :ref:`SBG logs <sbg-config-logs>`).

.. list-table::
   :header-rows: 1
   :widths: 25 30 45

   * - Topic
     - Type
     - Content
   * - ``usv/loc``
     - ``usv_interfaces/UsvLoc``
     - Full state with SBG status flags (see below).
   * - ``usv/state/pose``
     - ``geometry_msgs/Pose2D``
     - :math:`x` [m], :math:`y` [m], :math:`\theta = \psi` [rad].
   * - ``usv/state/velocity``
     - ``geometry_msgs/Vector3``
     - Body-frame velocities: ``x`` = :math:`u` (surge) [m/s], ``y`` = :math:`v` (sway) [m/s], ``z`` = :math:`r` (yaw rate) [rad/s].

.. note::
   ``usv/state/velocity`` uses ``Vector3`` as a container for :math:`(u, v, r)`. The fields do not represent a 3D vector.

UsvLoc message
**************

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Type
     - Description
   * - ``header``
     - ``Header``
     - ``frame_id = "ned"``, stamp at reception time.
   * - ``status``
     - ``uint8``
     - SBG solution mode (``4`` = full navigation).
   * - ``latitud`` / ``longitud``
     - ``float64``
     - Geodetic position [deg].
   * - ``position_valid``
     - ``bool``
     - Position error :math:`\leq` 10 m.
   * - ``x`` / ``y``
     - ``float64``
     - Local NED position relative to the datum [m].
   * - ``attitude_valid``
     - ``bool``
     - Roll/pitch error :math:`<` 0.5°.
   * - ``heading_valid``
     - ``bool``
     - Heading error :math:`\leq` 1°.
   * - ``roll`` / ``pitch`` / ``yaw``
     - ``float64``
     - Attitude [rad].

Parameters
**********

.. list-table::
   :header-rows: 1
   :widths: 25 12 13 50

   * - Parameter
     - Type
     - Default
     - Description
   * - ``use_fixed_datum``
     - ``bool``
     - ``false``
     - ``true``: datum taken from ``datum_lat``/``datum_lon``. ``false``: datum computed from the first valid fixes.
   * - ``datum_lat``
     - ``double``
     - ``0.0``
     - Datum latitude [deg]. Only used when ``use_fixed_datum`` is ``true``.
   * - ``datum_lon``
     - ``double``
     - ``0.0``
     - Datum longitude [deg]. Only used when ``use_fixed_datum`` is ``true``.
   * - ``origin_samples``
     - ``int``
     - ``1``
     - Number of valid fixes averaged to compute the automatic datum. Must be :math:`\geq 1`.


Working Principle
-----------------

Status validation
*****************

A measurement is considered reliable when the SBG reports ``solution_mode == 4`` (full navigation) together with the corresponding validity flags (``position_valid``, ``attitude_valid``, ``heading_valid``). When this condition is not met, the node logs a throttled warning (every 5 s) and **publishes the data anyway**. Downstream nodes that require reliable data must check the flags in ``usv/loc``.

Datum
*****

The origin of the local NED frame (datum) is defined in one of two ways:

* **Automatic** (``use_fixed_datum: false``): the node averages the first ``origin_samples`` fixes with ``solution_mode == 4`` and ``position_valid``. Until the datum is set, :math:`x` and :math:`y` are published as ``0.0`` with ``position_valid: false`` (see `Failure Behavior`_). The resulting values are printed to the console.
* **Fixed** (``use_fixed_datum: true``): the datum is read from ``datum_lat`` and ``datum_lon``. The local map is identical across runs, so waypoints, buoys and geofences defined in NED remain valid.

.. warning::

   Do not restart this node while the planner has an active goal. With the automatic datum, the restart moves the origin to the current position of the boat, so the same goal points to another place, and the boat :ref:`resumes by itself <a-star-publication>`. In simulation, the goal moved 16 m. On the water, use a fixed datum.

Geodetic to NED conversion
**************************

The position is projected onto a plane tangent to the Earth at the datum (equirectangular approximation), with mean Earth radius :math:`R = 6\,371\,000` m:

.. math::

   x_N = (\phi - \phi_0)\, R

   y_E = (\lambda - \lambda_0)\, \cos\phi_0 \, R

where :math:`\phi, \lambda` are the current latitude and longitude and :math:`\phi_0, \lambda_0` those of the datum, all in radians.

Attitude
********

Roll, pitch and yaw are extracted from the ``/sbg/ekf_quat`` quaternion with ``tf2::Matrix3x3::getRPY``. The yaw :math:`\psi` lies in :math:`[-\pi, \pi]` and follows the :ref:`NED convention <sbg-config-frames>`: :math:`\psi = 0` when the bow points north, positive clockwise. The north reference depends on the SBG heading source: magnetic north with the :ref:`magnetometer <sbg-config-magnetometer>`, true north with :ref:`dual antennas <sbg-config-gnss>`.

No pose is published until the first ``/sbg/ekf_quat`` message arrives, so that the initialization value of :math:`\psi` is never sent as a measurement.

Body-frame velocity
*******************

The NED velocity :math:`(v_N, v_E)` from ``/sbg/ekf_nav`` is rotated into the body frame using :math:`\psi`:

.. math::

   u = v_N \cos\psi + v_E \sin\psi

   v = -v_N \sin\psi + v_E \cos\psi

The yaw rate :math:`r` is taken from ``/imu/data``. With ``use_enu: false`` in the :ref:`driver configuration <sbg-config-frames>`, this topic is expressed in the FRD frame, so :math:`r > 0` corresponds to a turn to starboard. ``usv/state/velocity`` is published only after the first ``/imu/data`` message.


Failure Behavior
----------------

Invalid data never blocks the publication. The node only stops publishing when it lacks the data needed to build a message.

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Situation
     - Behavior
   * - No ``/sbg/ekf_nav``
     - Nothing is published. Publication is triggered by ``/sbg/ekf_nav``. No warning is logged.
   * - ``/sbg/ekf_nav`` received, no ``/sbg/ekf_quat`` yet
     - Nothing is published. Warning every 5 s: ``Esperando primer /sbg/ekf_quat``.
   * - ``/sbg/ekf_quat`` stops after the first message
     - Publication continues with the last received attitude. There is no timeout.
   * - No ``/imu/data``
     - ``usv/loc`` and ``usv/state/pose`` are published. ``usv/state/velocity`` is not. No warning is logged.
   * - Status flags invalid (``solution_mode != 4`` or a validity flag ``false``)
     - All topics are published. Warning every 5 s with the mode and the flags.
   * - No GNSS, automatic datum (or datum not set yet)
     - All topics are published. :math:`x` and :math:`y` are ``0.0`` and ``position_valid`` is ``false`` until the datum is set. Warning every 5 s: ``Esperando datum (N/M muestras)``. Without GNSS the datum is never set. The yaw is usable if ``heading_valid`` is ``true``.
   * - No GNSS, fixed datum
     - All topics are published. :math:`x, y` come from the EKF latitude and longitude without a GNSS fix (``position_valid: false``). The yaw is usable if ``heading_valid`` is ``true``.

.. important::

   The localization node is meant for outdoor operation with GNSS (``solution_mode == 4``). Indoors (e.g., pool tests), the SBG runs in AHRS mode: the node keeps publishing, but the position is meaningless (``0.0`` with the automatic datum, drifting with a fixed datum) and the velocity drifts, because there is no absolute position reference. Only the attitude is reliable. For indoor operation, prefer the :doc:`magnetometer orientation node <usv_software_localization_mag_orientation>` for the heading.


Usage
-----

.. code-block:: bash

   ros2 launch usv_localization localization_launch.py

The launch file also starts the SBG driver and can load a site file with the node parameters. See :doc:`usv_software_localization_launch_localization` for its arguments and examples.

Obtaining a fixed datum
***********************

1. Run the node with ``use_fixed_datum: false`` and ``origin_samples: 250`` (approximately 1.25 s at 200 Hz).
2. Copy the values printed in ``Datum AUTO listo (N muestras): datum_lat: ...  datum_lon: ...`` into the site file.
3. Set ``use_fixed_datum: true``.

.. warning::
   Any element defined in NED coordinates (buoys, geofence, waypoints) is relative to the datum. If the datum changes, these elements must be recomputed.


Verification
------------

.. code-block:: bash

   ros2 topic echo /usv/loc
   ros2 topic hz /usv/state/pose

``status`` should read ``4`` and all validity flags should be ``true``. The publication rate should match the ``/sbg/ekf_nav`` rate.


Known Limitations
-----------------

* **Outdoor use only.** Without GNSS (AHRS mode), the node runs but only the attitude is reliable: the position is ``0.0`` (automatic datum) or drifts (fixed datum), and the velocity drifts. Use the :doc:`magnetometer orientation node <usv_software_localization_mag_orientation>` indoors.
* **No timeout on the inputs.** If a topic stops, the node keeps using the last received value without warning.
* **Flat-Earth approximation.** The projection error grows with distance from the datum. It is negligible for the operating areas of the USV (hundreds of meters).
* **Timestamp.** ``header.stamp`` is the reception time at the node, not the measurement time.
