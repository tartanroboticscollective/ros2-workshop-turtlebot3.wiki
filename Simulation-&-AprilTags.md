# AprilTag simulation

This guide covers `2_apriltagsim/dev_session.sh` and the `apriltag-sim` ROS package. It starts a Docker Compose development container with terminals in tmux. The script starts the container and Zenoh router; you build the package and launch the simulated world from a container terminal.

## Start the development session

```bash
2_apriltagsim/dev_session.sh
```

The script builds and starts the Compose service, then opens the `ros2-workshop` tmux session. It provides a main container shell, a Zenoh pane, and additional shell panes. It does not launch Gazebo or the AprilTag detector automatically.

Use the `Main terminal` pane and run:

```bash
rbuild
rsource
ros2 launch apriltag-sim apriltag_world.launch.xml
```

- `rbuild` builds the workspace with `colcon build --symlink-install` 
- `rsource` loads the workspace's install environment.

## What the launch file starts

`apriltag_world.launch.xml` brings up:

- The Gazebo Sim AprilTag box world.
- A custom TurtleBot3 model with a camera (higher resolution than burger_cam), lidar, IMU, and ROS-Gazebo topic bridge.
- Navigation2 using the map shipped in `src/apriltag-sim/map/`.
- The `apriltag_ros` detector configured for the `36h11` family, tag IDs 0–3, and 0.2 m tag size.

The detector receives the camera image and camera-info topics `/camera/image_raw` and `/camera/camera_info`. The package already contains the map used by this launch file; you do not need to create a map first.

Follow the same step for navigation in [[Simulation| Simulation]] to initialise the robot localisation.

## Run the automatic movement and tracking

#TODO code to move with april tag. I envision doing a service where user can input a number [0,3] and the tb will search and move to the wall with the corresponding apriltag

## Stop the session

From the host, run:

```bash
bash 2_apriltagsim/dev_session.sh --stop
```

This kills the `ros2-workshop` tmux session and runs `docker compose down`. Use `bash 2_apriltagsim/dev_session.sh --help` to see the script's options.

