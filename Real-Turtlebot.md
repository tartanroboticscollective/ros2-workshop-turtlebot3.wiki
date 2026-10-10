# Real Turtlebot Tutorials

In this section, we'll explore some of the differences between simulated and real world robots.

For this, we will be using a real TurtleBot3. There are two models, the Burger and the Waffle. They look somewhat like you would expect!

![Turtlebot3 Models](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/real-turtlebot-docs/media/turtlebot3_models.webp)

More info on the Turtlebot 3 [here](https://docs.robotis.com/docs/systems/turtlebot3/overview/)

**Let's get started!**

## First steps

### Make sure your Turtlebot has been turned on
You can tell by the pretty led lights and the spinning lidar atop the turtlebot

<img src="https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/real-turtlebot-docs/media/Turtlebot_take_off.gif" width="30%">

### Connect to your Turtlebot using our script

Inside the repository directory, the folder `3_realturtlebot` contains what we will need, so please go into the folder:
```bash
cd 3_realturtlebot
```

Then, let's check the ip of your turtlebot on a sticker on the robot itself. 
It will be in the classic range of `192.168.1.XX` where XX is the last digits of your ip.

Finally, to run the script with the target ip:
```bash
./start_realteleop.sh -ip 192.168.1.XX
```

### Cleanup your windows

This will create a bunch of Tmux panes and start an Rviz window to visualise what the Turtlebot can see.

Which looks a bit disorganised, let's clean it up first by moving the windows around:

<img src="https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/real-turtlebot-docs/media/turtlebot_rqt_rviz_1.png" width="45%">
<img src="https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/real-turtlebot-docs/media/turtlebot_rqt_rviz_2.png" width="45%">

Aaah, much better! Now, we can see 2 main windows:
- `RViz`: Main ROS Visualiser (Thus the name), converting 0s and 1s into 2d/3d data that our eyes can parse as useful info
- `rqt`: Main GUI for plugin-based ROS introspection. It has many, many useful bits, but today we will be exploring:
  - `rqt_graph`: Shows the ROS network, i.e. ROS nodes, topics, and how they are all connected to each other
  - `rqt_tf_tree`: Shows the TF tree, i.e. the hierarchical tree of Transformation Frames and how they are all connected to each other

You can interact with the rqt GUI by clicking on the main top menu:

<img src="https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/real-turtlebot-docs/media/open_rqt_graph.gif" width="45%">
<img src="https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/real-turtlebot-docs/media/open_rqt_tf_tree.gif" width="45%">

## What is going on

Well. Many things!
1. Both the turtlebot and your computer are running a Zenoh ROS2 router.
2. TODO

## TF Tree

![alt](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/real-turtlebot-docs/media/turtlebot_apriltag_tf-tree.png)
