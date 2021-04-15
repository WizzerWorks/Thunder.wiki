This page provides information on how to install and use Thunder (aka WPEFramework), an embedded application framework.

# Table of Contents
 * [Build Instructions](#build-instructions)
 * [Executing Thunder](#executing-thunder)
   * [Stopping Thunder](#stopping-thunder)

# Build Instructions

Instructions for building Thunder may be found in the **README.md** file for the [Github project](https://github.com/WizzerWorks/Thunder).

The result of the build is an application, or runtime engine, that is used to register plugins and manage RPC communication across the plugin interfaces. The application is called **WPEFramework** and can be found in the _**"${THUNDER_INSTALL_DIR}/bin"**_ directory.

# Executing Thunder

Running _WPEFramework_ will activate the internal Controller plugin used for general plugin registration and lifecycle management.

~~~~
$ sudo ${THUNDER_INSTALL_DIR}/bin/WPEFramework -c ${THUNDER_INSTALL_DIR}/../etc/WPEFramework/config.json
~~~~

Note: You may need to set the **LD_LIBRARY_PATH** environment variable in order for WPEFramework to find the shared libraries.

~~~~
export LD_LIBRARY_PATH=${THUNDER_INSTALL_DIR}/lib
~~~~

Note: You will need to specify the configuration script (i.e. **-c** option) since our "make install" instructions installed the software in the ${THUNDER_INSTALL_DIR} directory. Due to an issue with the installation commands, the **config.json** file is installed in _**${THUNDER_INSTALL_DIR}/**../etc**/WPEFramework/config.json**_.

You should see something like the following text in a console window:

~~~~
[        753 us] WPEFramework
[        785 us] Starting time: Fri, 09 Aug 2019 19:45:56 GMT
[        796 us] Process Id:    12409
[        812 us] SystemId:      WPElN6Ae6R7
[        820 us] Tree ref:      engineering_build_for_debug_purpose_only
[        827 us] Build ref:     engineering_build_for_debug_purpose_only
[        835 us] Version:      
[       1351 us] Interface [lo], fully functional
[       1370 us] Forcing the network to IPv4 only.
[       1577 us] Accessor: http://192.168.114.52:80
[       1590 us] Interface IP: 0.0.0.0
[       2748 us] WPEFramework actively listening.
[       2959 us] EVENT: Platform
[       2982 us] EVENT: Security
[       2993 us] EVENT: Network
[       3004 us] EVENT: Identifier: WPElN6Ae6R7
[       3013 us] EVENT: Graphics
[       3021 us] EVENT: Internet [127.0.0.1]
[       3033 us] EVENT: TimeZone: , Country: , Region: , City:
[       3048 us] EVENT: Time: Fri, 09 Aug 2019 19:45:56 GMT
[       3054 us] EVENT: Provisioning
[       3062 us] EVENT: Decryption
[       3069 us] EVENT: WebSource
[       3077 us] EVENT: Streaming
[       3111 us] Activated plugin [Controller]:[Controller]
~~~~

## Stopping Thunder

To stop the _WPEFramework_ application, you will need to kill the process (i.e. kill -0 <pid>).
