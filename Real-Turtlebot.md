# Real Turtlebot Tutorials

In this section, we'll explore some of the differences between simulated and real world robots.

For this, we will be using a real Turtlebot3. There are two models, the Burger and the Waffle. They look somewhat as they sound!

![Turtlebot3 Models](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/real-turtlebot-docs/media/turtlebot3_models.webp)

More info on the Turtlebot 3 [here](https://docs.robotis.com/docs/systems/turtlebot3/overview/)

**Let's get started!**

## First steps

### Make sure there is a Turtlebot that has been turned on
You can tell by the led lights and the spinning lidar atop the turtlebot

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

This will create a bunch of Tmux panes and start a Rviz window to visualise what the Turtlebot can see:
