![ROS101](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/main/media/banner_ros101.png)
# ROS 2 Workshop TurtleBot3 Wiki

**Use this page to guide yourself through the ROS 101 workshop!**
## Workshop roadmap

| Guide | What it covers |
| --- | --- |
| [Setup](#requirements) | **Start Here** |
| [Introduction](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/wiki/Introduction) | Understand the key concepts of ROS2: Nodes, Topics, Services, and more...|
| [Simulation](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/wiki/Simulation) | Run TurtleBot3 in Gazebo, teleoperate it, build a map, then load that map in Navigation2. |
| [Simulation & AprilTags](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/wiki/AprilTag%E2%80%90Simulation) | Build and run the custom AprilTag Gazebo world, robot camera, navigation stack, and AprilTag detector. |
| [Real Turtlebot](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/wiki/Real-Turtlebot)| Connect to a real robot, introspect the published topics, inspect the TF tree, and see how it compares to simulation. |

## Suggested path

1. Follow [[Simulation|Simulation]] to learn the Docker and tmux workflow, then create a map for Navigation2.
2. Follow [[Simulation & AprilTags|Simulation & AprilTags]] to launch the separate custom world and detect its tags.
3. Follow [[Real Turtlebot|Real Turtlebot]] to launch the separate custom world and detect its tags.

The two launchers use the same tmux session and Docker container names. Stop one session before starting the other.

## Requirements

- Ubuntu laptop
- [Tmux](https://tmux.app/#install)
- [Docker](https://docs.docker.com/desktop/#next-steps)

Please ensure you have a working Linux laptop with both Tmux and Docker installed (Tested on Ubuntu).

If possible, please clone this repository and run one of our scripts to ensure you have pulled the docker image before you arrive!

### Setup Instructions

First of all, please clone this repository locally on your machine:
```bash
git clone https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3.git
```

Unless you have Tmux and Docker manually installed, we provide convenient setup scripts to install both (For Ubuntu):

- [Tmux setup](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/wiki/TmuxSetup)
- [Docker setup](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/wiki/DockerSetup)

**Warning:** Tested only on Ubuntu

Please follow the instructions above to setup Docker and Tmux automagically.

<u>Having both tools installed before the workshop will ensure you can follow along without issues.</u>

### Am I ready for the workshop now?

Yes! Maybe! Let's find out!

Once you have a Linux (Ubuntu) laptop with both Docker and Tmux setup (with our without our magic scripts), navigate to the main repository folder:
```bash
cd ros2-workshop-turtlebot3
```

And run this script:
```bash
./0_intro/start_2dteleop.sh
```

Multiple things should happen, don't panic!

The script:

- Opens a series of panels using Tmux
- Pulls and runs the latest version of our Docker image (Which includes everything required for this workshop)
- Runs TurtleSim, a 2D simulator of a turtle robot!

If you see something like this, congratulations! You are ready to go!
![2D Turtlesim](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/update-documentation-prettify/media/ROS101_2dturtlesim.png)

If not, don't worry. We will help you fix any issues at the start of the workshop.

If you do have time and want to breeze through the workshop material, feel free to get familiarised with the repository, Docker, and Tmux.

**If and only if** you used our Tmux setup script, you will also have an enhanced Tmux configuration enabling mouse support, and you will be able to use these short-cuts:

![Tmux Cheat Sheet](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/update-documentation-prettify/media/tmux_cheatsheet_ROS101.jpg)
