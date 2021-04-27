This page provides information on how to install and use Thunder (aka WPEFramework), an embedded application framework.

# Table of Contents
 * [Build Instructions](#build-instructions)
 * [Executing Thunder](#executing-thunder)
   * [Usage String](#usage-string)
   * [Execute WPEFramework](#execute-wpeframework)
   * [Stopping Thunder](#stopping-thunder)
 * [Testing Thunder](#testing-thunder)
   * [List Plugins](#list-plugins)
 * [Configuration](#configuration)

# Build Instructions

Instructions for building Thunder may be found in the **README.md** file for the [Github project](https://github.com/WizzerWorks/Thunder).

The result of the build is an application, or runtime engine, that is used to register plugins and manage RPC communication across the plugin interfaces. The application is called **WPEFramework** and can be found in the _**"${THUNDER_INSTALL_DIR}/bin"**_ directory.

# Executing Thunder

## Usage String

The usage string for the WPEFramework application is:

~~~~
Usage: WPEFramework [-c <config file>] -b
            -c <config file> Define the configuration file to use.
            -b Run WPEFramework in the background.
~~~~

## Execute WPEFramework

Running _WPEFramework_ will activate the internal Controller plugin used for general plugin registration and lifecycle management.

~~~~
$ sudo ${THUNDER_INSTALL_DIR}/bin/WPEFramework -c ${THUNDER_INSTALL_DIR}/../etc/WPEFramework/config.json
~~~~

Note: You may need to set the **LD_LIBRARY_PATH** environment variable in order for WPEFramework to find the shared libraries.

~~~~
sudo LD_LIBRARY_PATH=${THUNDER_INSTALL_DIR}/lib ${THUNDER_INSTALL_DIR}/bin/WPEFramework -c ${THUNDER_INSTALL_DIR}/../etc/WPEFramework/config.json
~~~~

Note: You will need to specify the configuration script (i.e. **-c** option) since our "make install" instructions installed the software in the ${THUNDER_INSTALL_DIR} directory. Due to an issue with the installation commands, the **config.json** file is installed in _${THUNDER_INSTALL_DIR}/**../etc**/WPEFramework/config.json_.

You should see something like the following text in a console window:

~~~~
[Singleton.h:96](SingletonType)<23525><1>: Singleton constructing TraceUnit
[Singleton.h:96](SingletonType)<23525><1>: Singleton constructing TimerType<WPEFramework::RPC::ProcessShutdown>
[        667 us] Binder: [127.0.0.1:80]
[TraceUnit.cpp:54](TraceBuffer)<23525><1>: Opened a file to stash my traces at: /tmp/tracebuffer [8056] and doorbell: /tmp/tracebuffer.doorbell
[       1036 us] WPEFramework
[       1056 us] Starting time: Tue, 27 Apr 2021 19:24:31 GMT
[       1059 us] Process Id:    23525
[Singleton.h:96](SingletonType)<23525><1>: Singleton constructing ResourceMonitor
[NetworkInfo.cpp:956](RequestUpdate)<23525><1>: NetworkInfo: Requesting interface information update via Netlink...
[Singleton.h:96](SingletonType)<23525><1>: Singleton constructing IPNetworks
[       1640 us] SystemId:      WPElN6Ae6R7
[       1644 us] Tree ref:      engineering_build_for_debug_purpose_only
[       1645 us] Build ref:     engineering_build_for_debug_purpose_only
[       1657 us] Version:       1.0.
[       1659 us] Traces:        /media/workarea/msm/Projects/thunder/install/../etc/WPEFramework/config.json
[       1662 us] Forcing the network to IPv4 only.
[NetworkInfo.cpp:589](Read)<23525><1>: IPAddressModify: Request failed with code -17
[       1731 us] Interface [lo], fully functional
[Library.cpp:53](Library)<23525><1>: Loaded library: /media/workarea/msm/Projects/thunder/install/lib/wpeframework/proxystubs/libWPEFrameworkProxyStubs.so
[SocketPort.cpp:642](ConstructSocket)<23525><1>: Found out domain path already exists, deleting: /tmp/communicator
[VirtualInput.cpp:732](IPCUserInput)<23525><1>: Constructing IPCUserInput for /tmp/keyhandler on /tmp/keyhandler
[VirtualInput.h:876](Initialize)<23525><1>: Creating a IPC Channel for key communication. 0
[VirtualInput.h:887](Initialize)<23525><1>: Opening VirtualInput /tmp/keyhandler|0766
[SocketPort.cpp:642](ConstructSocket)<23525><1>: Found out domain path already exists, deleting: /tmp/keyhandler
[       3553 us] WPEFramework actively listening.
[Controller.cpp:53](SubSystems)<23525><1>: Setting the default SubSystem: 0
[       3682 us] EVENT: Platform
[Controller.cpp:53](SubSystems)<23525><1>: Setting the default SubSystem: 1
[       3708 us] EVENT: Security
[Controller.cpp:53](SubSystems)<23525><1>: Setting the default SubSystem: 2
[       3719 us] EVENT: Network
[       3729 us] Accessor: http://127.0.0.1/Service
[       3735 us] Interface IP: 127.0.0.1
[Controller.cpp:53](SubSystems)<23525><1>: Setting the default SubSystem: 3
[      21254 us] EVENT: Identifier: WPElN6Ae6R7
[      21275 us] EVENT: Architecture: x86_64
[      21280 us] EVENT: Chipset:  Intel(R) Core(TM) i7-4770 CPU @ 3.40GHz
[      21283 us] EVENT: FirmwareVersion: 4.15.0-140-generic
[Controller.cpp:53](SubSystems)<23525><1>: Setting the default SubSystem: 4
[      21337 us] EVENT: Graphics
[Controller.cpp:53](SubSystems)<23525><1>: Setting the default SubSystem: 5
[      21363 us] EVENT: Internet [127.0.0.1]
[Controller.cpp:53](SubSystems)<23525><1>: Setting the default SubSystem: 6
[      21379 us] EVENT: TimeZone: , Country: , Region: , City: 
[Controller.cpp:53](SubSystems)<23525><1>: Setting the default SubSystem: 7
[      21402 us] EVENT: Time: Tue, 27 Apr 2021 19:24:31 GMT
[Controller.cpp:53](SubSystems)<23525><1>: Setting the default SubSystem: 8
[      21427 us] EVENT: Provisioning
[Controller.cpp:53](SubSystems)<23525><1>: Setting the default SubSystem: 9
[      21451 us] EVENT: Decryption
[Controller.cpp:53](SubSystems)<23525><1>: Setting the default SubSystem: 10
[      21482 us] EVENT: WebSource
[Controller.cpp:53](SubSystems)<23525><1>: Setting the default SubSystem: 11
[      21504 us] EVENT: Streaming
[Controller.cpp:53](SubSystems)<23525><1>: Setting the default SubSystem: 12
[      21524 us] EVENT: Bluetooth
[      21549 us] Activated plugin [Controller]:[Controller]
[      21689 us] Activating plugin [Controller]:[Controller]
[Controller.cpp:518](SubSystems)<23525><1>: Sending out a SubSystem change notification. {"subsystems":{"Platform":true,"Security":true,"Network":true,"Identifier":true,"Graphics":true,"Internet":true,"Location":true,"Time":true,"Provisioning":true,"Decryption":true,"WebSource":true,"Streaming":true,"Bluetooth":true}}
~~~~

## Stopping Thunder

To stop the _WPEFramework_ application, you will need to kill the process (i.e. kill -9 \<pid\>).

# Testing Thunder

To test the WPEFramework application, you can send a RESTful API GET request to it using Postman.

## List Plugins

Use the following request to list the registered plugins:

~~~~
http://<Accessor>/Service/Controller/Plugins
~~~~

where **Accessor** is the IP address and port printed out in the console window when starting-up WPEFramework (see above). For example:

http://192.168.114.52:80/Service/Controller/Plugins

### Reply

This GET request should reply with the list of plugins that have been registered with the WPEFramework.  For example:

~~~~
{
  "plugins": [
      {
          "callsign": "Controller",
          "classname": "Controller",
          "state": "activated",
          "processedrequests": 1,
          "processedobjects": 0,
          "observers": 0
      }
  ]
}
~~~~~

# Configuration

By default, the WPEFramework application is expecting to find the _**/etc/WPEFramework/config**_ configuration file. Otherwise, you can pass in a file using the "_-c <config file>_" option.

# Installation

To install WPEFramewok on Ubuntu 18.04 LTS, do the following:

~~~~~
sudo make install
~~~~~

The shared libraries will be installed in _**/usr/local/lib**_ and the executable will be installed in _**/usr/local/bin**_ by default.