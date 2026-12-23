# KUKA ROS 2 Simulation: Complete VirtualBox Setup Guide

Based on [REZ3LIET/KUKA-ROS2](https://github.com/REZ3LIET/KUKA-ROS2/blob/main/README.md). This is a companion setup guide, not a claim that the upstream repository was modified. Commands assume Windows 11 hosting VirtualBox, Ubuntu 22.04 in the VM, and ROS 2 Humble. The repository is simulation-only, not a hardware KUKA driver.

## 1. Prepare the virtual machine

1. Install Oracle VirtualBox on Windows 11 and create a VM with an Ubuntu 22.04 desktop ISO.
2. Suggested resources if your host can spare them: 4 CPU cores, 8 GB RAM, 60 GB dynamically allocated disk. Leave adequate resources for Windows.
3. In VirtualBox Settings > Display, try VMSVGA and 128 MB video memory. 3D acceleration may help or cause graphics problems depending on host drivers; toggle it if Gazebo/RViz fails.
4. Install Ubuntu and reboot into the installed system, not the ISO installer. Open Terminal with Ctrl+Alt+T.

Verify the OS:

```bash
lsb_release -a
```

Expect Ubuntu 22.04. Do not follow these Humble apt commands on Ubuntu 24.04 or 26.x.

## 2. Install ROS 2 Humble (skip if already working)

Follow the official Ubuntu deb package instructions, including locale, Ubuntu Universe, ROS apt repository and key setup:
https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html

Once the ROS apt repository is configured:

```bash
sudo apt update
sudo apt install ros-humble-desktop ros-dev-tools
source /opt/ros/humble/setup.bash
echo "$ROS_DISTRO"
```

Expected: `humble`. For a VM where Humble is already installed, just run the last two commands. Do not overwrite a working installation unnecessarily.

## 3. Install project dependencies

```bash
sudo apt update
sudo apt install -y git python3-colcon-common-extensions python3-rosdep
sudo apt install -y ros-humble-moveit
```

The upstream README lists `ros-humble-gz` and `ros-humble-ign-ros2-control`. Package availability depends on configured repositories and the Gazebo integration release. **Do not assume the package name `ros-humble-gz` is available:** you previously encountered an 'Unable to locate package' error. Inspect first:

```bash
apt-cache policy ros-humble-ros-gz ros-humble-ros-ign ros-humble-ign-ros2-control ros-humble-gz
```

For Gazebo Fortress with Humble, consult the official ROS/Gazebo pairing and installation documentation before selecting packages:
https://gazebosim.org/docs/fortress/ros_installation/

Install only packages that actually exist in your configured repositories and match Fortress. For example, **if available**:

```bash
sudo apt install ros-humble-ros-gz ros-humble-ign-ros2-control
```

If apt cannot find one, stop and resolve its repository/version rather than substituting a random Gazebo version. Verify installed integration packages:

```bash
ros2 pkg list | grep -E 'ros_gz|ros_ign|ign_ros2_control|moveit'
```

## 4. Create the workspace and clone the project

```bash
mkdir -p ~/kuka_ws/src
cd ~/kuka_ws/src
git clone https://github.com/REZ3LIET/KUKA-ROS2.git
ls ~/kuka_ws/src/KUKA-ROS2
```

You should find `kuka_control`, `kuka_description`, `kuka_gazebo`, `moveit`, and `robotiq_description`. The ROS packages live inside this repository folder, under `src`.

## 5. Resolve dependencies and build

```bash
source /opt/ros/humble/setup.bash
sudo rosdep init
rosdep update
cd ~/kuka_ws
rosdep install --from-paths src --ignore-src -r -y --rosdistro humble
colcon build --symlink-install
```

If `sudo rosdep init` reports already initialized, continue to `rosdep update`. If rosdep cannot resolve a dependency or colcon fails, read the **first actual error** before proceeding. Some third-party packages may require fixes or specific versions; successful execution is not guaranteed by this README.

Then:

```bash
source ~/kuka_ws/install/setup.bash
ros2 pkg list | grep -E 'kuka|control_actions'
```

A package name appearing confirms ROS can discover it, not that the simulation works.

## 6. Launch the KUKA simulation

Open Terminal A:

```bash
source /opt/ros/humble/setup.bash
source ~/kuka_ws/install/setup.bash
ros2 launch kuka_gazebo kuka_bringup.launch.py \
  'ign_gz:=True' \
  'use_sime_time:=True' \
  'robot_name:=kuka_arm' \
  'namespace:=' \
  'gripper_name:=' \
  'position_x:=0.0' \
  'position_y:=0.0' \
  'orientation_yaw:=0.0'
```

`use_sime_time` is the spelling shown in the upstream README. Verify it against the actual launch file rather than silently changing it to the conventional `use_sim_time`.

Expected: Gazebo starts and a KUKA arm is spawned. First startup can be slow in VirtualBox. If the process errors, do not proceed to movement commands.

## 7. Check the ROS control interface

Open Terminal B while Terminal A is running:

```bash
source /opt/ros/humble/setup.bash
source ~/kuka_ws/install/setup.bash
ros2 action list -t
ros2 action info /Move
```

The upstream project documents an action server `/Move`. The Python client talks to this ROS action, **not directly to Gazebo or an IP address**. The server and its controller configuration determine which simulated robot moves.

Inspect its goal schema:

```bash
ros2 interface show control_actions/action/Move
```

If `/Move` is absent, troubleshoot the launch and control nodes first. Do not send goals blindly.

## 8. Run the repository's Python control example

Open Terminal C, keeping the simulation running:

```bash
source /opt/ros/humble/setup.bash
source ~/kuka_ws/install/setup.bash
cd ~/kuka_ws/src/KUKA-ROS2/kuka_control/control_scripts/scripts
python3 action_helper.py
```

**Caution:** Read the script before running it: it may send movement commands immediately. Confirm the simulation is running, the action exists, and the commanded motion is suitable. This is for the simulated robot only.

View the example:

```bash
less action_helper.py
```

Look for the `ActionClient`, `Move` action goal, and the action name `/Move`. This is the connection discussed in our earlier Python examples.

## 9. Understand Python movement and path planning

- `MoveJ`: a joint-space movement; the end effector may follow a curved path.
- `MoveL`: a Cartesian straight-line movement if the server supports and correctly implements it.
- MoveIt 2: plans trajectories with kinematic and collision constraints, subject to the project configuration.
- A faster diagonal transfer is not automatically safe or optimal. Verify the planned trajectory, joint limits, collision geometry and simulated execution.

The exact fields and supported action strings are determined by this repository's `control_actions/action/Move` interface and server implementation. Do not invent commands from generic KUKA documentation.

## 10. Multiple robots

The upstream README says to edit the robot list in:

`~/kuka_ws/src/KUKA-ROS2/kuka_gazebo/launch/multi_kuka_bringup.launch.py`

Then rebuild if needed and launch:

```bash
cd ~/kuka_ws
colcon build --symlink-install
source install/setup.bash
ros2 launch kuka_gazebo multi_kuka_bringup.launch.py
```

Check the actual actions:

```bash
ros2 action list -t
```

For independent control, each robot needs correctly namespaced controllers/action servers, such as `/kuka_1/Move` and `/kuka_2/Move` **only if the launch/control configuration creates those names**. Merely changing the client string does not create a server. A single-robot `/Move` client selects whichever server owns that name.

## 11. Everyday startup after reboot

Terminal A:

```bash
source /opt/ros/humble/setup.bash
source ~/kuka_ws/install/setup.bash
ros2 launch kuka_gazebo kuka_bringup.launch.py
```

Terminal B:

```bash
source /opt/ros/humble/setup.bash
source ~/kuka_ws/install/setup.bash
ros2 action list -t
```

Once `/Move` exists, run the example as in section 8. You do not need to rebuild on every boot unless source files or build configuration changed.

## 12. Troubleshooting

| Symptom | Check |
| --- | --- |
| `ros2: command not found` | `source /opt/ros/humble/setup.bash`; check ROS installation. |
| `Package 'kuka_gazebo' not found` | Build from `~/kuka_ws`, source `~/kuka_ws/install/setup.bash`, inspect colcon errors. |
| `Unable to locate package ros-humble-gz` | This was encountered previously. Inspect `apt-cache policy`; check Fortress-specific package/repository guidance. |
| `No action server /Move` | Keep launch running, run `ros2 action list -t`, inspect launch/controller errors. |
| Gazebo blank/crashes | Check VM 3D settings, graphics drivers, RAM, and CPU allocation. |
| Robot appears but does not move | Inspect controllers, action server, goal/result, and simulation time. |
| Python import error | Source workspace and check whether the relevant package built successfully. |

Useful diagnostics:

```bash
echo "$ROS_DISTRO"
ros2 pkg list | grep kuka
ros2 action list -t
ros2 node list
ros2 control list_controllers
```

The final command works only if a compatible controller manager is running and the `ros2controlcli` tool is installed.

## References

- Original project README: https://github.com/REZ3LIET/KUKA-ROS2/blob/main/README.md
- ROS 2 Humble installation: https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html
- Gazebo Fortress ROS installation: https://gazebosim.org/docs/fortress/ros_installation/
- MoveIt 2 documentation: https://moveit.picknik.ai/humble/index.html

This companion guide is based on the repository README and our prior troubleshooting. It has **not** been validated end-to-end on your particular VirtualBox machine.
