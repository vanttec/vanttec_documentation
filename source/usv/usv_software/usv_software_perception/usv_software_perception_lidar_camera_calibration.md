# Camera and LiDAR calibration

```{eval-rst}
Author:
  * Pedro Librado

Last modified by:
  * Pedro Librado, 2026-12-14
```

This page tells you how to calibrate the USB webcam (Logitech C920) and the
Velodyne VLP-16 LiDAR of the USV. It also tells you how to make sure that the
calibration is still good before a run, and how to repair the usual problems. The scripts and
the configuration files are in the
[visionsystemx](https://github.com/vanttec/visionsystemx) repository.

```{admonition} Before a run
:class: tip

If you only need to make sure that the calibration is still good, go to
{ref}`calib-quick-test`. It takes approximately 5 minutes.
```

```{contents}
:local:
:depth: 2
```

---

(calib-which)=
## 1. Which procedure you need

Find your situation in the table. Then do the procedures in the order of the
letters.

| Situation | Procedures | Time |
|---|---|---|
| Before each test day or competition run | G | 5 minutes |
| The camera or the LiDAR moved on the mount | A, B, C, D, E, F | 2 hours |
| You installed a new mount | A, B, C, D, E, F | 2 hours |
| You replaced the camera, or you changed its resolution | A, B, C, D, E, F | 2 hours |
| You did Procedure A again with the same camera, and nothing moved | D with the old point pair file, then F | 15 minutes |
| The mount moved on the boat, but the camera and the LiDAR stayed on the mount | E, F | 15 minutes |
| Procedure G failed | {ref}`calib-troubleshooting`, then the procedure that the symptom points to | Varies |

The procedures are:

1. {ref}`calib-proc-a`
2. {ref}`calib-proc-b`
3. {ref}`calib-proc-c`
4. {ref}`calib-proc-d`
5. {ref}`calib-proc-e`
6. {ref}`calib-proc-f`
7. {ref}`calib-quick-test`

---

## 2. Purpose

The boat does not use the ZED camera now. It uses a USB webcam for the image
and the VLP-16 for the distance. The software must know three sets of values:

| Set | What it is | File |
|---|---|---|
| Intrinsic values | The lens values of the camera: focal length (fx, fy), center point (cx, cy) and distortion | `config/webcam_calibration.yaml` and the `camera` section of `config/fusion.yaml` |
| Extrinsic values | The position and the rotation of the LiDAR relative to the camera, as a 4 × 4 matrix | `extrinsic_matrix` in `config/fusion.yaml` |
| Camera position on the boat | The position of the camera lens relative to the SBG, the reference point of the boat | `boat.camera_position` in `config/fusion.yaml` |

```{important}
Do the intrinsic calibration first. The extrinsic calibration uses the
intrinsic values.
```

```{caution}
If the camera or the LiDAR moves on the mount, do the calibrations again
({ref}`calib-which`). The old values then put each buoy in the wrong position.

A clip mount can move the camera. Attach the camera with a screw or with glue.
Then put a mark on its position.
```

```{caution}
Use the same camera, the same resolution (1280 × 720) and the same focus as on
the boat. A different focus changes the focal length.
```

---

## 3. How the system uses the calibration

`launch/vision.launch.py` starts these nodes:

| Node | Function |
|---|---|
| `usb_cam` | Reads the webcam. Publishes `/bebblebrox/video` and `/bebblebrox/video/camera_info`. Reads the intrinsic values from `camera_info_url` |
| Focus lock (`v4l2-ctl`) | Starts 3 s after `usb_cam`. Stops the autofocus and sets the focus to infinity |
| Velodyne driver | Publishes `/velodyne_points` |
| `yolo` | Finds objects in the image. Publishes `/yolo/detections` |
| `lidar_bbox_range` | Puts the LiDAR points into the image with the extrinsic values. Gives the position of each detection on `/bebblebrox/objects/yolo`. Can publish a test image on `/bebblebrox/debug/frustum` |

`lidar_bbox_range` gives the position of each object from the SBG, not from
the camera. The `x` value is forward and the `y` value is to the right, in
meters. The node adds `boat.camera_position` to the distance from the camera.

```{important}
For a buoy straight ahead, `x` is the distance from the lens plus 0.74 m. Use
this rule each time that you compare `x` with a tape measure.
```

`lidar_bbox_range` also reads `/usv/state/pose` from `usv_localization`. The
node uses the pose to correct the LiDAR points for the boat motion. Without
the pose, the node still works. But the positions are less correct while the
boat turns.

```{seealso}
The Localization pages describe `/usv/state/pose` and the SBG.
```

The calibration tools are in `scripts/`. A point pair is one board center in
the LiDAR cloud and the same point in the photo.

| Script | Function |
|---|---|
| `collect_calib_pairs.py` | You click the board in rviz and in the photo. The script calculates the board center from the LiDAR rings. It writes one point pair for each click |
| `calibrate_lidar_camera.py` | Calculates the extrinsic matrix from the point pairs with OpenCV `solvePnP` |

---

## 4. Equipment and software

### 4.1 Equipment

- The camera and the LiDAR, attached to their final mount.
- The VLP-16 interface box and its power supply (9–18 V DC).
- An Ethernet cable from the interface box to the computer.
- A printed checkerboard on a flat, rigid surface. Measure the side of one
  square with a ruler.
- A flat, rigid board for the LiDAR calibration. The team board is MDF,
  70 × 61 cm. Put a cross of tape at its center.
- A tape measure.
- A second person to hold the board.

### 4.2 Software

You can use the Jetson or a laptop. A laptop is easier, because rviz is
faster. You can also do Procedure C at home with the recorded data.

Install ROS 2 Humble (native or in a container) and these packages:

```{code-block} bash
:caption: On the computer or in the container

sudo apt install ros-humble-velodyne ros-humble-usb-cam ros-humble-image-transport-plugins ros-humble-camera-calibration v4l-utils
```

```{tip}
If you use the team dev container, add these packages to the `Dockerfile`.
Put them in a separate `RUN apt-get install` layer at the end. Then the
packages stay in the image when you make the container again.
```

In this page, `$WS` is the root of your ROS 2 workspace. In the dev container,
`$WS` is `/ws`. `$VSX` is `$WS/src/vanttec_usv/src/visionsystemx`.

---

## 5. One-time setup

(calib-python)=
### 5.1 Python environment

Some environments have NumPy 2 and an OpenCV without window support. The ZED
container and the Jetson have this problem. ROS Humble (`cv_bridge`) needs
NumPy 1, and the calibration tools need windows.

1. Run this command. Make sure that it shows NumPy 1.x and an OpenCV that
   opens windows:

   ```bash
   PYTHONPATH=/usr/lib/python3/dist-packages:$PYTHONPATH python3 -c "import numpy, cv2; print(numpy.__version__, cv2.__version__)"
   ```

2. Put `PYTHONPATH=/usr/lib/python3/dist-packages:$PYTHONPATH` before each
   command that needs windows or `cv_bridge`. The commands in this page
   already have it.

3. If you use SSH, connect with `ssh -Y` in each terminal that opens a window.
   Make sure that `echo $DISPLAY` shows a value.

```{warning}
Do not set this `PYTHONPATH` for all the system. Other tools, for example
`pyzed`, need NumPy 2 and stop working with it.
```

(calib-network)=
### 5.2 Network for the VLP-16

The VLP-16 has the address `192.168.1.201`. It sends its data to all the
computers on the network (`255.255.255.255`, UDP port 2368).

```{important}
Do these steps on the host computer, not in a container.
```

1. Find the name of the Ethernet port:

   ```bash
   ip -br link
   ```

2. Make a NetworkManager profile with a fixed address. Use your port name in
   place of `enp130s0`:

   ```bash
   sudo nmcli con add type ethernet ifname enp130s0 con-name velodyne ipv4.method manual ipv4.addresses 192.168.1.100/24 ipv6.method ignore
   ```

3. Turn on the profile:

   ```bash
   sudo nmcli con up velodyne
   ```

4. If the firewall (`ufw`) is on, open it for the port:

   ```bash
   sudo ufw allow in on enp130s0
   ```

5. Make sure that LiDAR packets arrive. You must see 3 lines from
   `192.168.1.201`:

   ```bash
   sudo tcpdump -i enp130s0 -n -c 3 udp port 2368
   ```

```{warning}
Do not use `ip addr add` for the address. NetworkManager removes a manual
address after some time, and the LiDAR data stops.
```

### 5.3 ROS isolation

If the Jetson and your computer are on the same network with the same
`ROS_DOMAIN_ID`, the topics of the two computers mix. Run this command in each
terminal of your computer:

```bash
export ROS_LOCALHOST_ONLY=1
```

---

(calib-proc-a)=
## 6. Procedure A: intrinsic calibration

```{admonition} At a glance
:class: note

- Time: approximately 15 minutes.
- You need: the camera and the checkerboard.
- Result: `config/webcam_calibration.yaml` and the `camera` section of
  `config/fusion.yaml`.
```

(calib-start-camera)=
### 6.1 Start the camera

1. Find the device of the webcam. Laptops have more cameras, for example an
   infrared camera:

   ```bash
   v4l2-ctl --list-devices
   ```

   Use the first `/dev/videoN` under the C920 name. This page uses
   `/dev/video4` as the example.

2. Start the camera:

   ```{code-block} bash
   :caption: Terminal 1

   ros2 run usb_cam usb_cam_node_exe --ros-args -p video_device:=/dev/video4 -p pixel_format:=mjpeg2rgb -p image_width:=1280 -p image_height:=720 -p framerate:=30.0 -r image_raw:=/bebblebrox/video
   ```

   The warning `Camera calibration file ... not found` is normal here.

3. Stop the autofocus:

   ```{code-block} bash
   :caption: Terminal 2

   v4l2-ctl -d /dev/video4 -c focus_automatic_continuous=0
   ```

4. Set the focus to infinity:

   ```{code-block} bash
   :caption: Terminal 2

   v4l2-ctl -d /dev/video4 -c focus_absolute=0
   ```

5. Make sure that the two values are 0:

   ```{code-block} bash
   :caption: Terminal 2

   v4l2-ctl -d /dev/video4 -l | grep focus
   ```

```{caution}
The camera starts with autofocus each time that you connect it. Do steps 3 to
5 again after each connection. If you do not, the focal length is wrong.
```

### 6.2 Calibrate

1. Count the inner corners of the checkerboard. An inner corner is a point
   where four squares touch. A board with 6 × 8 squares has 5 × 7 inner
   corners.

2. Start the calibrator. Use your inner corners for `--size`. Use the square
   side in meters for `--square`:

   ```{code-block} bash
   :caption: Terminal 2

   PYTHONPATH=/usr/lib/python3/dist-packages:$PYTHONPATH ros2 run camera_calibration cameracalibrator --size 5x7 --square 0.028 --ros-args -r image:=/bebblebrox/video
   ```

3. Set the slider "Camera type" to 0 (pinhole).

4. Hold the board 1.5–3 m from the camera. The focus is at infinity, so a near
   board is blurry.

5. Move the board slowly to all areas of the image: the corners, the edges
   and the center.

6. Turn the board to the left, to the right, up and down. Move it near and
   far.

   When the calibrator finds the board, it shows colored lines on the
   corners. The bars X, Y, Size and Skew become longer.

7. Stop at 40–60 samples. When the four bars are green, click CALIBRATE one
   time.

   ```{note}
   The window does not respond during the calculation. This is normal. Do
   not click again. The calculation is complete when the terminal shows
   `D = ...` and `K = ...`.
   ```

8. Click SAVE one time.

   ```{warning}
   Do not click COMMIT. It sends the values to `usb_cam`, and `usb_cam` can
   write them over a calibration file.
   ```

9. Extract the result. Run the command in the same environment as the
   calibrator, for example in the container:

   ```bash
   cd /tmp && tar xzf calibrationdata.tar.gz ost.yaml && cat ost.yaml
   ```

### 6.3 Install the result

1. Make sure that the values are correct:

   | Value | Correct result |
   |---|---|
   | `image_width`, `image_height` | 1280, 720 |
   | fx and fy | Difference less than 2 % |
   | cx, cy | Near 640, 360 |

2. Copy the file into the package. The `sed` command sets the camera name
   that `usb_cam` uses:

   ```bash
   cp /tmp/ost.yaml $VSX/config/webcam_calibration.yaml && sed -i 's/^camera_name: .*/camera_name: default_cam/' $VSX/config/webcam_calibration.yaml
   ```

3. Copy `camera_matrix` into `camera_matrix` in the `camera` section of
   `config/fusion.yaml`.

4. Copy `distortion_coefficients` into `dist_coeffs` in the same section.

---

(calib-proc-b)=
## 7. Procedure B: record the calibration data

A ROS bag is a file that records ROS topics. In this procedure, you record a
bag of the LiDAR and the camera while a person holds the board.

```{admonition} At a glance
:class: note

- Time: approximately 20 minutes.
- You need: all the equipment in section 4.1 and a second person.
- Result: the bag `$WS/calib_bag`.
```

(calib-start-sensors)=
### 7.1 Start the sensors

1. Make sure that LiDAR packets arrive ({ref}`calib-network`, step 5).

2. Start the LiDAR:

   ```{code-block} bash
   :caption: Terminal 1

   ros2 launch velodyne velodyne-all-nodes-VLP16-launch.py
   ```

3. Start the camera in terminal 2 ({ref}`calib-start-camera`, step 2).

4. Lock the focus in terminal 3 ({ref}`calib-start-camera`, steps 3 to 5).

5. Record a 5 s test bag:

   ```{code-block} bash
   :caption: Terminal 3

   cd /tmp && rm -rf prueba && timeout -s INT 5 ros2 bag record /velodyne_points /image_raw/compressed -o prueba; ros2 bag info prueba | grep Count; rm -rf prueba
   ```

   The two topics must have a count more than 0.

```{warning}
If `/velodyne_points` has a count of 0, do not continue. The calibration bag
will have no LiDAR data. Go to {ref}`calib-ts-lidar`.
```

```{note}
The counts are less than 5 s × the rate. The recorder needs approximately 3 s
to find the topics. Do not use `ros2 topic hz` for the point cloud, because
it shows a rate that is too low.
```

### 7.2 Board positions

The script finds the board center from the LiDAR rings. For a good result:

- Turn the board approximately 45°, like a diamond. If the board is straight,
  the script cannot find the height of its center.
- Keep the board flat and vertical. It must face the camera.
- Hold the board at its side or at its bottom edge.
- Hold each position for 5 seconds. Then move to the next position.
- Keep the full board in the image.
- Make sure that at least 2 LiDAR rings touch the board. A far or low board
  can get only 1 ring.

```{warning}
Do not hold the board against the body. The body is then in the same plane as
the board, and the board center is wrong.
```

Do 15–20 positions with this pattern:

| | Left | Center | Right |
|---|---|---|---|
| Near (3–5 m), high | Yes | Yes | Yes |
| Near (3–5 m), low | Yes | Yes | Yes |
| Far (7–10 m), high | Yes | Yes | Yes |
| Far (7–10 m), low | Yes | Yes | Yes |

"High" is above the head. "Low" is at the waist. The VLP-16 sees only ±15° up
and down. At 3–5 m, keep the board within approximately 1 m of the LiDAR
height.

(calib-record)=
### 7.3 Record

1. Measure the distance from the center of the camera lens to the center of
   the LiDAR with a tape measure. The LiDAR origin is on its axis,
   approximately 3.8 cm above its base.

2. Write down the values. You use them in {ref}`calib-proc-d`.

3. Start the recording:

   ```{code-block} bash
   :caption: Terminal 3

   cd $WS && ros2 bag record /velodyne_points /image_raw/compressed -o calib_bag
   ```

4. Wait for `All requested topics are subscribed`. Then do the positions.

5. Push Ctrl+C to stop.

6. Make sure that the two topics have data:

   ```{code-block} bash
   :caption: Terminal 3

   ros2 bag info $WS/calib_bag | grep Count
   ```

   Expected: approximately 10 clouds per second and 24–30 images per second.

```{important}
Disconnect the equipment only after step 6. If the bag has no data, you must
record again.
```

---

(calib-proc-c)=
## 8. Procedure C: collect the point pairs

```{admonition} At a glance
:class: note

- Time: approximately 30 minutes.
- You need: the bag from Procedure B. You do not need the equipment.
- Result: the point pair file `$WS/calib_pairs/corr.tsv`.
```

```{warning}
Do not start the LiDAR driver or `usb_cam` during this procedure. Their data
mixes with the bag data, and the pairs are wrong.
```

### 8.1 Start the tools

1. Play the bag. It starts paused:

   ```{code-block} bash
   :caption: Terminal 1

   ros2 bag play $WS/calib_bag --start-paused
   ```

2. Start rviz:

   ```{code-block} bash
   :caption: Terminal 2

   rviz2
   ```

3. In rviz, set this configuration:
   - Fixed Frame: `velodyne`.
   - Add → By topic → `/velodyne_points` → PointCloud2. Set Size to 0.05.
   - Add → By display type → PointCloud2, topic `/calib/board_points`. Set a
     fixed color and Size 0.08. This display shows the points that the script
     uses.
   - Add → By display type → PointStamped, topic `/calib/board_center`. Set
     Radius 0.1.

4. Optional: to see the camera image in rviz, start this node. Then add an
   Image display for `/bebblebrox/video`:

   ```{code-block} bash
   :caption: Terminal 4 (optional)

   ros2 run image_transport republish compressed raw --ros-args -r in/compressed:=/image_raw/compressed -r out:=/bebblebrox/video
   ```

5. Start the script. Use the size of your board in meters:

   ```{code-block} bash
   :caption: Terminal 3

   PYTHONPATH=/usr/lib/python3/dist-packages:$PYTHONPATH python3 $VSX/scripts/collect_calib_pairs.py --ros-args -p board_w:=0.70 -p board_h:=0.61 -p image_topic:=/image_raw/compressed -p out_dir:=$WS/calib_pairs
   ```

   The script must show a line that starts with
   `ready: board edges 0.7x0.61m`.

### 8.2 Collect one pair

Do these steps for each board position:

1. Click in terminal 1. This gives it the keyboard focus.

2. Push the space bar to play. When the board stops in a new position, push
   the space bar again to pause.

3. In rviz, select Publish Point (or push P). Click on the board in the point
   cloud.

4. Read the message in terminal 3. The `rms` value is the fit error of the
   board plane:

   | Message | Meaning | Action |
   |---|---|---|
   | `board center ... rms=X cm`, X < 2.5 | Good fit | Continue to step 5 |
   | `rms` more than 2.5 cm | A different object is in the fit | Push Esc in the photo window. Click a different area of the board |
   | `need >=2 rings` | Only 1 ring touches the board | Go to the next position |
   | `closest image is +X s from the cloud` | No photo near the time of the cloud | Push Esc. Click again |

5. Find the photo window. It can be behind other windows.

6. Click on the board center (the tape cross). To move the cross, click again.

7. Push Enter to save. Push Esc to discard.

8. Make sure that terminal 3 shows `saved posNN`.

```{tip}
- Publish Point stops after each click. Select it again for each pair.
- To go back in the bag, stop terminal 1 with Ctrl+C. Then start it again
  with `--start-offset <seconds>`. The script adds the next pairs to the
  same file.
- To start the pairs again, stop the script and delete `$WS/calib_pairs`.
```

### 8.3 Result

The script writes these files:

- `$WS/calib_pairs/corr.tsv`: one comment line, then one line `u v x y z` for
  each pair. The script writes each line to the disk immediately.
- `$WS/calib_pairs/posNN.png`: the photo of each pair.

---

(calib-proc-d)=
## 9. Procedure D: calculate the extrinsic values

```{admonition} At a glance
:class: note

- Time: approximately 10 minutes.
- You need: `corr.tsv` from Procedure C and the intrinsic values from
  Procedure A.
- Result: `extrinsic_matrix` in `config/fusion.yaml`.
```

An inlier is a pair that agrees with the calculated matrix. The reprojection
error is the distance in pixels between a clicked point and the calculated
point.

1. Do the calculation:

   ```bash
   cd $VSX && python3 scripts/calibrate_lidar_camera.py --intrinsics config/webcam_calibration.yaml --corr $WS/calib_pairs/corr.tsv
   ```

   ```{warning}
   Do not use `--fusion-out`. It writes the correct values, but it removes
   all the comments from `fusion.yaml`.
   ```

2. Make sure that the result is in these limits:

   | Value | Limit |
   |---|---|
   | `mean inlier err` | Less than 3 px. At 3 px or more, the script exits with code 2 |
   | Inliers | At least 80 % of the pairs |
   | Last column of the matrix (tx, ty, tz) | Must agree with the tape measure from {ref}`calib-record`. This column is the LiDAR position in camera axes: x right, y down, z forward |

3. If some pairs are `OUT` with a large error, open `corr.tsv` and delete
   those lines. Then do step 1 again.

4. If the mean error stays at 3 px or more, go to {ref}`calib-ts-extrinsic`.
   Do the same if the translation does not agree with the tape measure.

5. Copy the matrix into `extrinsic_matrix` in `config/fusion.yaml`. Keep the
   format and the comments of the file.

6. Keep `corr.tsv` outside the repository, or attach it to the pull request.

```{tip}
Keep `corr.tsv` after the calibration. If you do Procedure A again and
nothing moved, you can do this procedure again with the same file.
```

---

(calib-proc-e)=
## 10. Procedure E: measure the camera position on the boat

```{admonition} At a glance
:class: note

- Time: approximately 15 minutes.
- You need: the boat with the camera and LiDAR mount, and a tape measure.
- Result: `boat.camera_position` in `config/fusion.yaml`.
```

The SBG is the reference point of the boat. `usv_localization` gives the
position of the SBG, and the missions place each object from that point.

```{caution}
If `boat.camera_position` is wrong, each buoy has an error of the same
distance. The missions then place all the buoys too near or too far.
```

1. Measure the forward distance from the center of the SBG to the center of
   the camera lens. Forward is along the boat axis, positive to the bow.

2. Measure the side distance between the same two points. The side distance
   is positive to starboard (the right side).

3. Write the two values in `boat.camera_position` in `config/fusion.yaml`, in
   meters:

   ```yaml
   boat:
     camera_position: [0.74, 0.0]   # camera from the SBG, x forward, y right [m]
   ```

4. Write the date of the measurement in the comment on the same line.

```{note}
Do not change `surface_to_center_m` in this procedure. The boat value is
`0.0`. With `0.0`, the position is the front face of the buoy that the LiDAR
hits, not the buoy center.
```

---

(calib-proc-f)=
## 11. Procedure F: install and test on the Jetson

```{admonition} At a glance
:class: note

- Time: approximately 30 minutes.
- You need: the Jetson on the boat, a buoy and a tape measure.
- Result: the new calibration runs on the boat, and you know that the buoy
  distances are correct.
```

1. Commit `config/webcam_calibration.yaml` and `config/fusion.yaml`. Merge them
   to `main` of `visionsystemx`.

2. Get the new files:

   ```{code-block} bash
   :caption: On the Jetson

   cd ~/vanttec_usv/src/visionsystemx && git checkout main && git pull
   ```

3. Build the package:

   ```{code-block} bash
   :caption: On the Jetson

   cd ~/vanttec_usv && colcon build --packages-select visionsystemx && source install/setup.bash
   ```

4. Make sure that `v4l2-ctl` is installed. If it is not installed, install
   `v4l-utils`.

5. Find the webcam device with `v4l2-ctl --list-devices`. If it is not
   `/dev/video0`, change `video_device` in `launch/vision.launch.py`.

6. Make sure that `camera_info_url` in `launch/vision.launch.py` points to the
   calibration file on the Jetson. The launch file uses this full path:
   `/home/vanttec/vanttec_usv/src/visionsystemx/config/webcam_calibration.yaml`.

7. Turn on the test image. Set `enable_debug` to `True` for
   `lidar_bbox_range` in `launch/vision.launch.py`. Then do step 3 again.

   ```{note}
   The launch file sets `enable_debug` to `False` by default. The test image
   uses CPU on the Jetson.
   ```

8. Start the system:

   ```{code-block} bash
   :caption: On the Jetson

   ros2 launch visionsystemx vision.launch.py
   ```

9. Make sure that the intrinsic values are loaded. The first value of `k`
   must be the fx of the calibration, not 0. For the calibration in
   {ref}`calib-reference`, fx is 931.46:

   ```{code-block} bash
   :caption: On the Jetson, second terminal

   ros2 topic echo /bebblebrox/video/camera_info --once
   ```

10. Look at `/bebblebrox/debug/frustum` with `rqt_image_view` or
    `web_video_server`. The LiDAR points must be on the objects.

11. Put a buoy straight ahead at a known distance from the lens: 5, 10 and
    15 m. Keep the boat stopped.

12. Read `x` for the buoy:

    ```{code-block} bash
    :caption: On the Jetson, second terminal

    ros2 topic echo /bebblebrox/objects/yolo --once
    ```

13. Make sure that `x` is correct. The correct `x` is the tape measure from
    the lens to the front face of the buoy, plus 0.74 m. The difference must
    be less than approximately 20 cm.

14. Set `enable_debug` to `False` again. Then do step 3 again.

```{warning}
Do step 14 before each run. With `enable_debug` set to `True`, the node uses
CPU that the other nodes need.
```

---

(calib-quick-test)=
## 12. Procedure G: quick test before a run

```{admonition} At a glance
:class: note

- Time: approximately 5 minutes.
- When: before each test day and before each competition run.
- You need: one buoy and a tape measure.
- Result: you know that the calibration is still good. This test does not
  change the calibration.
```

1. Make sure that the camera and the LiDAR are at their marks on the mount.
   Make sure that the mount screws are tight.

   ```{caution}
   If something moved, stop here. Go to {ref}`calib-which`.
   ```

2. Start the system:

   ```{code-block} bash
   :caption: On the Jetson

   ros2 launch visionsystemx vision.launch.py
   ```

3. Wait 5 s. Then make sure that the focus lock worked. The two values must
   be 0:

   ```{code-block} bash
   :caption: On the Jetson, second terminal

   v4l2-ctl -d /dev/video0 -l | grep focus
   ```

4. Make sure that the intrinsic values are loaded. The first value of `k`
   must be 931.46, not 0:

   ```{code-block} bash
   :caption: On the Jetson, second terminal

   ros2 topic echo /bebblebrox/video/camera_info --once
   ```

5. Make sure that the camera and the LiDAR publish. Each topic must show a
   count more than 0:

   ```{code-block} bash
   :caption: On the Jetson, second terminal

   cd /tmp && rm -rf check && timeout -s INT 5 ros2 bag record /velodyne_points /bebblebrox/video/compressed -o check; ros2 bag info check | grep Count; rm -rf check
   ```

6. Put a buoy straight ahead, for example 5 m from the lens.

7. Make sure that `x` in `/bebblebrox/objects/yolo` is the tape measure plus
   0.74 m. The difference must be less than approximately 20 cm.

If a step fails, find the symptom in {ref}`calib-troubleshooting`.

---

(calib-reference)=
## 13. Reference values

Calibration of November 2026 (C920, 1280 × 720, focus 0, team mount):

| Value | Result |
|---|---|
| fx, fy | 931.46, 939.07 |
| cx, cy | 625.36, 356.76 |
| Distortion (k1, k2, p1, p2, k3) | 0.114, −0.179, −0.0025, −0.0051, 0 |
| Extrinsic pairs | 17, with 15 inliers |
| Mean reprojection error | 1.53 px |
| LiDAR relative to camera | Approximately 11 cm up, 10 cm back, 1 cm to the side |
| Rotation | Approximately 2.4° yaw between the camera and the LiDAR |
| Camera relative to the SBG (`boat.camera_position`) | 0.74 m forward, 0 m to the side. The lens is 0.115 m above the SBG. Tape measure, 2026-12-08 |

```{note}
With autofocus on, the same camera gave fx = 912. A focus change causes a
focal length change of approximately 2 %. At the image edge, this is 13 px.
```

---

(calib-troubleshooting)=
## 14. Troubleshooting

Find the symptom in the left column. Then do the remedy in the right column.

### 14.1 Python and display

| Symptom | Cause | Remedy |
|---|---|---|
| `AttributeError: _ARRAY_API not found` or `numpy.core.multiarray failed to import` | NumPy 2 is installed, but OpenCV or `cv_bridge` needs NumPy 1 | Put the `PYTHONPATH` value from {ref}`calib-python` before the command. On the Jetson, you can also install `numpy<2` in `~/.local`. Run `pip3 check` after |
| `The function is not implemented. Rebuild the library with ... GTK` | This OpenCV has no window support, for example the CUDA build on the Jetson | Use the `PYTHONPATH` value from {ref}`calib-python`. It selects the apt OpenCV |
| `Can't initialize GTK backend` or `could not connect to display` | The terminal has no display | Connect with `ssh -Y`. Make sure that `echo $DISPLAY` shows a value |
| `$DISPLAY` is empty after `ssh -Y` | The SSH server does not forward X11 | On the Jetson: install `xauth`, set `X11Forwarding yes` in `/etc/ssh/sshd_config`, and restart `ssh` |
| rviz stops with an OpenGL error over SSH | SSH has no GPU rendering | Start rviz with `LIBGL_ALWAYS_SOFTWARE=1 rviz2` |
| `ros2: error: unrecognized arguments` | `ros2 topic hz` accepts only one topic | Run the command one time for each topic |
| `error: no such option: --image:` | ROS 1 syntax | Use `--ros-args -r image:=/topic` |

### 14.2 Camera

| Symptom | Cause | Remedy |
|---|---|---|
| `mjpeg2rgb is unsupported by the selected device` | Wrong device. Laptops have an infrared camera (8-bit gray, 640 × 360) | Find the C920 with `v4l2-ctl --list-devices` |
| `Permission denied` on `focus_absolute` | You cannot change `focus_absolute` while autofocus is on | Send `focus_automatic_continuous=0` first. Then send `focus_absolute=0` as a second command |
| `unknown control 'focus_auto'` in the `usb_cam` log | `usb_cam` uses an old control name, so the autofocus stays on | `vision.launch.py` locks the focus with `v4l2-ctl`. For a manual start, lock it yourself ({ref}`calib-start-camera`) |
| `/bebblebrox/video/camera_info` has `k` with all 0 | `usb_cam` did not load a calibration file | Use `vision.launch.py`, or give `camera_info_url`. Stop other `usb_cam` nodes |
| `Camera calibration file ... default_cam.yaml not found` | No `camera_info_url` | None. This is not a problem for recording or for intrinsic calibration |
| `/bebblebrox/video/compressed` does not exist | A manual `usb_cam` with a remap publishes `/image_raw/compressed` | Use `/image_raw/compressed`. `vision.launch.py` publishes `/bebblebrox/video/compressed` |
| The camera rate is 24 fps, not 30 | Low light. The camera uses a longer exposure | None. This is not a problem for the calibration |

### 14.3 Intrinsic calibrator

| Symptom | Cause | Remedy |
|---|---|---|
| `Package 'camera_calibration' not found` | The package is not installed | Run `sudo apt install ros-humble-camera-calibration`. Open a new terminal |
| The image is gray and no lines show | The calibrator does not find the board. The gray image is normal | Make sure that `--size` is the number of inner corners. Hold the board 1.5–3 m away. Show the full board with its white border |
| Camera type shows 1 (fisheye) | Default slider position | Set it to 0 (pinhole) |
| The window does not respond after CALIBRATE | The calculation stops the window. This is normal | Wait. Do not click again. Next time, use 40–60 samples |
| SAVE does not become blue | The window was frozen, or a second CALIBRATE started | Wait for the second calculation. The values in the terminal are also correct |
| `tar: calibrationdata.tar.gz: Cannot open` | The file is in `/tmp` of the environment that ran the calibrator, for example the container | Run the `tar` command in that environment |

(calib-ts-lidar)=
### 14.4 LiDAR and network

| Symptom | Cause | Remedy |
|---|---|---|
| `tcpdump` shows nothing | No power, no cable, or wrong port | Make sure that the power LED is on, the cable is connected and the port name is correct |
| `sudo: tcpdump: command not found` | You are in the container | Run the command on the host computer |
| `tcpdump` shows packets, but `/velodyne_points` has no data | The port has no IPv4 address, or `ufw` stops the packets | Make the NetworkManager profile ({ref}`calib-network`). Run `sudo ufw allow in on <port>` |
| The address goes away after some time | NetworkManager removes manual addresses | Use the `nmcli` profile, not `ip addr add` |
| `ros2 topic hz /velodyne_points` shows approximately 3 Hz | The Python tool is slow for large clouds | Record a 5 s test bag ({ref}`calib-start-sensors`). The correct rate is 10 Hz |
| Small `RcvbufErrors` count in `/proc/net/snmp` | The UDP receive buffer is small | Optional: `sudo sysctl -w net.core.rmem_max=26214400 net.core.rmem_default=26214400` |
| The bag has 0 clouds | The LiDAR was disconnected, or the driver stopped | Delete the bag. Record the test bag first |

### 14.5 Point pair collection

| Symptom | Cause | Remedy |
|---|---|---|
| rviz shows nothing. Fixed Frame shows `No tf data` | The bag is paused (`--start-paused`) | Click the bag terminal. Push the space bar |
| The space bar does nothing | The bag terminal does not have the keyboard focus | Click on the bag terminal first |
| No photo window after a click | The click was not on a point, or Fixed Frame is not `velodyne` | Click on a point of the board. Read the warning in the script terminal |
| `click in 'map', cloud in 'velodyne'` | Wrong Fixed Frame | Set Fixed Frame to `velodyne` |
| `no cloud/image received yet` | Wrong `image_topic`, or the bag is not playing | Use the compressed topic of the bag. Play the bag for 1 s |
| `rms` is large on most pairs | The body of the holder is in the board plane, or the board is not turned | Hold the board at its side. Turn it approximately 45°. Record again |
| `need >=2 rings on the board` | The board is far, small or out of the ring area | Use a nearer position or a larger board |
| You need to go back in the bag | `ros2 bag play` has no rewind key | Start it again with `--start-offset <seconds>` |

(calib-ts-extrinsic)=
### 14.6 Extrinsic result

| Symptom | Cause | Remedy |
|---|---|---|
| Mean error 3 px or more, with many `OUT` pairs | Bad pairs: wrong board center or wrong pixel | Delete the pairs with a large error. Use the photo `posNN.png` to find the correct pixel |
| A pixel is `1280 720` | That is the image size, not the cursor position. Pinta shows both | Delete the pair |
| The error is mostly vertical | The 3D points are on a ring, not at the board center | Use `collect_calib_pairs.py`, not manual clicks |
| The error is low, but the translation does not agree with the tape measure | Wrong intrinsic values, or the pairs are only in one area | Do Procedure A again with the focus locked. Add positions in all areas |
| `fusion.yaml` lost its comments | `--fusion-out` writes the file again without comments | Run `git checkout config/fusion.yaml`. Copy only the values |

### 14.7 Test on the boat

Padding entries are empty entries that fill the object list to 10 entries.

| Symptom | Cause | Remedy |
|---|---|---|
| `/bebblebrox/debug/frustum` has no data | `vision.launch.py` sets `enable_debug: False` | Set it to `True` and build again ({ref}`calib-proc-f`, step 7) |
| `x` is approximately 0.74 m more than the tape measure from the lens | This is normal. `x` is measured from the SBG | Add the forward value of `boat.camera_position` to the tape measure |
| Entries with `x` and `y` 0, `type` `ignore`, `color` -1 and an empty `uuid` | These are padding entries. This is normal (`pad_to`) | None. `global_obstacle_register_node` skips these entries |
| An entry with `type` `ignore` and `color` -1, but with a `uuid` | The node found no distance for that box. The last LiDAR cloud is more than 1 s old (`cloud_timeout`), or the box has less than 3 LiDAR points (`min_hits`) | Make sure that `/velodyne_points` has data ({ref}`calib-quick-test`, step 5). For a small or far buoy, move it nearer |
| Each buoy is short or long by the same distance | Wrong `boat.camera_position` | Do {ref}`calib-proc-e` again |
| The buoy positions spread while the boat turns | `/usv/state/pose` is missing, or the detection latency is wrong | Start `usv_localization`. Make sure that `timing.detection_latency_s` in `fusion.yaml` is the boat value, 0.3 s |

### 14.8 Build and launch

| Symptom | Cause | Remedy |
|---|---|---|
| `failed to create symbolic link ... existing path cannot be removed` | The workspace was built before without `--symlink-install` | Build without `--symlink-install`, or delete `build/` and `install/` |
| `No known features for CXX compiler "GNU"` | Old CMake cache, for example after a new container | Delete `build/<package>` and build again |
| `vision.launch.py` starts only `yolo` | The installed launch file is old, or `yolo` comes from a different launch file | Run `git pull` and build again. Stop the other launch files |
| The topics of the Jetson show on the laptop | Same `ROS_DOMAIN_ID` on the same network | Run `export ROS_LOCALHOST_ONLY=1` in each laptop terminal |
