# Use apt-get to Create a C Device Client Library Project on Ubuntu

This document describes how to create a program that uses the *azure-iot-sdk-c-dev* package on Ubuntu versions 15.04  and 15.10. The package contains the binaries you need to build an IoT Hub client application using C. The document describes how to install the package using **apt-get** and then build an application using **CMake**.

Before you start, make sure you have **CMake**, **g++**, and **gcc** installed on your development machine:

```Shell
sudo apt-get install cmake build-essential
```

## Update and install the azure-iot-sdk-c-dev package on your machine

Complete the following steps to install the AzureIoT binaries on your development machine:

1. Add the AzureIoT repository to the machine:

    ```Shell
    sudo apt-get install -y software-properties-common
    sudo add-apt-repository ppa:aziotsdklinux/ppa-azureiot
    sudo apt-get update
    ```

2. Install the azure-iot-sdk-c-dev package

    ```Shell
    sudo apt-get install -y azure-iot-sdk-c-dev
    ```