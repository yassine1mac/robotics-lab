# robotics-lab

My robotics work during the **M2 IA²VR** (Artificial Intelligence, Vision & Robotics) at Université de Lorraine, Nancy, 2026 – 2027: ROS 2, Thymio, perception, planning, navigation and control.

This is a learning log, not a showcase of finished systems. Each lab says plainly where it stands, what I actually ran and what I measured. If a result isn't written down here, I haven't got it yet.

## Status

| # | Lab | Topics | Status |
|---|---|---|---|
| 01 | [ROS 2 + PyTorch driving](labs/01-ros2-pytorch-driving) | ROS 2 Jazzy, teleoperation, learning a driving policy in simulation | In progress |
| 02 | [Thymio](labs/02-thymio) | sensors, reactive behaviours, ROS 2 interface | Not documented yet |
| 03 | [Perception](labs/03-perception) | camera pipeline, detection, sensor fusion | Planned |
| 04 | [Planning & navigation](labs/04-planning-navigation) | path planning, obstacle avoidance, Nav2 | Planned |
| 05 | [Control](labs/05-control) | closed-loop control of a mobile robot | Planned |

**Status legend:** *Planned*: covered later in the M2 · *Not documented yet*: work exists, write-up pending · *In progress*: being worked on now · *Done*: runs end to end, results recorded below the lab.

## Environment

- Ubuntu in a UTM virtual machine on macOS
- ROS 2 Jazzy, Python 3, PyTorch
- Details and setup notes: [docs/ENVIRONMENT.md](docs/ENVIRONMENT.md)

## Layout

```
labs/<nn-name>/README.md   write-up of each lab (template: docs/LAB_TEMPLATE.md)
ros2_ws/src/               my own ROS 2 packages, built with colcon
media/                     screenshots, short videos, plots
```

## Course material

Lab statements and starter code belong to the course teams and are not copied here. Where a course requires work to be submitted to a group repository, that repository remains the reference version; this one holds my notes and my own code, published only where the course allows it.
