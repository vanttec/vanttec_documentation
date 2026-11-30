References
==========

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2026-11-29

Documentation used for the ``usv_localization`` package and the ELLIPSE-2D configuration. The sensor on the USV is hardware v2 with firmware 2.7, so the SBG Support Center links point to the **firmware v2.x** version of each page.

.. contents::
  :depth: 1
  :local:


Sensor (SBG ELLIPSE-2D)
-----------------------

* `Ellipse 2 - Hardware Manual (PDF) <https://support.sbg-systems.com/sc/el/files/firmware-v2.x/102924736/102924733/1/1720519483823/Ellipse+2+-+Hardware+Manual.pdf>`_: specifications, connectors, GNSS receiver and antenna requirements.
* `Ellipse Series - Configuration using sbgCenter (PDF) <https://support.sbg-systems.com/sc/el/files/firmware-v2.x/102924736/102924735/1/1720519483784/Ellipse+Series+-+Configuration+using+sbgCenter.pdf>`_
* `General configuration <https://support.sbg-systems.com/sc/el/firmware-v2.x/operating-handbooks/general-configuration>`_: sensor, internal GNSS and lever arm setup in sbgCenter.
* `Marine applications <https://support.sbg-systems.com/sc/el/firmware-v2.x/operating-handbooks/marine-applications>`_: installation and configuration for marine use.
* `Other documentation and resources <https://support.sbg-systems.com/sc/el/firmware-v2.x/ellipse-documentation/hardware-documentation/other-documentations-and-resources>`_: older hardware manuals, 3D models and schematics.


Software
--------

* `sbg_ros2_driver <https://github.com/SBG-Systems/sbg_ros2_driver>`_: ROS 2 driver. The version in ``deps/`` is 3.1.0.
* `sbgECom <https://github.com/SBG-Systems/sbgECom>`_: C library used by the driver. The version in ``deps/`` is 5.6.2730.
* `sbgECom 5.6 documentation <https://developer.sbg-systems.com/sbgECom/5.6/>`_: protocol, commands, output logs and enums.

.. note::

   The sbgECom documentation also covers features of firmware 3.x and later. Firmware 2.7 does not support all of them (for example, the REST API).


Theory
------

* T. I. Fossen, *Handbook of Marine Craft Hydrodynamics and Motion Control*, Wiley, 2011. ISBN 978-1-119-99149-6. Kinematics, reference frames, and sensor and navigation systems for marine craft.
