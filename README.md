# Xsens MTi Driver for ROS 2

ROS 2 driver for Xsens MTi IMU sensors. This package wraps the Xsens Device API and publishes IMU, GNSS, filter, and diagnostic data as ROS messages.

This is a third-party driver based on MT SDK 2021.2. For official Xsens product support and device documentation, see the [Xsens knowledge base](https://base.xsens.com). The MT SDK can be downloaded from the [Xsens software downloads page](https://www.xsens.com/software-downloads).

## Supported Devices

The driver is intended for the following Xsens MTi product lines:

- MTi 1-series
- MTi 10-series
- MTi 100-series
- MTi 600-series

It has been tested on `amd64` and `aarch64` systems.

## Requirements

- ROS 2 Foxy or Galactic
- `colcon`
- C++14 compiler
- GCC 5.4.0 or newer on Linux

The package depends on:

- `ament_cmake`
- `rclcpp`
- `tf2`
- `tf2_ros`
- `std_msgs`
- `geometry_msgs`
- `sensor_msgs`

The visualization launch file also uses `rviz2` and `robot_state_publisher`.

## Build

Clone or copy this package into the `src` directory of a ROS 2 workspace:

```bash
cd ~/ros2_ws/src
git clone <repository-url> bluespace_ai_xsens_ros_mti_driver
```

Build the package from the workspace root:

```bash
cd ~/ros2_ws
colcon build --packages-select bluespace_ai_xsens_mti_driver
source install/setup.bash
```

The `xspublic` libraries are built automatically by `CMakeLists.txt` before linking the ROS node. To build them manually:

```bash
cd ~/ros2_ws/src/bluespace_ai_xsens_ros_mti_driver/lib/xspublic
make
```

## Device Setup

Before launching the node, configure the MTi device to output the data you want to publish. For example, enable orientation output before using the display launch file.

Connection and publisher settings are stored in:

```text
param/xsens_mti_node.yaml
```

By default, the driver scans all ports and connects to the first MTi device it finds:

```yaml
scan_for_devices: true
```

To connect to a specific serial port, disable scanning and set `port` and `baudrate`:

```yaml
scan_for_devices: false
port: "/dev/ttyUSB0"
baudrate: 115200
```

You can also restrict discovery to a specific device ID:

```yaml
device_id: "077007EF"
```

## Run

Launch the driver:

```bash
ros2 launch bluespace_ai_xsens_mti_driver xsens_mti_node.launch.py
```

After the device is detected, inspect a topic from another terminal:

```bash
ros2 topic echo /filter/quaternion
```

Launch the driver with RViz visualization:

```bash
ros2 launch bluespace_ai_xsens_mti_driver display.launch.py
```

## Parameters

Common parameters are defined in `param/xsens_mti_node.yaml`.

| Parameter | Default | Description |
| --- | --- | --- |
| `scan_for_devices` | `true` | Scan all ports and use the first detected MTi device. |
| `port` | `""` | Serial port used when `scan_for_devices` is `false`. |
| `baudrate` | `115200` | Serial baud rate used with a fixed `port`. |
| `device_id` | `""` | Optional uppercase hexadecimal device ID filter. |
| `enable_logging` | `false` | Enable MTB logging through the Xsens API. |
| `log_file` | `log.mtb` | Log file name. Relative paths are written under `~/.ros/`. |
| `publisher_queue_size` | `5` | Queue size used by publishers. |
| `frame_id` | `imu_link` | Frame ID used by sensor messages and TF child frame. |

Publisher parameters can be set to `false` to disable individual outputs:

- `pub_imu`
- `pub_quaternion`
- `pub_mag`
- `pub_angular_velocity`
- `pub_acceleration`
- `pub_free_acceleration`
- `pub_dq`
- `pub_dv`
- `pub_sampletime`
- `pub_temperature`
- `pub_pressure`
- `pub_gnss`
- `pub_twist`
- `pub_transform`
- `pub_positionLLA`
- `pub_velocity`

The covariance values for IMU and magnetometer messages can be overridden with:

- `linear_acceleration_stddev`
- `angular_velocity_stddev`
- `orientation_stddev`
- `magnetic_field_stddev`

Use decimal values in these arrays, for example `[0.0, 0.0, 0.0]`.

## Published Topics

| Topic | Message type | Controlled by |
| --- | --- | --- |
| `/imu/data` | `sensor_msgs/msg/Imu` | `pub_imu` |
| `/filter/quaternion` | `geometry_msgs/msg/QuaternionStamped` | `pub_quaternion` |
| `/imu/mag` | `sensor_msgs/msg/MagneticField` | `pub_mag` |
| `/imu/angular_velocity` | `geometry_msgs/msg/Vector3Stamped` | `pub_angular_velocity` |
| `/imu/acceleration` | `geometry_msgs/msg/Vector3Stamped` | `pub_acceleration` |
| `/filter/free_acceleration` | `geometry_msgs/msg/Vector3Stamped` | `pub_free_acceleration` |
| `/imu/dq` | `geometry_msgs/msg/QuaternionStamped` | `pub_dq` |
| `/imu/dv` | `geometry_msgs/msg/Vector3Stamped` | `pub_dv` |
| `/imu/time_ref` | `sensor_msgs/msg/TimeReference` | `pub_sampletime` |
| `/temperature` | `sensor_msgs/msg/Temperature` | `pub_temperature` |
| `/pressure` | `sensor_msgs/msg/FluidPressure` | `pub_pressure` |
| `/gnss` | `sensor_msgs/msg/NavSatFix` | `pub_gnss` |
| `/filter/twist` | `geometry_msgs/msg/TwistStamped` | `pub_twist` |
| `/filter/positionlla` | `geometry_msgs/msg/Vector3Stamped` | `pub_positionLLA` |
| `/filter/velocity` | `geometry_msgs/msg/Vector3Stamped` | `pub_velocity` |
| `/tf` | `geometry_msgs/msg/TransformStamped` | `pub_transform` |

## Notes

ROS message timestamps are assigned when data arrives in the driver. At high output rates, for example 100 Hz, intervals between reads can vary because of USB or FTDI buffering.

For more stable sensor timing, use the device-reported timestamp from `/imu/time_ref`.

## Troubleshooting

### Device Is Not Recognized

Support for the MTi-1 Development Board is present in recent Linux kernels. If your kernel does not recognize the board, add the FTDI device manually:

```bash
sudo /sbin/modprobe ftdi_sio
echo 2639 0300 | sudo tee /sys/bus/usb-serial/drivers/ftdi_sio/new_id
```

### Device Is Recognized but Cannot Be Opened

Check the serial device permissions:

```bash
ls -l /dev/ttyUSB0
groups
```

The device is often owned by the `dialout` or `uucp` group. Add your user to the correct group:

```bash
sudo usermod -a -G dialout "$USER"
newgrp dialout
```

Replace `dialout` if your device uses a different group.

Alternatively, install a udev rule in `/etc/udev/rules.d/99-custom.rules`:

```text
SUBSYSTEM=="tty", ATTRS{idVendor}=="2639", ACTION=="add", GROUP="dialout", MODE="0660"
```

### Device Is Busy After Plug-In

If the device is busy for about 20 seconds after being plugged in, `ModemManager` may be probing it. Removing or disabling `ModemManager` can resolve this on dedicated robot systems.

## Acknowledgement

Thanks to Steven Gies and the engineering team at Xsens Technologies for testing this driver against the MTi IMU product portfolio and reviewing the driver source.
