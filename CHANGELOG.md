# Changelog

## Forthcoming

**WARNING**: This release comes with new RaphCore firmware (1.1.0) and bootloader (1.1.0), which are not installed automatically when flashing the OS. Many of the changes below, including parameter overrides and robot namespace support, require the new firmware. After flashing RaphOS, follow the [firmware update guide](https://docs.fictionlab.pl/raph-rover/guides/firmware-update) and update both the firmware and the bootloader. This update still has to be done in recovery mode.

### System

* RaphOS is now available in two variants:

    * **Lite** - the equivalent of the previous releases, without a graphical environment.
    * **Full** - additionally includes a desktop environment, a web browser and ROS desktop tools such as RViz. The desktop can be used with a monitor connected to the HDMI port or remotely with a VNC client (port 5900, default password: `fictionlab`). Remote access also works with no monitor connected.

* Added the `/etc/ros/parameter_overrides.yaml` file for changing the parameters of the robot's nodes, such as driving limits, LiDAR filters or camera frame rate. The changes are applied after running `ros-nodes-restart` and persist between reboots. They are also reapplied automatically if the RaphCore controller restarts on its own. **Note:** After removing a controller parameter from the file, the robot needs to be power cycled or soft rebooted to bring back the default value.
* Setting `ROBOT_NAMESPACE` in `/etc/ros/setup.bash` now applies to the whole robot. Previously, the topics, services and TF frames of the RaphCore controller and the TF frames of the camera were left without the namespace, which made it difficult to use multiple rovers in one ROS network.
* Added notifications about available firmware updates. When the firmware on the robot is older than the one shipped with the system, a message with a link to the update instructions is displayed in the WebUI and after logging in to the terminal.
* Once both the firmware and the bootloader are at version 1.1.0, subsequent updates no longer require booting the robot into recovery mode. The update script uploads the new version while the robot is running, offers to restart the controller and verifies that the update was applied.
* Added `ros2 run raph_fw hardware_test` command, which checks the software versions, IMU, batteries, motors and servo calibration, and reports which checks failed.
* Added `ros2 run raph_fw motor_check` command, which lets you move a selected wheel or servo to check if the motors are connected correctly. **WARNING**: Both commands move the servos, and `motor_check` also spins the wheels. Make sure the robot has enough free space around it.
* Fixed ROS nodes not always shutting down cleanly when being stopped or restarted.
* Updated system and ROS packages to newer versions.

### WebUI

* The result of servo calibration and steering mode changes now includes the reason for a failure (e.g. `Can't start calibration while e-stop is active`) instead of a generic error.
* Increased the time the WebUI waits for servo calibration to finish, as the new calibration procedure takes longer.
* Battery values are now displayed without decimal places by default.
* Fixed the firmware, bootloader and OS versions not being displayed in the menu when the robot uses a namespace.

### Driving and odometry

* Changed the servo calibration procedure. Each servo now moves to both of its end stops and uses the distance between them to find the center and verify the result. The calibration no longer relies on the limit sensors and works with both the old and the new end stop design.
* Added support for limiting jerk, which makes the robot speed up and slow down more smoothly. It is enabled by default for gamepad teleoperation (`ackermann_jerk` parameter) and can be set in the `jerk` field of Ackermann drive commands. For velocity commands (`cmd_vel`), it is disabled by default and can be enabled with the `drivetrain.cmd_vel_jerk` parameter.
* Gamepad teleoperation parameters, such as speed limits and button mapping, can now be changed while the node is running. Using a gamepad with too few buttons or axes now results in an error message instead of a crash.
* Odometry messages now include the linear and angular velocity of the robot, as well as covariance values. IMU messages now also include the covariance of angular velocity and linear acceleration. This makes them easier to use with sensor fusion and navigation packages.
* Added optional 3D odometry, which takes the robot's inclination into account and also estimates its height. It can be enabled with the `drivetrain.enable_3d_odometry` parameter.
* Corrected the default wheel radius from 80 mm to 83 mm to match the actual wheels. The driving speed and the traveled distance reported by odometry should now be more accurate. If you compensated for this difference in your own software, you may need to remove the correction.
* Reduced IMU noise and improved gyroscope drift correction. The drift is now estimated only when the wheels are not moving, so slow turns are no longer mistaken for drift.
* Fixed the robot entering the idle state right after startup, before receiving any driving command.
* Fixed an issue where motors could lose their configured parameters after releasing the emergency stop.
* Fixed an issue where motors could end up in a wrong control mode if the mode was changed while they were disabled.

### Camera

* Added `oak/capture_still` service, which takes a single full resolution photo (4000x3000) and publishes it on the `oak/rgb_still/image_still` topic.
* Added support for running neural networks directly on the camera. Object detection, classification and segmentation models can be loaded from the Luxonis Model Zoo or from a local file. The results are published on the `oak/nn/*` topics, along with a preview image with the results drawn on it. This feature is disabled by default and can be enabled with the `nn.enabled` parameter. **Note:** Models from the Model Zoo require internet access on the first use.
* Image streams are now processed by the camera and sent to the computer only when something is subscribed to them, which reduces the camera load and USB traffic.
* Undistorted color images are now computed by the camera instead of the onboard computer.
* The point cloud is now limited to 5 Hz by default to reduce the load on the onboard computer. The limit can be changed with the `pointcloud.max_rate` parameter.
* Camera calibration data published with the images now accounts for all the cropping, scaling and rotation done by the camera.
* **WARNING**: The `device.mx_id` camera parameter was renamed to `device.id`, and the `isp_scale_num` and `isp_scale_den` parameters were removed. If you use a custom camera configuration, you need to update it.

### LiDAR

* Replaced the LiDAR driver. The topic names stay the same, but the LiDAR now scans at 20 Hz instead of 10 Hz by default. **WARNING**: The driver node is now called `rplidar_driver` and uses different parameters (e.g. `rpm` instead of `scan_frequency`). The `start_motor` and `stop_motor` services also changed their type to `std_srvs/srv/Trigger`.
* Adjusted the filtering of LiDAR scans to the current robot design. Points that come from the robot body, antennas and motor covers are now removed from the filtered scan.

### Power, LEDs and diagnostics

* The battery level shown on the LED panels now changes color from green to red as the battery discharges.
* Added an LED animation that shows how long the maintenance button needs to be held to start servo calibration.
* Fixed the LED animation for failed servo calibration not correctly indicating which servo has failed.
* Fixed the animations for connecting and disconnecting a battery, which could be displayed incorrectly, especially when the battery was low.
* Improved the accuracy of the reported energy usage by measuring power 100 times per second instead of once per second.
* Logs from the RaphCore controller are now published on the `/rosout` topic, so they can be viewed with standard ROS tools together with the logs from other nodes.
* Motor diagnostics now include information about communication faults, and the `controller/get_controller_info` service now also returns the firmware version of each motor.
* Various stability fixes in the RaphCore firmware.
