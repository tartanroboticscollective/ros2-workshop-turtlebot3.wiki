**_Main Repo has been ported to Pixi - Only use Docker for the [docker branch](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/tree/docker)_**

# Docker Setup instructions

Docker is a fantastic tool: it allows you to run software, independent of hardware. *That's crazy!*

It does this by creating a virtual software layer that simulates physical hardware, an operating system or other software dependencies.

Via this "virtualisation" technology, you can run software "in a container" which includes all of its dependencies therein, thus being able to run <u>anywhere</u>. 
Anywhere that can run Docker, that is.

For example, you could run Linux software on a Windows computer, and vice-versa!

This is a gross over-simplification. For the full story, please check [the official docs](https://docs.docker.com/get-started/docker-overview/). 

*Full Disclosure:* You don't *need* Docker to run ROS2, you can install ROS2 and it runs natively in Ubuntu as well as other operating systems. 
But, it helps a lot to package many dependencies together and deploy a working setup on any system that can run Docker.

## Setup with our script

[Our automatic Docker setup script](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/blob/main/setup/get-docker.sh) is really simple to use.

First, go to the setup folder in our repository:
```bash
cd ros2-workshop-turtlebot3/setup
```

Then, run the script:
```bash
./get-docker.sh
```

<u>That's it!</u>

When asked for your sudo password, please type it in and press enter.

Otherwise, please follow any and all instructions in the script. You will be asked to reboot after, please do!

## I've seen this script elsewhere...
Time to fess up. We didn't create this script. The fantastic people at the official Docker github repo did: https://github.com/docker/docker-install

**However**, we have modified this script to run the [Linux post-install steps](https://docs.docker.com/engine/install/linux-postinstall/) automatically, so Docker may be used without sudo powers.

These are our additions to the script:
```bash
reboot() {
    echo 'Reboot now? (y/n)'
    read -r x

    if [[ "$x" == "y" ]]; then
        /sbin/reboot
    fi
}

linux_post_install() {
    # Create the docker group if it doesn't already exist.
    if ! getent group docker > /dev/null 2>&1; then
        sudo groupadd docker
        echo "Created docker group."
    else
        echo "docker group already exists."
    fi

    # Add the current user to the docker group.
    sudo usermod -aG docker "$USER"
    echo "Added $USER to the docker group."

    # The current shell does not automatically pick up the new group membership.
    # Test Docker using a new shell with the docker group.
    if sg docker -c "docker run hello-world"; then
        echo "Running Docker without sudo now!"
    else
        echo "Docker test failed. You may need to log out and back in first."
    fi

    echo
    echo "Docker group membership has been configured."
    echo "Please log out and back in (or reboot) for the change to apply to your normal shell."
    reboot
}
```
