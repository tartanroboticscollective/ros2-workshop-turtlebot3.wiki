![ROS101](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/main/media/banner_ros101.png)
# ROS 2 Workshop TurtleBot3 Wiki

**Use this page to guide yourself through the ROS 101 workshop!**

[Presentation Slides](https://canva.link/idlgn55dyyifszx)

:warning: **This repo has been ported to use Pixi instead of Docker** :warning: 

:information_source: Docs and presentation slides may refer to Pixi, Docker or both. You need only one of these two to run through the workshop material. We recommend to use Pixi on the `main` branch. The docker workflow remains available in the [docker branch](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/tree/docker). :information_source:

## Workshop roadmap

| Guide | What it covers |
| --- | --- |
| [Setup](#setup) | **Start Here** |
| [[Introduction]] | Understand the key concepts of ROS2: Nodes, Topics, Services, and more...|
| [[Simulation]] | Run TurtleBot3 in Gazebo, teleoperate it, build a map, then load that map in Navigation2. |
| [[Simulation & AprilTags]] | Build and run the custom AprilTag Gazebo world, robot camera, navigation stack, and AprilTag detector. |
| [[Real Turtlebot]] | Connect to a real robot, introspect the published topics, inspect the TF tree, and see how it compares to simulation. |

## Tutorials

1. Follow [[Simulation]] to learn the Pixi/Docker and Tmux workflow, then create a map for the Turtlebot to autonomously navigate!
2. Follow [[Simulation & AprilTags]] to launch a custom 3D world in Gazebo and use the perception stack in simulation!
3. Follow [[Real Turtlebot]] to connect to a real robot, and practice all you have learned up to this point!

The scripts use the same Tmux session and Pixi/Docker container names. Please stop a running session before starting another.

## Setup

:computer: Ubuntu laptop

:pager: [Tmux](https://tmux.app/#install)

:package: [Pixi](https://pixi.prefix.dev/latest/installation/) - Main branch

:whale2: [Docker](https://docs.docker.com/desktop/#next-steps) - [Docker branch only](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/tree/docker)

Please ensure you have a working Linux laptop with Tmux, and either Pixi or Docker installed. 

Full compatibility in Ubuntu. Tested on NixOS / MacOS / Windows with Pixi.

If possible, <u>**please clone this repository and run one of our scripts to ensure you have pulled the pixi/docker files before you arrive!**</u>

### Setup Instructions

First of all, please clone this repository locally on your machine:
```bash
git clone https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3.git
```

For the `main` branch, please ensure you have [Pixi installed](https://pixi.prefix.dev/latest/installation/).


Unless you have Tmux and Docker manually installed, we provide convenient setup scripts to install both (For Ubuntu):

- [[Tmux setup]]
- [[Docker setup]] - [Docker branch only](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/tree/docker)

**Warning:** Tested only on Ubuntu

Please follow the instructions above to setup Docker and Tmux automagically.

<u>Having both tools installed before the workshop will ensure you can follow along without issues.</u>

### Am I ready for the workshop now?

Yes! Maybe! Let's find out!

Once you have a Linux (Ubuntu) laptop with both Pixi/Docker and Tmux setup (with our without our magic scripts), navigate to the main repository folder:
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
- Pulls and runs the latest version of our Pixi/Docker image (Which includes everything required for this workshop)
- Runs TurtleSim, a 2D simulator of a turtle robot!

If you see something like this, congratulations! You are ready to go!
![2D Turtlesim](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/main/media/ROS101_2dturtlesim.png)

If not, don't worry. We will help you fix any issues at the start of the workshop.

If you do have time and want to breeze through the workshop material, feel free to get familiarised with the repository, Pixi/Docker, and Tmux.

**If and only if** you used our Tmux setup script, you will also have an enhanced Tmux configuration enabling mouse support, and you will be able to use these short-cuts:

![Tmux Cheat Sheet](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/main/media/tmux_cheatsheet_ROS101.jpg)
