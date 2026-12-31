SBG Driver Configuration
========================

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2026-12-31

.. contents::
  :depth: 2
  :local:


Overview
--------

``config/sbg_device_uart.yaml`` configures the ``sbg_device`` node of the ``sbg_driver`` package for the ELLIPSE-2D connected through a serial (UART) port. It is loaded by ``sbg_launch.py``, which is in turn included by ``localization_launch.py`` and ``mag_orientation_launch.py``.

The file defines three groups of settings:

* **Connection:** serial port and baud rate used by the driver to open the communication with the sensor.
* **Sensor configuration:** initial conditions, motion profile, alignment, lever arms, aiding sources, magnetometer, GNSS and odometer settings.
* **Output:** which SBG logs the driver requests, at which rate, and in which frame they are published in ROS 2.


.. _sbg-config-confwithros:

Configuration mode
------------------

With ``confWithRos: true``, the driver writes the sensor configuration defined in this file to the ELLIPSE-2D every time it starts. For each group of settings, the driver reads the current value from the sensor and only writes it if it differs from the YAML. If at least one setting changes, the driver saves the configuration to the sensor and reboots it.

.. warning::

   Any change made in sbgCenter to a setting defined in this file is overwritten the next time the driver starts. To change a setting permanently, change it in this file.

The connection parameters (``portName`` and ``baudRate``) are not written to the sensor. The driver uses them only to open the serial port, so ``baudRate`` must match the baud rate already configured on the sensor.

If a setting is not supported by the connected sensor or firmware, the driver logs ``Configuration <name> is not available for the connected device`` and continues. Check the driver output at startup to confirm which settings were applied.

With ``confWithRos: false``, the driver does not modify the sensor, and its configuration is managed only through sbgCenter.

.. _sbg-config-apply:

Applying a change
*****************

1. Edit ``src/usv_localization/config/sbg_device_uart.yaml``.
2. Rebuild the package. The YAML is installed to ``install/usv_localization/share/usv_localization/config/``, and the launch file reads it from there:

   .. code-block:: bash

      colcon build --packages-select usv_localization

   With ``--symlink-install``, the installed file is a link to the source file and this step is not required.

3. Restart the driver. If any sensor setting changed, the sensor saves it and reboots.


.. _sbg-config-driver:

Driver and odometry
-------------------

.. list-table::
   :header-rows: 1
   :widths: 30 15 55

   * - Parameter
     - Value
     - Description
   * - ``driver.frequency``
     - ``400``
     - Rate [Hz] at which the driver reads the serial port. It must be at least twice the highest output rate (200 Hz, see :ref:`sbg-config-output`). Lower values reduce CPU usage but can drop frames and degrade time stamping.
   * - ``odometry.enable``
     - ``true``
     - Publishes ``/imu/odometry`` (``nav_msgs/Odometry``).
   * - ``odometry.publishTf``
     - ``true``
     - Broadcasts the odometry transform on ``/tf``.
   * - ``odometry.odomFrameId``
     - ``"odom"``
     - Odometry frame.
   * - ``odometry.baseFrameId``
     - ``"base_link"``
     - Vehicle frame.
   * - ``odometry.initFrameId``
     - ``"map"``
     - Initial (world) frame.

.. note::

   ``odometry`` refers to the ROS ``nav_msgs/Odometry`` output computed from the EKF. It is unrelated to the physical odometer configured in :ref:`sbg-config-odom`.

With ``publishTf: true``, the driver broadcasts ``odom`` → ``base_link`` on ``/tf``. In the dam test rosbag (Nov 13, 2026), this was the only transform on ``/tf`` and no other node published it.


.. _sbg-config-uart:

Serial port
-----------

.. list-table::
   :header-rows: 1
   :widths: 30 20 50

   * - Parameter
     - Value
     - Description
   * - ``uartConf.portName``
     - ``"/dev/ttyIMU"``
     - Serial device. ``/dev/ttyIMU`` is a udev symlink defined on the USV computer. **Hardware dependent.**
   * - ``uartConf.baudRate``
     - ``921600``
     - Baud rate used to open the port. It must match the baud rate configured on the sensor. **Hardware dependent.**
   * - ``uartConf.portID``
     - ``0``
     - Sensor port used for the communication (``0`` = PORT_A, main full-duplex interface).

.. warning::

   ``baudRate`` is not written to the sensor (see :ref:`sbg-config-confwithros`). If it does not match the sensor configuration, the driver cannot communicate with it. The sensor baud rate is changed in sbgCenter.


.. _sbg-config-sensor:

Sensor parameters
-----------------

Initial conditions
******************

``initLat``, ``initLong``, ``initAlt``, ``year``, ``month`` and ``day`` give the EKF an approximate position and date before a GNSS fix is available. The SBG also uses position and date to evaluate its on-board World Magnetic Model, which defines the expected magnetic field when the magnetometer is the heading source.

.. list-table::
   :header-rows: 1
   :widths: 30 25 45

   * - Parameter
     - Value
     - Description
   * - ``initLat``
     - ``25.651645``
     - Initial latitude [deg].
   * - ``initLong``
     - ``-100.291864``
     - Initial longitude [deg].
   * - ``initAlt``
     - ``540.0``
     - Initial altitude above the WGS84 ellipsoid [m].
   * - ``year`` / ``month`` / ``day``
     - ``2026`` / ``04`` / ``10``
     - Date at startup.

The position corresponds to the Tecnológico de Monterrey, Monterrey campus. It only needs to be within the operating area: the magnetic field model barely changes over a few kilometers. ``initAlt`` is approximate.

Motion profile
**************

``motionProfile: 3`` selects the **MARINE** profile, which tunes the EKF to the dynamics of marine vehicles. Other values: ``1`` general purpose, ``2`` automotive, ``4`` airplane, ``5`` helicopter.


.. _sbg-config-alignment:

IMU alignment
-------------

Defines how the sensor axes are mounted relative to the vehicle axes.

.. list-table::
   :header-rows: 1
   :widths: 30 15 55

   * - Parameter
     - Value
     - Description
   * - ``axisDirectionX``
     - ``0``
     - Sensor X axis points **forward**.
   * - ``axisDirectionY``
     - ``3``
     - Sensor Y axis points **right** (starboard). With X forward and Y right, Z points down (FRD).
   * - ``misRoll`` / ``misPitch`` / ``misYaw``
     - ``0.0``
     - Residual misalignment after the axis alignment [rad].
   * - ``leverArmX`` / ``leverArmY`` / ``leverArmZ``
     - ``0.0``
     - Primary lever arm [m]: signed distance from the IMU to the center of rotation of the vehicle, expressed in the vehicle frame (sensor axes once the alignment is applied).

Axis direction values: ``0`` forward, ``1`` backward, ``2`` left, ``3`` right, ``4`` up, ``5`` down. **Hardware dependent:** the values must be updated if the sensor is mounted with a different orientation.

SBG recommends measuring the primary lever arm within 5 cm. With ``0.0``, the IMU is assumed to be at the center of rotation of the USV. **Hardware dependent.**

.. admonition:: TODO

   [FALTA] Measure the lever arm from the SBG to the center of rotation of the USV. ``sbg_device_uart.yaml:95-99``


.. _sbg-config-aiding:

Aiding assignment
-----------------

Declares where each aiding source is connected.

.. list-table::
   :header-rows: 1
   :widths: 35 10 55

   * - Parameter
     - Value
     - Description
   * - ``gnss1ModulePortAssignment``
     - ``5``
     - GNSS receiver connected internally (ELLIPSE-D). ``255`` disables it.
   * - ``gnss1ModuleSyncAssignment``
     - ``5``
     - GNSS synchronization is internal.
   * - ``rtcmPortAssignment``
     - ``255``
     - RTCM input disabled.
   * - ``odometerPinAssignment``
     - ``0``
     - Odometer disabled.


.. _sbg-config-magnetometer:

Magnetometer
------------

.. list-table::
   :header-rows: 1
   :widths: 30 10 60

   * - Parameter
     - Value
     - Description
   * - ``magnetometerModel``
     - ``201``
     - Standard error model. ``202`` is intended for disturbed magnetic environments.
   * - ``magnetometerRejectMode``
     - ``1``
     - Measurements inconsistent with the current estimate are rejected. ``0`` ignores the magnetometer, ``2`` always accepts it.
   * - ``calibration.mode``
     - ``2``
     - 3D calibration. ``1`` (2D) is only valid when roll and pitch stay within ±5°, and requires at least a full turn.
   * - ``calibration.bandwidth``
     - ``1``
     - Medium dynamics during calibration. ``0`` for strong magnetic noise (slow rotations only), ``2`` for high dynamics.

The ``calibration`` parameters do not affect normal operation. The driver node (``sbg_device``) never runs a calibration at startup. They are only read by the separate executable ``sbg_device_mag``, which exposes two services:

* ``/sbg/mag_calibration`` (``std_srvs/Trigger``): the first call starts a calibration with ``mode`` and ``bandwidth``. The second call ends it, computes the result, logs its quality and exports it to ``mag_calib_<time>.txt``.
* ``/sbg/mag_calibration_save`` (``std_srvs/Trigger``): uploads the result to the sensor and saves it. Invalid results are not uploaded.

The calibration is stored in the sensor and persists across power cycles. ``confWithRos: true`` does not overwrite it, because the driver only writes the magnetometer model and rejection mode. It must be repeated only when the installation changes (sensor position, nearby metal or electronics).

.. admonition:: TODO

   [BUG] ``sbg_device_mag`` dereferences an uninitialized ``rclcpp::Node::SharedPtr`` and crashes at startup (driver 3.1.0). It is fixed upstream since 3.2.0; updating the driver is planned in a dedicated branch. Until then, use the procedure in :ref:`sbg-config-mag-calibration`. ``deps/sbg_ros2_driver/src/main_mag.cpp:8``

.. note::

   A magnetometer calibration is mandatory when the magnetometer is the heading source. It compensates hard iron and soft iron distortions that stay fixed relative to the sensor, but not distortions that change over time (varying currents) or sources that do not move with the USV.


.. _sbg-config-mag-calibration:

Calibrating the magnetometer
****************************

The calibration is done with ``ellipseOnboardMagCalib``, an example of sbgECom that talks directly to the sensor, without ROS.

**Patch for firmware 2.x.** To save the result, the example in ``deps/sbgECom`` (5.6) calls ``sbgEComCmdMagSetCalibData2``, which only exists in firmware 3.x. The sensor of the USV has firmware 2.7 and cannot be updated to 3.x, because its hardware is revision 2. The patch replaces that call with ``sbgEComCmdMagSetCalibData``, the one used by the same example in older versions of sbgECom. It is not committed in the submodule, because that repository belongs to SBG, so it must be applied once on each computer:

.. code-block:: bash

   cd ~/vanttec_usv
   P=$PWD/src/usv_localization/config/sbgECom_onboard_mag_calib_fw2.patch
   git -C src/deps/sbgECom apply --check $P && git -C src/deps/sbgECom apply $P

``--check`` only tests whether the patch can be applied. If it fails, the patch is probably already applied: check it with ``git -C src/deps/sbgECom diff``.

Build the example:

.. code-block:: bash

   cmake -S src/deps/sbgECom -B ~/sbgecom_build -DBUILD_EXAMPLES=ON
   cmake --build ~/sbgecom_build --target ellipseOnboardMagCalib

**Conditions.** The sensor in its final position, all the electronics of the boat on, and away from fixed metal structures, vehicles or gates.

**Procedure:**

1. Stop everything that uses the sensor, including the service that starts with the Jetson (see :ref:`localization-service`):

   .. code-block:: bash

      sudo systemctl stop localization_ros.service
      sudo fuser -v /dev/ttyIMU      # must print nothing

2. Start the calibration:

   .. code-block:: bash

      ~/sbgecom_build/ellipseOnboardMagCalib /dev/ttyIMU 921600

3. Choose 3D if the boat can be tilted out of the water (full turn in yaw, plus roll and pitch), or 2D if it can only turn level.
4. Rotate the boat and choose option 1, which computes the result without applying it. Repeat until the reported quality is good or optimal.
5. Choose option 2, which applies the result, saves it in the sensor and restarts it.

.. note::

   As of Dec 31, 2026, the program is patched and built on the Jetson, but the calibration itself has not been done on the boat yet.


.. _sbg-config-gnss:

GNSS
----

.. list-table::
   :header-rows: 1
   :widths: 30 20 50

   * - Parameter
     - Value
     - Description
   * - ``gnss_model_id``
     - ``101``
     - ``SBG_ECOM_GNSS_MODEL_INTERNAL``, the internal GNSS of the ELLIPSE-N and ELLIPSE-D. Older versions of this file used ``107``, which is reserved in sbgECom.
   * - ``primaryLeverArmX/Y/Z``
     - ``-0.27`` / ``0.42`` / ``0.0``
     - Position of the primary antenna relative to the sensor, in the sensor axes [m]. **Hardware dependent.**
   * - ``primaryLeverPrecise``
     - ``true``
     - The primary lever arm is accurate and is not re-estimated online.
   * - ``secondaryLeverArmX/Y/Z``
     - ``0.54`` / ``-0.42`` / ``0.0``
     - Position of the secondary antenna relative to the sensor [m]. **Hardware dependent.**
   * - ``secondaryLeverMode``
     - ``4``
     - Dual-antenna heading is used, and the secondary lever arm is declared accurate, so it is not re-estimated online. ``1`` uses single-antenna mode, ``3`` uses dual antenna with a rough estimate of the secondary lever arm.
   * - ``posRejectMode`` / ``velRejectMode`` / ``hdtRejectMode``
     - ``1``
     - GNSS position, velocity and true heading are rejected when inconsistent with the current estimate.

With these lever arms, the baseline between antennas is approximately 1.17 m. The ELLIPSE-D (hardware rev 2) specifies a true heading accuracy of 0.15° with a 1 m baseline and 0.1° with a 2 m baseline (see :doc:`usv_software_localization_references`).

The lever arms in this file are the values measured on the USV. Both antennas are mounted at the same height as the sensor, so both Z components are ``0.0``. Because ``confWithRos`` is ``true``, the driver writes these values to the sensor at startup, overriding any older value stored through sbgCenter.


.. admonition:: TODO

   [VERIFICAR] The dual-antenna heading has never worked: in the dam rosbag (Nov 13, 2026), ``/sbg/gps_hdt`` always reports ``Insufficient Obs.``. The configuration is not the cause as far as we know: with ``gnss_model_id: 101`` the driver starts without rejecting or rewriting any GNSS setting (Dec 8, 2026). Pending: (1) confirm in sbgCenter the dual antenna mode, which showed "Rough lever arm" while this file sets ``4`` (precise), (2) test with open sky for 5 to 10 minutes, (3) if it still fails, swap the antennas and cables between the two connectors to find out whether the fault follows the antenna or stays in the connector.

.. _sbg-config-odom:

Odometer
--------

The ``odom`` block configures a physical wheel odometer (gain, direction, lever arm and rejection mode). The USV has no odometer and ``odometerPinAssignment`` is ``0``, so this block has no effect.


.. _sbg-config-output:

Output
------

General
*******

.. list-table::
   :header-rows: 1
   :widths: 25 20 55

   * - Parameter
     - Value
     - Description
   * - ``time_reference``
     - ``"ros"``
     - Message headers are stamped with the ROS time at reception, not the sensor measurement time.
   * - ``ros_standard``
     - ``true``
     - Also publishes standard ROS messages (see :ref:`sbg-config-ros-topics`).
   * - ``use_enu``
     - ``false``
     - NED convention (see :ref:`sbg-config-frames`).
   * - ``frame_id``
     - ``"imu_link_ned"``
     - Frame ID of the published messages.

.. _sbg-config-frames:

Frame convention
****************

With ``use_enu: false``, navigation data are expressed in NED (X north, Y east, Z down) and body data in FRD (X forward, Y right, Z down). As a result, yaw is :math:`0` when the bow points north and grows clockwise, and a positive yaw rate is a turn to starboard.

.. important::

   All USV nodes assume ``use_enu: false``. Changing it to ``true`` changes the axes and signs of every published quantity, and no error is reported.

.. _sbg-config-logs:

SBG logs
********

Each ``log_*`` parameter sets the rate of one SBG message. Values: ``0`` disabled, ``1`` 200 Hz, ``2`` 100 Hz, ``4`` 50 Hz, ``8`` 25 Hz, ``10`` 20 Hz, ``20`` 10 Hz, ``40`` 5 Hz, ``200`` 1 Hz, ``10001`` when new data is available.

Enabled logs:

.. list-table::
   :header-rows: 1
   :widths: 25 15 25 35

   * - Parameter
     - Value
     - Rate
     - Topic
   * - ``log_status``
     - ``200``
     - 1 Hz
     - ``/sbg/status``
   * - ``log_utc_time``
     - ``200``
     - 1 Hz
     - ``/sbg/utc_time``
   * - ``log_imu_data``
     - ``1``
     - 200 Hz
     - ``/sbg/imu_data``
   * - ``log_ekf_euler``
     - ``8``
     - 25 Hz
     - ``/sbg/ekf_euler``
   * - ``log_ekf_quat``
     - ``1``
     - 200 Hz
     - ``/sbg/ekf_quat``
   * - ``log_ekf_nav``
     - ``1``
     - 200 Hz
     - ``/sbg/ekf_nav``
   * - ``log_gps1_vel``
     - ``10001``
     - New data
     - ``/sbg/gps_vel``
   * - ``log_gps1_pos``
     - ``10001``
     - New data
     - ``/sbg/gps_pos``
   * - ``log_gps1_hdt``
     - ``10001``
     - New data
     - ``/sbg/gps_hdt``

All other logs (``ekf_vel_body``, ``ekf_rot_accel_*``, ``ship_motion``, ``mag``, ``mag_calib``, ``gps1_raw``, ``odo_vel``, ``event_*``, ``air_data``, ``imu_short``) are disabled.

.. _sbg-config-ros-topics:

Standard ROS topics
*******************

With ``ros_standard: true``, the driver builds standard ROS messages from the SBG logs. Each one is only created if the logs it requires are enabled:

.. list-table::
   :header-rows: 1
   :widths: 25 30 45

   * - Topic
     - Type
     - Required logs
   * - ``/imu/data``
     - ``sensor_msgs/Imu``
     - ``imu_data`` and ``ekf_quat``
   * - ``/imu/temp``
     - ``sensor_msgs/Temperature``
     - ``imu_data``
   * - ``/imu/velocity``
     - ``geometry_msgs/TwistStamped``
     - ``imu_data``, ``ekf_nav``, and ``ekf_quat`` or ``ekf_euler``
   * - ``/imu/pos_ecef``
     - ``geometry_msgs/PointStamped``
     - ``ekf_nav``
   * - ``/imu/utc_ref``
     - ``sensor_msgs/TimeReference``
     - ``utc_time``
   * - ``/imu/nav_sat_fix``
     - ``sensor_msgs/NavSatFix``
     - ``gps1_pos``
   * - ``/imu/odometry``
     - ``nav_msgs/Odometry``
     - ``imu_data``, ``ekf_nav``, and ``ekf_quat`` or ``ekf_euler``. Also requires ``odometry.enable: true``.

``/imu/mag`` and ``/imu/pres`` are not published, because ``log_mag`` and ``log_air_data`` are disabled.


.. _sbg-config-rtcm-nmea:

RTCM and NMEA
-------------

Both are disabled. With ``rtcm.subscribe: false``, the driver does not receive RTCM corrections. With ``nmea.publish: false``, it does not publish NMEA strings. Both are only needed with an NTRIP client for RTK corrections.


.. _sbg-config-other-files:

Other SBG configuration files
-----------------------------

.. list-table::
   :header-rows: 1
   :widths: 40 35 25

   * - File
     - Loaded by
     - ``confWithRos``
   * - ``usv_localization/config/sbg_device_uart.yaml``
     - ``usv_localization/launch/sbg_launch.py``
     - ``true``
   * - ``usv_control/config/sbg_device.yaml``
     - ``usv_control/launch/sbg_launch.py``, included by ``usv_utils/launch/boat_launch.py``
     - ``false``
   * - ``deps/sbg_ros2_driver/config/sbg_device_*_default.yaml``
     - None. Templates provided by SBG, with every parameter documented.
     - —

.. warning::

   The configuration in use depends on the launch file. With ``boat_launch.py``, the driver uses ``usv_control/config/sbg_device.yaml`` and does not write any setting to the sensor.
