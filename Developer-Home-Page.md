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
[Singleton.h:96](SingletonType)<28764><1>: Singleton constructing TraceUnit
[Singleton.h:96](SingletonType)<28764><1>: Singleton constructing TimerType<WPEFramework::RPC::ProcessShutdown>
[       1652 us] Binder: [127.0.0.1:80]
[TraceUnit.cpp:54](TraceBuffer)<28764><1>: Opened a file to stash my traces at: /tmp/tracebuffer [8056] and doorbell: /tmp/tracebuffer.doorbell
[       2489 us] WPEFramework
[       2530 us] Starting time: Thu, 15 Apr 2021 22:46:09 GMT
[       2540 us] Process Id:    28764
[Singleton.h:96](SingletonType)<28764><1>: Singleton constructing ResourceMonitor
[NetworkInfo.cpp:956](RequestUpdate)<28764><1>: NetworkInfo: Requesting interface information update via Netlink...
[Singleton.h:96](SingletonType)<28764><1>: Singleton constructing IPNetworks
[       4108 us] SystemId:      WPElN6Ae6R7
[       4127 us] Tree ref:      engineering_build_for_debug_purpose_only
[       4135 us] Build ref:     engineering_build_for_debug_purpose_only
[       4143 us] Version:       1.0.
[       4152 us] Traces:        /media/workarea/msm/Projects/thunder/install/../etc/WPEFramework/config.json
[       4165 us] Forcing the network to IPv4 only.
[NetworkInfo.cpp:589](Read)<28764><1>: IPAddressModify: Request failed with code -1
[       4405 us] Interface [lo], fully functional
[Library.cpp:53](Library)<28764><1>: Loaded library: /media/workarea/msm/Projects/thunder/install/lib/wpeframework/proxystubs/libWPEFrameworkProxyStubs.so
[VirtualInput.cpp:732](IPCUserInput)<28764><1>: Constructing IPCUserInput for /tmp/keyhandler on /tmp/keyhandler
[VirtualInput.h:876](Initialize)<28764><1>: Creating a IPC Channel for key communication. 0
[VirtualInput.h:887](Initialize)<28764><1>: Opening VirtualInput /tmp/keyhandler|0766
[       7743 us] WPEFramework actively listening.
[Controller.cpp:53](SubSystems)<28764><1>: Setting the default SubSystem: 0
[       8079 us] EVENT: Platform
[Controller.cpp:53](SubSystems)<28764><1>: Setting the default SubSystem: 1
[       8150 us] EVENT: Security
[Controller.cpp:53](SubSystems)<28764><1>: Setting the default SubSystem: 2
[       8171 us] EVENT: Network
[       8189 us] Accessor: http://127.0.0.1/Service
[       8204 us] Interface IP: 127.0.0.1
[Controller.cpp:53](SubSystems)<28764><1>: Setting the default SubSystem: 3
[      28561 us] EVENT: Identifier: WPElN6Ae6R7
[      28575 us] EVENT: Architecture: x86_64
[      28579 us] EVENT: Chipset:  Intel(R) Core(TM) i7-4770 CPU @ 3.40GHz
[      28582 us] EVENT: FirmwareVersion: 4.15.0-140-generic
[Controller.cpp:53](SubSystems)<28764><1>: Setting the default SubSystem: 4
[      28641 us] EVENT: Graphics
[Controller.cpp:53](SubSystems)<28764><1>: Setting the default SubSystem: 5
[      28656 us] EVENT: Internet [127.0.0.1]
[Controller.cpp:53](SubSystems)<28764><1>: Setting the default SubSystem: 6
[      28668 us] EVENT: TimeZone: , Country: , Region: , City: 
[Controller.cpp:53](SubSystems)<28764><1>: Setting the default SubSystem: 7
[      28710 us] EVENT: Time: Thu, 15 Apr 2021 22:46:09 GMT
[Controller.cpp:53](SubSystems)<28764><1>: Setting the default SubSystem: 8
[      28727 us] EVENT: Provisioning
[Controller.cpp:53](SubSystems)<28764><1>: Setting the default SubSystem: 9
[      28740 us] EVENT: Decryption
[Controller.cpp:53](SubSystems)<28764><1>: Setting the default SubSystem: 10
[      28772 us] EVENT: WebSource
[Controller.cpp:53](SubSystems)<28764><1>: Setting the default SubSystem: 11
[      28784 us] EVENT: Streaming
[Controller.cpp:53](SubSystems)<28764><1>: Setting the default SubSystem: 12
[      28814 us] EVENT: Bluetooth
[      28858 us] Activated plugin [Controller]:[Controller]
[SocketPort.cpp:747](ConstructSocket)<28764><1>: Error binding socket to port 80. BIND. Error 13: Permission denied
[      29023 us] Activating plugin [Controller]:[Controller]
[Controller.cpp:518](SubSystems)<28764><1>: Sending out a SubSystem change notification. {"subsystems":{"Platform":true,"Security":true,"Network":true,"Identifier":true,"Graphics":true,"Internet":true,"Location":true,"Time":true,"Provisioning":true,"Decryption":true,"WebSource":true,"Streaming":true,"Bluetooth":true}}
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