# TurtleBot3 Lidar Obstacle Avoidance (ROS 2 Jazzy + Gazebo Harmonic)

A ROS 2 node that uses lidar data to make a simulated TurtleBot3 drive forward and avoid obstacles in Gazebo.

When something is closer than 0.5 m in front of the robot, it stops and turns toward the side with more free space. Otherwise it drives forward.

## How it works

```
Gazebo lidar --> /scan --> avoider node --> /cmd_vel --> robot wheels
```

- The node subscribes to `/scan` (`sensor_msgs/LaserScan`).
- It finds the nearest distance in three areas: front, left and right.
- It publishes speed commands on `/cmd_vel` (`geometry_msgs/TwistStamped`).
- Once the robot starts turning, it keeps the same direction until the front is clearly free. This stops it from switching back and forth in corners.
- Readings of `-inf` (closer than the lidar minimum range) are treated as blocked.

## Requirements

- Ubuntu 24.04
- ROS 2 Jazzy
- Gazebo Harmonic (`ros-jazzy-ros-gz`)
- TurtleBot3 simulation packages, `jazzy` branch (`turtlebot3`, `turtlebot3_msgs`, `turtlebot3_simulations`)
- RViz2 (optional)

## Build

Clone this repository into the `src` folder of your workspace, next to the TurtleBot3 packages:

```bash
cd ~/ws_ros2/src
git clone https://github.com/nabeelkhan49/turtlebot3-lidar-obstacle-avoidance-ros2.git obstacle_avoidance
cd ~/ws_ros2
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install --packages-select obstacle_avoidance
source install/setup.bash
```

## Run

Start everything with one command:

```bash
export TURTLEBOT3_MODEL=burger
ros2 launch obstacle_avoidance avoid_world.launch.xml
```

Options:

```bash
ros2 launch obstacle_avoidance avoid_world.launch.xml stop_dist:=0.7
ros2 launch obstacle_avoidance avoid_world.launch.xml rviz:=false
ros2 launch obstacle_avoidance avoid_world.launch.xml world_launch:=turtlebot3_house.launch.py
```

### Run the nodes one by one

Open a separate terminal for each step. In every terminal, run this first:

```bash
source /opt/ros/jazzy/setup.bash
source ~/ws_ros2/install/setup.bash
export TURTLEBOT3_MODEL=burger
```

Terminal 1, simulation:

```bash
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

Terminal 2, avoider node:

```bash
ros2 run obstacle_avoidance avoider --ros-args -p use_sim_time:=true
```

Terminal 3, RViz2 (optional):

```bash
rviz2 -d ~/ws_ros2/install/obstacle_avoidance/share/obstacle_avoidance/rviz/avoid.rviz \
  --ros-args -p use_sim_time:=true
```

## Parameters

| Parameter | Default | Meaning |
|---|---|---|
| `stop_dist` | 0.5 m | Stop and turn when the front is closer than this |
| `clear_margin` | 0.15 m | Extra free space needed before driving again |
| `forward_speed` | 0.15 m/s | Driving speed |
| `turn_speed` | 0.6 rad/s | Turning speed |
| `front_angle` | 30 deg | Half-width of the front area |

Example:

```bash
ros2 run obstacle_avoidance avoider --ros-args -p use_sim_time:=true -p stop_dist:=0.7
```

## Project structure

```
obstacle_avoidance/
├── launch/
│   └── avoid_world.launch.xml
├── rviz/
│   └── avoid.rviz
├── obstacle_avoidance/
│   ├── __init__.py
│   └── avoider.py
├── resource/
│   └── obstacle_avoidance
├── package.xml
├── setup.py
└── setup.cfg
```

## Troubleshooting

- **Robot does not move:** run `ros2 topic info /cmd_vel`. On Jazzy it is usually `TwistStamped`. If yours shows `Twist`, change the message type in `avoider.py`.
- **Robot not visible in Gazebo:** the camera may be looking elsewhere. Right-click the robot in the entity list and choose **Move to**.
- **Nothing in RViz:** set the LaserScan reliability to Best Effort, and try Fixed Frame `odom`.
- **Package or executable not found:** run `source install/setup.bash` in that terminal.

## License

Apache-2.0
