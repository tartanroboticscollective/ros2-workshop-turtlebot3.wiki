# Tmux Setup instructions

Tmux is a great tool, it allows you to create terminals, within terminals!

It is a Terminal Multiplexer (hence the name), and it is an extremely useful tool for robotics software.

You can find more in the official website [tmux.app](https://tmux.app/)

*Full Disclosure:* You don't *need* Tmux to run ROS2. But it helps significantly when you are running many different components in many different terminals!

## Setup with our script

[Our automatic Tmux setup script](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/main/setup/install_tmux.sh) is really simple to use.

First, go to the setup folder in our repository:
```bash
cd ros2-workshop-turtlebot3/setup
```

Then, run the script:
```bash
./install_tmux.sh
```

<u>That's it!</u>

When asked for your sudo password, please type it in and press enter.

The script consists of the minimum amount of commands to install Tmux, as well as copying our custom configuration for quality of life improvements like mouse control and better shortcuts:
```bash
# Install dependencies & Tmux
sudo apt update && sudo apt -y install tmux

# Install config
cp $(pwd)/tmux.conf $HOME/.tmux.conf
```

Feel free to inspect our [`.tmux.conf`](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/main/setup/tmux.conf) configuration too, specially if you are learning how Tmux works.

Afterwards, you will be using our much better short-cuts!

![tmux_cheatsheet](https://raw.githubusercontent.com/tartanroboticscollective/ros2-workshop-turtlebot3/main/media/tmux_cheatsheet_ROS101.jpg)
