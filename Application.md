# ScanRig App

## Table of Contents

* [**Dependencies Installation**](#dependencies-installation)
    - [**Ubuntu**](#ubuntu)
    - [**Windows**](#windows)
* [**Launching Application**](#launching-application)
* [**How to use it**](#how-to-use-it)
    - [**Global Overview**](#global-overview)
    - [**Camera Preview**](#camera-preview)
    - [**Camera Settings**](#camera-settings)
    - [**Engine Configuration**](#engine-configuration)
        + [**BSGI**](#bsgi)
    - [**Start Acquisition**](#start-acquisition)

## Dependencies Installation

### Ubuntu

To run our application, you will need **Python, version >= 3.6**. Depending of your Ubuntu version, you will maybe need the "deadsnakes" team PPA.

```bash
sudo apt update
sudo apt install python3.6
```

Then, you will need some python packages. You can install them globally or in a virtual environment (recommanded). If you are using a virtual environment, **make sure to activate it** before doing the next commands:

```bash
pip install numpy opencv-python PySide2 serial
```

If you want to use USBCAM API (recommanded), go inside the folder Scanrig/usbcam and type:

```bash
pip install .
```

Now, you are ready for launching the application!

### Windows

To run our application, you will need **Python, version >= 3.6**.

**TODO**

## Launching Application

If you are using a virtual environment, **make sure to activate it** before doing the next command.

In a shell opened inside the root folder, type:

```bash
python3.6 src/main.py [--api]
```

The option [--api] can take two different values: **usbcam** or **opencv**. By default, the value is **usbcam**.