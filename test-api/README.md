# Test API Scripts

This directory collects scripts and examples that help customers and integrators explore Sentera camera APIs and integrate camera functionality into their projects. Each entry below summarizes the script's purpose and quick-start requirements; add a new entry here as additional test APIs are added.

## Requirements

- Python 3.10 or newer
- `websocket-client`
- The camera must be running the most recent firmware version. New firmware can be found in the following locations.
    - 65R -> https://support.senterasensors.com/65r-sensor-user-guide/65r-sensor/firmware-update/latest-version
    - 6X  -> https://support.senterasensors.com/home/6x-series-sensors-user-guide/6x-series-sensors/firmware-update/latest-version

Install dependencies from the repository root:

```sh
python -m pip install -r test-api/requirements.txt
```

The script does not require a local ROS installation.

## Available test APIs

| Script | Purpose | Requirements / notes |
| --- | --- | --- |
| [`ros_camera_control.py`](ros_camera_control.py) | Interactive camera control example. Connects to the camera's ROS bridge over WebSocket and demonstrates topic subscriptions, advertisements and publishing, service calls, capture sessions, image capture, and calibration. | Python 3.10+, `websocket-client`, and network access to the camera's bridge on port `9090`. Defaults to `ws://192.168.42.1:9090`. |

## Quick start: ros_camera_control.py

Run from the repository root:

```sh
python -m pip install -r test-api/requirements.txt
python test-api/ros_camera_control.py
```

Use `python test-api/ros_camera_control.py --verbose` to log raw JSON traffic. To connect to a camera at another IP address, update the default IP in the script. At the interactive prompt, `help` lists commands such as `start`, `capture`, `cal`, `listen_capture`, `verbose`, and `exit`.

The example prints session and image-storage locations in a human-readable form. Verbose mode shows the underlying ROS bridge messages and responses. See the script for implementation details; camera-specific topics, message types, and service names must match the interfaces supported by the target camera.
