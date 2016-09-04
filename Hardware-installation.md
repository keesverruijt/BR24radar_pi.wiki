The Navico radars are very easy to use with OpenCPN. All you need is a wired Ethernet connection.

You can add as many computers as desired, the system will allow operation from all connected MFDs (plotters) and computers.

## RI10/11

In all installation packages (except Lowrance 3G USA) the scanner also ships with a small black box -- either a RI10 with NMEA 2000 input or a RI11 with NMEA 0183. It uses the data from the heading sensor on the NMEA network to add this to the radar data. 

* The Navico plotters require heading input to the RI-10/11 for MARPA operation.
* The plugin uses this heading as the "best" source of heading for radar overlay.

This box also helps isolating the system electrically, and will improve protection of the computer from damage in case of electrical storms (lightning.)

## Shared setup with a Navico MFD

If you already have a Navico MFD installed the installation consists of:

* Installing an Ethernet switch, or a WiFi router with a built in Ethernet switch. You need a wired port for each device -- the radar, the MFD(s) and the computer running OpenCPN.
* Connect all devices to the switch.

In all cases you will need at least one RJ45 to Navico radar connector cable. The cheapest solution is to cut Navico Ethernet cables with two yellow connectors at both ends, and crimp a RJ45 connector onto both halves.

Follow the instructions here to fabricate these: <http://yachtelectronics.blogspot.nl/2010/05/lowrance-yellow-ethernet-cabling.html>.

So for the most common case where you have a single MFD connected to a radar scanner:
* Cut the ethernet cable between MFD and scanner.
* Crimp on two RJ45 connectors.
* Insert these into a switch.
* Connect the computer to the switch as well.

## Installation with only a scanner.

If your scanner came with a RI10:
* Cut the supplied Navico ethernet cable in half.
* Crimp on a RJ45 connector.
* Insert the RJ45 connector into the computer's Ethernet port or a standard Ethernet switch and the other side into the RI10. Install the scanner as detailed in the Navico installation instructions.

If you bought a USA Lowrance 3G scanner:

* Insert the RJ45 connector from the radar scanner into a standard 100 Mbit switch. 

_or_

* Cut the supplied Navico conversion cable that has a RJ45 female connector and a yellow Navico connector in half, and replace the yellow connector with a RJ45 connector.

We recommend always using a 100 Mbit switch in this setup to provide some electrical isolation between the scanner and the computer. We don't know whether the connection between the radar and the RI10 uses the four other wires for some non-Ethernet purposes, so some damage may occur if you insert the radar cable directly into your computer.


