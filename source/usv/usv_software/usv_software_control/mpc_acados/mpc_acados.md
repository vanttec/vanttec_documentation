# Installing acados for the MPC

```{eval-rst}
Author:
  * Pedro Librado

Last modified by:
  * Pedro Librado, 2026-12-14
```

This section tells you how to install acados and compile the `mpc_node` node
of the `usv_control` package. The package is in the
[vanttec_usv](https://github.com/vanttec/vanttec_usv) repository. Read this
page first. Then select the guide for your computer in {ref}`acados-which`.

```{important}
The MPC code is only on the `feature/acados` branch of `vanttec_usv`. It is
not in `develop` yet. Each guide tells you how to get this branch.
```

```{contents}
:local:
:depth: 2
```

---

## Parts of the system

The MPC (Model Predictive Control) is a controller that solves an
optimization problem in each cycle. It finds the motor commands that follow
the path best during the next few seconds.

acados is the library that solves this optimization problem fast. It has two
parts:

1. A C library: `libacados.so`, together with `hpipm`, `blasfeo` and
   `qpOASES`. The C++ node links to this library.
2. A Python package: `acados_template`. It reads the boat model, which is
   written in Python, and generates C code for that model.

The full procedure has the same three stages on all computers:

1. Install acados: the C library and the Python package.
2. Run `asv_mpc.py`. This script generates the C code of the solver in the
   `c_generated_code_asv_ocp` folder.
3. Compile `usv_control` with `colcon`. CMake links `mpc_node.cpp`, the
   generated code and the acados library into one executable.

---

(acados-which)=
## Which guide to use

All three computers use Ubuntu 22.04 and ROS 2 Humble. The guides differ in
where ROS runs and in the processor type.

| Computer | Where ROS runs | Processor | Guide |
|---|---|---|---|
| Laptop with the team container (`usv_humble`) | Inside Docker | x86_64 | {doc}`mpc_acados_docker` |
| Laptop with Ubuntu 22.04 and ROS installed directly | On the laptop | x86_64 | {doc}`mpc_acados_native` |
| Jetson Orin Nano of the boat (JetPack 6) | On the Jetson | ARM (`aarch64`) | {doc}`mpc_acados_native` |

The laptop with Ubuntu 22.04 and the Jetson use the same guide, because the
commands are almost the same. That guide marks the few steps that are
different on the Jetson.

### Differences between the computers

| Topic | Team container | Laptop with Ubuntu 22.04 | Jetson |
|---|---|---|---|
| Where you type the commands | In a shell in the container (`docker exec -it usv_humble bash`) | In a terminal | In a terminal on the Jetson |
| Workspace folder | `/ws` | The `vanttec_usv` folder | `~/vanttec_usv` |
| Permission to write in `/opt` | The user `ros` uses `sudo`, without a password | You use `sudo` | You use `sudo` |
| NumPy in the system Python | NumPy 1 from apt | NumPy 1 from apt, unless somebody installed NumPy 2 with pip | Unknown. It depends on the Jetson setup |
| BLASFEO target | `X64_AUTOMATIC` | `X64_AUTOMATIC` | `ARMV8A_ARM_CORTEX_A57` |
| `t_renderer` build | `linux-amd64` | `linux-amd64` | `linux-arm64` |
| Parallel build jobs | All cores | All cores | 4 or fewer, because of the small memory |

BLASFEO is the linear algebra library that acados uses. It has a separate
optimized code path for each processor type. acados selects the BLASFEO
target from the processor type. The `get_tera` function of acados selects
the correct build of `t_renderer`. You do not select these values.

On all three computers, the Python part of acados goes in a virtual
environment in `/opt/acados/venv`. A virtual environment is a folder with its
own Python packages. With this environment, the acados packages cannot change
the NumPy of the system Python.

---

## Common rules

These rules apply to all the guides:

1. Use acados version v0.5.5. The generated code and `mpc_node.cpp` depend on
   this version.
2. Generate the C code on the computer that runs the node. The
   `c_generated_code_asv_ocp` folder has compiled `.o` and `.so` files for one
   processor type only.
3. Run the acados scripts with `/opt/acados/venv/bin/python`, not with
   `python3`.

```{warning}
Do not copy the `c_generated_code_asv_ocp` folder from the laptop to the
Jetson. The Jetson cannot run the laptop files, and the build or the node
fails.
```

```{warning}
Do not install `acados_template` with `pip3` into the system Python. pip can
change the system NumPy to version 2. With NumPy 2, the apt packages
`cv_bridge`, SciPy and matplotlib stop working, and other Python nodes can
fail.
```

---

## Test status

Read this section before you start. Not all the guides were tested.

| Guide | Status |
|---|---|
| Team container (`usv_humble`) | Not tested in this container. The same commands were tested on 11 November 2026 in a different x86_64 container (Ubuntu 22.04, ROS 2 Humble). In that test, acados installed, the C code generated, `usv_control` compiled, and `mpc_node` created the solver |
| Laptop with Ubuntu 22.04, without Docker | Not tested. The commands are the same as in the tested container procedure, but the system packages on your laptop can be different |
| Jetson Orin Nano | Not tested. The ARM builds of `t_renderer` and CasADi exist for download. acados selects the ARM target of BLASFEO by itself. The build times and the memory advice are estimates |

These limits apply to all the guides:

1. The test covered only the start of the node. Nobody tested the MPC with
   odometry, a path and real motors after this installation.
2. Only acados v0.5.5 was tested. Newer versions, for example v0.6.0, can
   change the generated code and break `mpc_node.cpp`.
3. The guides use `apt-get`, `sudo` and Ubuntu 22.04 package names. On a
   different Ubuntu version or Linux distribution, the package names and the
   Python version can be different.

```{tip}
If a guide fails on your computer, add the error and the repair to the
troubleshooting table of that guide. If it works, update the test status
table.
```

---

## Code changes that the MPC needs

These changes are in one commit on the `feature/acados` branch of
`vanttec_usv`. The branch is not merged into `develop`.

| File | Change |
|---|---|
| `usv_control/CMakeLists.txt` | Enables `mpc_node`. Finds acados in `ACADOS_SOURCE_DIR`. If that variable is not set, it uses `/opt/acados`. Adds an RPATH to `/opt/acados/lib` |
| `usv_control/src/mpc_node.cpp` | The call to `asv_dynamics_acados_reset` has five arguments, as acados 0.5 requires |

```{warning}
Do not merge `feature/acados` before acados is installed on the Jetson. With
this branch, `colcon build` of `usv_control` fails on each computer without
acados and without the generated solver code.
```

The generated solver code is in `.gitignore`. Thus, each computer must run
`asv_mpc.py` before it compiles `usv_control`.

An RPATH is a library path that the linker writes into the executable.
Without an RPATH, the node cannot find `libacados.so` at startup. The linker
flag `-Wl,--disable-new-dtags` makes the RPATH also apply to the libraries
that acados uses (`hpipm`, `blasfeo`, `qpOASES`). With this flag, the node
runs without `/opt/acados/lib` in `LD_LIBRARY_PATH`.

In acados 0.5, the generated reset function changed. The old call was
`reset(capsule, qp_mem)`. The new call is
`reset(capsule, qp_mem, numerical_values, solver_options, x_to_x0_bar)`. The
node calls it with `(ocp_capsule, 1, 0, 0, 0)`. This call does the same work
as the old call: it resets only the QP memory.

```{toctree}
:maxdepth: 1
:hidden:

mpc_acados_docker
mpc_acados_native
```
