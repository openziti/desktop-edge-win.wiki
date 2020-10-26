This page is useful for troubleshooting the various phases of using the Ziti Desktop Edge for Windows.

# Installation:

In general the installation of the Ziti Desktop Edge for Windows goes smoothly. The only time when the installation will fail is when the service that provides the actual connectivity to a Ziti Network fails to start.  Troubleshooting this is as easy as going into the log folder and looking at the ziti-tunnel.log. This log should indicate what the actual issue is.

* As of Oct-26-2020 there currently is one known issue affecting the installation: [#138](https://github.com/openziti/desktop-edge-win/issues/138). If something is already listening on 127.0.0.1:53 or ::1:53 the installation will fail. This bug is slated to be fixed very soon but until then turn off whatever is listening on these ports.
* A bad download. At least one instance of a 'bad download' has affected the installation process. This was solved by re-downloading the install package.

# Service Startup:

If the service fails during startup the Ziti Network will not be available and the UI will display a message indicating: "Service Not Started". To diagnose this issue you must review two logs: ziti-tunnel.log and cziti.log. These logs will contain the reason the service did not start properly.

* As of Oct-26-2020 there is one known issue that will prevent the service from starting: [#138](https://github.com/openziti/desktop-edge-win/issues/138). If something is already listening on 127.0.0.1:53 or ::1:53 the installation will fail.

# Usage:

During usage if a service is not accessible it's most often (but not always) because of network configuration as opposed to a bug in the client. Here's a list of common troubleshooting scenarios


# Log Files:

The logs can all be collected using the UI by going to Main Menu -> Feedback. You'll get the latest logs attached to an email ready to be sent off for support. Sometimes more logs might be required. These logs can be collected by running the `collect-logs.ps1` script located in the installation folder of the Ziti Desktop Edge for Windows.

The log files from the service require administrator privilege to access and are located at: `%windir%\system32\config\systemprofile\AppData\Roaming\NetFoundry`

# Known Issues:

* [#138](https://github.com/openziti/desktop-edge-win/issues/138)
