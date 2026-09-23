# Simulation: teleoperation, mapping, and navigation

This guide covers the scripts in `1_simulation/`. They run a TurtleBot3 Gazebo session in Docker and arrange its terminals in tmux.

![3D Sim Teleop](https://github.com/tartanroboticscollective/ros2-workshop-turtlebot3/raw/readme-overview-setup/media/test_2.gif)

## Launch Simulations

Run one of these commands from the repository root:

```bash
1_simulation/start_3dteleop.sh
1_simulation/start_3dmapping.sh
1_simulation/start_3dnavigation.sh
```
> **Optional**
Each script defaults to `waffle_pi`. To select a different model, pass `-m` or `--model` before starting: 
`1_simulation/start_3dteleop.sh --model burger_cam`
---
The built-in usage text lists `burger_cam` and `waffle_pi` as examples. `-h` or `--help` prints the script's usage.

| Script | Starts in tmux |
| --- | --- |
| `start_3dteleop.sh` | Zenoh, TurtleBot3 Gazebo, RViz2, and keyboard teleoperation. |
| `start_3dmapping.sh` | Zenoh, Gazebo, Cartographer, keyboard teleoperation, and a terminal prepared to save a map. |
| `start_3dnavigation.sh` | Zenoh, Gazebo, Navigation2 with the saved map, and keyboard teleoperation. |

The scripts create a tmux session named `ros2-workshop` and a Docker container named `ros2-workshop-turtlebot3`. If that tmux session already exists, a launcher attaches to it. Stop the current session before switching launchers.

## Create a map

1. Start mapping:

   ```bash
   bash 1_simulation/start_3dmapping.sh
   ```

2. In the `Teleop` pane, drive around the Gazebo world so Cartographer can observe the space. Use the tmux pane keys below to switch panes.
3. The `Main terminal` pane opens a container shell with this map saver command prepared:

   ```bash
   ros2 run nav2_map_server map_saver_cli -f /turtlebot_ws/maps/map
   ```

   If it is waiting at the shell prompt, press Enter to run it. Wait for the map saver to finish.
4. The output is `maps/map.yaml` and `maps/map.pgm` in the repository. The container mounts the host `maps/` directory at `/turtlebot_ws/maps`.

The navigation script expects `maps/map.yaml` to exist. The repository initially contains only `maps/.gitkeep`, so create or supply a map before launching Navigation2.

## Navigate with the saved map

After saving the map, stop the mapping session and run:

```bash
1_simulation/start_3dnavigation.sh
```

This launcher runs `turtlebot3_navigation2 navigation2.launch.py` with `/turtlebot_ws/maps/map.yaml`. 

It is important to set the robot's initial pose and send a navigation goal in rviz to initialise the locatisation. The teleop pane also starts keyboard control; 
Avoid driving manually with Navigation2, and set a point in the map from Rviz tocommand the robot to plan for a route.
