Control
=========

Author:
  * Mauricio Caballero

Last modified by:
  * Mauricio Caballero, 2026-12-01


The USV is an excellent platform for the study of control theory. 
Naval control is largely a novel field of study with diverse applications and unique challenges. 
These challenges are largely derived from the substantial disturbances introduced by wind and waves, alongside the lack of odometry and non-moving references. 
Throughout the VantTec USV project, multiple control strategies have been employed and combined to solve these problems. 
Apart from academic publications, these control strategies have been tested in Roboboat competitions.


**Current USV configuration**

Our USV is differentially driven. The USV has two thrusters on each side, and as such left and right thrust can be controlled independently to either 
linearly accelerate the boat or rotate it around the yaw axis. This is a simple and efficient configuration but it is somewhat limited in controllability.
Because of this, we often limit the scope of our control problem to only three degrees of freedom (surge, sway, yaw), only considering roll, pitch, 
and heave in simulation and in some closed loop controllers. In general, our control problem consists of following a previously established path (see 
:doc:`usv_software_planning`), which consists of a sequence of points. Each point includes x and y coordinates, and some waypoints may also include 
a heading angle.  

However, in this three dof space, the USV is under-actuated. This leads us to avoid following standard trajectory tracking methodologies, in which each
axis is manipulated to reach each position in a desired amount of time. Instead, the two actuators (left and right thrusters) are used to directly 
control only two variables: yaw angle and surge (forwards) velocity. By adequately controlling those two variables, the USV should be able to 
follow the path. A key detail however, is that we are limiting the problem to path following, not trajectory tracking. This means that while the USV
moves through the desired points, there is no desired time in which each point should be reached. Instead, the USV will move along the path as defined
by its desired cruise velocity, and each point will be reached eventually.

The two components used for this control method are:

Low level control
   PID or sliding mode controller for the thrusters. This node is usually a closed loop controller that utilizes both thruster to accomplished
   a desired yaw angle and velocity. An implementation of this can be seen in: :doc:`usv_software_control/usv_software_control_aitsmc`

Line of sight path following
   This node is responsible for calculating the desired yaw angle and surge velocity to properly follow a path by minimizing cross-track error and
   pointing the vessel along the path. An implementation of this can be seen in: :doc:`usv_software_control/usv_software_control_los_path`


.. toctree::
   :maxdepth: 2
   :caption: Section contents
   
   ./usv_software_control/usv_software_control_aitsmc
   ./usv_software_control/usv_software_control_los_path
   ./usv_software_control/mpc_acados/mpc_acados


