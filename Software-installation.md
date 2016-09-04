# Requirements

The plugin requires the following software requirements:

* OpenCPN 4.2 or higher installed. Generally the latest production release is recommended, at the time of writing this is OpenCPN 4.4.
* Firewall disabled or with exceptions enabled for opencpn.exe.

## Multicast

The scanner and the displays communicate using a system called _multicast_. This has the advantage that the data only needs to be sent once, and is received by all displays. Uniquely, it also means that there is no issue with Ethernet addresses. _Any ethernet address is acceptable._

A disadvantage is that it can be hard to setup a firewall rule as you don't just "open" a particular port. It is probably easiest to allow opencpn.exe full access to the network.

## Installing the plugin

Download the latest production version and run the installation package. 

* Microsoft Windows: ...
* macOS: ...
* Ubuntu/Debian: ...

## Enabling the plugin

* Start OpenCPN
* Go to Options > Plugins > BR24radar_pi. Click **Enable**.
* Close the options dialog.

You now have a new icon in the toolbar. If the radar has not been detected yet it will show as:

![Radar not detected](https://raw.githubusercontent.com/canboat/BR24radar_pi/master/wiki/radar_not_detected.png)

and if the radar has been detected it will show:

![Radar standby](https://raw.githubusercontent.com/canboat/BR24radar_pi/master/wiki/radar_standby.png)

