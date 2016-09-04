The Navico radars are very easy to use with OpenCPN. All you need is a wired Ethernet connection.

# RI10/11

In all installation packages (except Lowrance 3G USA) the scanner also ships with a small black box -- either a RI10 with NMEA 2000 input or a RI11 with NMEA 0183. It uses the data from the heading sensor on the NMEA network to add this to the radar data. 

* The Navico plotters require heading input to the RI-10/11 for MARPA operation.
* The plugin uses this heading as the "best" source of heading for radar overlay.

This box also helps isolating the system electrically, and will improve protection of the computer from damage in case of electrical storms (lightning.)

# Shared setup with a Navico MFD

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

# Fresh install with only a scanner.

If your scanner came with a RI10:
* Cut the supplied Navico ethernet cable in half.
* Crimp on a RJ45 connector.
* Insert the RJ45 connector into the computer's Ethernet port.

You can use a switch if you want to use the scanner on multiple computers.

