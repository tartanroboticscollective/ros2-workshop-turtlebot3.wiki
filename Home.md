![ROS101](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/readme-overview-setup/media/banner_ros101.png)
# ROS 2 Workshop TurtleBot3 Wiki

### Use this page to guide yourself through the workshop ROS 101!

#TODO

- Install guide
- Intro with turtlesim
- Real Robot


## Requirements

- Run the commands from the repository root on a Linux desktop with Docker running and permission to use it.
- Install `tmux`. Gazebo and RViz2 need a working X11 desktop; `docker/run.sh` runs `xhost +` for GUI access (use the setup script).
- The first start pulls the workshop image from GitHub Container Registry, so the host needs network access.

## Workshop roadmap

| Guide | What it covers |
| --- | --- |
| How to Run| #TODO|
| First Steps| #TODO|
| [Simulation](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/wiki/Simulation) | Run TurtleBot3 in Gazebo, teleoperate it, build a map, then load that map in Navigation2. |
| [AprilTag-Simulation](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/wiki/AprilTag%E2%80%90Simulation) | Build and run the custom AprilTag Gazebo world, robot camera, navigation stack, and AprilTag detector. |
|Real Robot| #TODO|

## Suggested path

1. Follow [[Simulation|Simulation]] to learn the Docker and tmux workflow, then create a map for Navigation2.
2. Follow [[AprilTag-Simulation|AprilTag simulation]] to launch the separate custom world and detect its tags.

The two launchers use the same tmux session and Docker container names. Stop one session before starting the other.
