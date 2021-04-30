# Fetch the Rviz Gazebo simulation from agewell-smart-beam (private)

```bash
cd <your Catkin workspace>/src
```
```bash
git clone https://github.com/introlab/agewell-smart-beam.git
```
```bash
cd <your Catkin workspace>
```
```bash
catkin_make
```
Test the simulation:
```bash
roslaunch beam_bringup Beam.launch simulation:=true run_local:=true joystick_port:=js0 rtabmapviz:=false localization:=false
```

# Opentera-WebRTC-ROS on Beam Gazebo simulation
Be sure to have Rviz Gazebo simulation from agewell-smart-beam (private) in your Catkin workspace as describe earlier
```bash
cd <your Catkin workspace>/src
```
```bash
git clone https://github.com/introlab/opentera-webrtc-ros.git
```
```bash
cd <your Catkin workspace>
```
```bash
catkin_make
```
```bash
roslaunch opentera-webrtc-ros sim_beam.launch
```
**Note:** The launch file of opentera-webrtc-ros package might not be up to date and you may also have to remap some nodes in [`beam.launch`](https://github.com/introlab/opentera-webrtc-ros/blob/f8c038bd0d2219b931403e8433b8eee2b820d4b4/opentera-webrtc-ros/launch/beam.launch) in order to make it work. You may want to use the command:
```bash
rqt_graph
```
in order to visualize all the node and topics for remap.

In case the package is not up to date you will want to create a new launch file with the following in it in the right order:
1. `<include file="$(find opentera_webrtc_ros)/launch/beam.launch"/>`
2. `<include file="$(find beam_bringup)/launch/Beam.launch"/>` with the right parameters according what you want to do, take a look at the [Package Information](https://github.com/introlab/agewell-smart-beam/blob/dev_sim/ros_pkgs/robots/beam/beam_bringup/README.md) (private)

# Opentera-WebRTC-ROS on Beam in real life
You will need to create a new launch file with the following in it in the right order:
1. `<include file="$(find opentera_webrtc_ros)/launch/beam.launch"/>`
2. `<include file="$(find beam_bringup)/launch/Beam.launch"/>` with the right parameters according what you want to do, take a look at the [Package Information](https://github.com/introlab/agewell-smart-beam/blob/dev_sim/ros_pkgs/robots/beam/beam_bringup/README.md) (private)

You can remap the topics with the corresponding one in `beam.launch` file from opentera-webrtc-ros package.

---

**Maybe it should be better to create your own launch file with the steps describe in the precedent section.**

---

**Note 2:** This documentation is not exhaustive and need to be complete.

For more information on how to run Beam on simulation as well as in real life take a look at the [Package Information](https://github.com/introlab/agewell-smart-beam/blob/dev_sim/ros_pkgs/robots/beam/beam_bringup/README.md) (private)

Take a look at [agewell-smart-beam](https://github.com/introlab/agewell-smart-beam) (private)