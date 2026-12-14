# Laptop with the team container

```{eval-rst}
Author:
  * Pedro Librado

Last modified by:
  * Pedro Librado, 2026-12-14
```

This guide tells you how to install acados and compile `mpc_node` in the team
Docker container, `usv_humble`. The `docker-compose.yml` and the `Dockerfile`
of this container are in the root of the `vanttec_usv` repository. Read
{doc}`mpc_acados` first. That page explains the parts of the system and the
test status of this guide.

```{admonition} At a glance
:class: note

- Time: approximately 30 minutes. The first start of the container takes
  longer, because Docker builds the image.
- You need: a laptop with Docker, the `vanttec_usv` repository and internet
  access.
- Result: `mpc_node` runs in the container and creates the solver.
```

```{caution}
The team `Dockerfile` has no acados layer. The installation exists only in
the current container. If you delete or recreate `usv_humble`, you must do
{ref}`acados-docker-install` again.
```

```{contents}
:local:
:depth: 2
```

---

## Requirements

| Item | Expected value |
|---|---|
| Container | `usv_humble`, started with `docker compose up -d` in the `vanttec_usv` folder |
| Workspace | The `vanttec_usv` folder of the laptop. The container mounts it at `/ws` |
| User in the container | `ros`. It can use `sudo` without a password |
| Internet | Necessary to download acados and the Python packages |
| Free disk space | Approximately 2 GB in the container |

## Installed locations

The paths in this table are inside the container.

| Item | Path |
|---|---|
| acados source and build | `/opt/acados` |
| `.so` libraries | `/opt/acados/lib` |
| Python virtual environment with `acados_template` | `/opt/acados/venv` |
| `t_renderer`, the program that changes the acados templates into C code | `/opt/acados/bin/t_renderer` |
| Generated C code of the solver | `/ws/src/usv_control/scripts/acados/c_generated_code_asv_ocp` |

Only `/ws` is on the laptop disk. The other paths are in the container.

---

## Step 1: get the MPC code

Do this step on the laptop, in the `vanttec_usv` folder. The container mounts
this folder, so the container gets the same files.

1. Download the branches:

   ```{code-block} bash
   :caption: On the laptop, in the vanttec_usv folder

   git fetch origin
   ```

2. Change to the MPC branch:

   ```{code-block} bash
   :caption: On the laptop, in the vanttec_usv folder

   git checkout feature/acados
   ```

```{note}
`feature/acados` is behind `develop`. Other packages can be older on this
branch. Use it only for the MPC until it is merged.
```

---

## Step 2: start the container and open a shell

1. Start the container:

   ```{code-block} bash
   :caption: On the laptop, in the vanttec_usv folder

   docker compose up -d
   ```

2. Make sure that the container runs. The output must show `usv_humble`:

   ```{code-block} bash
   :caption: On the laptop

   docker ps --format '{{.Names}}'
   ```

3. Open a shell in the container:

   ```{code-block} bash
   :caption: On the laptop

   docker exec -it usv_humble bash
   ```

```{important}
Run all the next steps in this shell, not on the laptop. The prompt shows the
user `ros` and the folder `/ws`.
```

---

(acados-docker-install)=
## Step 3: install acados

The build takes a few minutes.

1. Install the build tools and the Python `venv` module:

   ```{code-block} bash
   :caption: In the container

   sudo apt-get update && sudo apt-get install -y git cmake build-essential python3.10-venv
   ```

2. Download acados v0.5.5 and its submodules (`hpipm`, `blasfeo`,
   `qpOASES`):

   ```{code-block} bash
   :caption: In the container

   sudo git clone --depth 1 --branch v0.5.5 --recurse-submodules --shallow-submodules https://github.com/acados/acados.git /opt/acados
   ```

3. Make the user `ros` the owner of the folder. The next steps then do not
   need `sudo`:

   ```{code-block} bash
   :caption: In the container

   sudo chown -R ros:ros /opt/acados
   ```

4. Prepare the build with the qpOASES solver:

   ```{code-block} bash
   :caption: In the container

   cmake -S /opt/acados -B /opt/acados/build -DACADOS_WITH_QPOASES=ON
   ```

5. Compile the library and install it in `/opt/acados/lib`:

   ```{code-block} bash
   :caption: In the container

   cmake --build /opt/acados/build -j"$(nproc)" --target install
   ```

6. Create the virtual environment:

   ```{code-block} bash
   :caption: In the container

   python3 -m venv /opt/acados/venv
   ```

7. Install `acados_template` and CasADi in the virtual environment, with a
   NumPy version lower than 2:

   ```{code-block} bash
   :caption: In the container

   /opt/acados/venv/bin/pip install "numpy<2" -e /opt/acados/interfaces/acados_template
   ```

8. Download `t_renderer`:

   ```{code-block} bash
   :caption: In the container

   ACADOS_SOURCE_DIR=/opt/acados /opt/acados/venv/bin/python -c "from acados_template.utils import get_tera; print(get_tera(force_download=True))"
   ```

   Make sure that the command shows `/opt/acados/bin/t_renderer`.

```{note}
Without step 8, acados stops and asks a download question in the terminal
when you generate the code.
```

---

## Step 4: set the environment variable

`ACADOS_SOURCE_DIR` tells `acados_template` where acados is.

1. Add the variable to the `~/.bashrc` of the container:

   ```{code-block} bash
   :caption: In the container

   echo 'export ACADOS_SOURCE_DIR=/opt/acados' >> ~/.bashrc
   ```

2. Load it in the current shell:

   ```{code-block} bash
   :caption: In the container

   source ~/.bashrc
   ```

---

## Step 5: make sure that the installation is correct

1. Import the Python packages and show their versions:

   ```{code-block} bash
   :caption: In the container

   /opt/acados/venv/bin/python -c "import numpy, scipy, casadi, acados_template; print(numpy.__version__, scipy.__version__, casadi.__version__)"
   ```

2. Make sure that the command shows three versions.

3. Make sure that the NumPy version starts with `1.`.

4. Show the installed libraries:

   ```{code-block} bash
   :caption: In the container

   ls /opt/acados/lib
   ```

5. Make sure that the list has `libacados.so`, `libblasfeo.so`, `libhpipm.so`
   and `libqpOASES_e.so`.

---

(acados-docker-generate)=
## Step 6: generate the C code of the solver

Do this step the first time. Do it again each time that you change
`asv_mpc.py` or `asv_dynamics.py`.

1. Go to the `scripts/acados` folder. The script generates the code in the
   current folder:

   ```{code-block} bash
   :caption: In the container

   cd /ws/src/usv_control/scripts/acados
   ```

2. Run the script with the Python of the virtual environment:

   ```{code-block} bash
   :caption: In the container

   MPLBACKEND=Agg /opt/acados/venv/bin/python asv_mpc.py
   ```

3. Make sure that the end of the output shows `Build completed`.

4. Make sure that the folder `c_generated_code_asv_ocp` and the file
   `asv_ocp.json` exist.

`MPLBACKEND=Agg` stops matplotlib from opening a window.

```{note}
The output can show a warning about `Gauss-Newton Hessian approximation with
EXTERNAL cost type`. This warning is normal with the current solver
configuration.
```

---

## Step 7: compile the package

1. Go to the workspace:

   ```{code-block} bash
   :caption: In the container

   cd /ws
   ```

2. Compile the `usv_control` package:

   ```{code-block} bash
   :caption: In the container

   colcon build --packages-select usv_control
   ```

3. Make sure that the output ends with `1 package finished`. Lines of type
   `warning` do not stop the build.

4. Show the acados libraries that the executable uses:

   ```{code-block} bash
   :caption: In the container

   ldd install/usv_control/lib/usv_control/mpc_node | grep -E "acados|blasfeo|hpipm|qpOASES|not found"
   ```

5. Make sure that the four libraries point to `/opt/acados/lib`, and that no
   line shows `not found`.

---

## Step 8: test the node

1. Load the workspace environment:

   ```{code-block} bash
   :caption: In the container, in /ws

   source install/setup.bash
   ```

2. Run the node for 4 seconds:

   ```{code-block} bash
   :caption: In the container, in /ws

   timeout 4 ros2 run usv_control mpc_node
   ```

3. Make sure that the output shows `OCP solver created successfully`. This
   line shows that the node loaded acados.

```{note}
Without odometry and a path, the node shows `MPC IS DISABLED` and
`Preparation phase returned status 4`. This is the expected result, because
the MPC has no data. To test the controller with data, run the simulation or
the boat.
```

---

## Keep the installation

| Command on the laptop | Result for acados |
|---|---|
| `docker compose stop`, then `docker compose start` | Kept |
| Restart of the laptop | Kept |
| `docker compose down`, then `docker compose up -d` | Lost. Do steps 3 to 5 again |
| `docker compose up -d --build` after a `Dockerfile` change | Lost. Do steps 3 to 5 again |

The generated code in `/ws` is on the laptop disk, so it is kept. If you
install acados again, do {ref}`acados-docker-generate` again before you
compile.

---

## Troubleshooting

| Error | Cause | Repair |
|---|---|---|
| `Error response from daemon: No such container: usv_humble` | The container does not run | Run `docker compose up -d` in the `vanttec_usv` folder |
| `ModuleNotFoundError: No module named 'acados_template'` | You used `python3` instead of the Python of the virtual environment | Run the script with `/opt/acados/venv/bin/python` |
| `ls: cannot access '/opt/acados/lib'` | acados is not installed in this container. A new container does not have it | Do steps 3 to 5 |
| `Permission denied` in `/opt/acados` | The folder belongs to `root` | Run `sudo chown -R ros:ros /opt/acados` |
| `numpy.core.multiarray failed to import` or `_ARRAY_API not found` | NumPy 2 is used together with the apt SciPy or matplotlib | Use the virtual environment in `/opt/acados/venv`. Do not install with `pip3` into the system Python |
| acados asks `Do you wish to set up Tera renderer automatically?` | `t_renderer` is missing | Do step 3, item 8 again |
| `acados_solver_asv_dynamics.h: No such file or directory` | The C code was not generated | Do step 6 |
| `too few arguments to function 'asv_dynamics_acados_reset'` | You are not on `feature/acados` | Do step 1 |
| `mpc_node` is not built, and no error shows | You are not on `feature/acados`. On `develop`, `mpc_node` is off in `CMakeLists.txt` | Do step 1, then step 7 |
| `error while loading shared libraries: libacados.so` | The node cannot find the libraries | Make sure that `/opt/acados/lib` exists. Then compile again (step 7) |
