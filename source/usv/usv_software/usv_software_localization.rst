Localization
============

Author:
  * Carlos Reyes

Last modified by:
  * Carlos Reyes, 2026-11-29

The localization stack of the USV is built around the SBG ELLIPSE-2D, an IMU with an internal dual-antenna GNSS receiver. The ``usv_localization`` package runs the SBG driver and the nodes that turn its outputs into the pose and heading used by control and planning.

* :doc:`Package <usv_software_localization/usv_software_localization_package>`: overview, dependencies and how to build it.
* :doc:`Nodes <usv_software_localization/usv_software_localization_nodes>`: ``localization`` (outdoors, with GNSS) and ``mag_orientation`` (indoors, magnetometer heading).
* :doc:`Launch Files <usv_software_localization/usv_software_localization_launch_files>`: how to start the driver and the nodes.
* :doc:`Config Files <usv_software_localization/usv_software_localization_config_files>`: SBG driver configuration.
* :doc:`References <usv_software_localization/usv_software_localization_references>`: SBG manuals, software and theory used for this package.
* :doc:`Legacy: Setting up ELLIPSE-2D with RTK <usv_software_localization/usv_software_localization_legacy_ellipse_setup>`: previous sensor setup guide.

.. toctree::
   :maxdepth: 2
   :caption: Sections
   :hidden:

   ./usv_software_localization/usv_software_localization_package
   ./usv_software_localization/usv_software_localization_nodes
   ./usv_software_localization/usv_software_localization_launch_files
   ./usv_software_localization/usv_software_localization_config_files
   ./usv_software_localization/usv_software_localization_references
   ./usv_software_localization/usv_software_localization_legacy_ellipse_setup
