# Environment

| Item | Value |
|---|---|
| Host | macOS |
| VM | UTM, Ubuntu 24.04 (the release ROS 2 Jazzy packages target; check yours with `lsb_release -a`) |
| ROS 2 | Jazzy |
| Teleoperation | keyboard (`teleop_twist_keyboard`), no gamepad |
| ML | PyTorch (CPU inside the VM) |

## Setup notes

Install only what each lab needs; record every package added here so the setup can be reproduced.

```bash
# ROS 2 Jazzy: follow the official Ubuntu (deb packages) installation guide, then:
source /opt/ros/jazzy/setup.bash

# Workspace
cd ros2_ws
colcon build --symlink-install
source install/setup.bash
```

| Date | Added | For |
|---|---|---|
| | | |
