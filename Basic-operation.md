# The toolbar button

The toolbar button shows the state of the radar:

<img src="https://raw.githubusercontent.com/canboat/BR24radar_pi/master/wiki/radar_not_detected.png" width="64" alt="Radar not detected"> = Radar not detected
<img src="https://raw.githubusercontent.com/canboat/BR24radar_pi/master/wiki/radar_standby.png" width="64" alt="Radar standby"> = Radar standby
<img src="https://raw.githubusercontent.com/canboat/BR24radar_pi/master/wiki/radar_transmit.png" width="64" alt="Radar transmit"> = Radar transmitting
<img src="https://raw.githubusercontent.com/canboat/BR24radar_pi/master/wiki/radar_hidden.png" width="64" alt="Radar hidden"> = Radar windows hidden

The action taken when clicking the icon depends on the current state:

* When the radar is not hidden and radar overlay is enabled but the control menu is not shown it shows the control menu.
* Otherwise it toggles the radar windows and overlay off (hidden) or on (shown).

Hiding all radar windows and overlay is useful if you are sailing into a highly complex situation where you want full view of the chart display and not have the distraction of radar windows and paints over your charts. The radar keeps its current settings (it keeps transmitting if this was on) until you un-hide (show) it again.

# The context menu

There are also two entries in the control menu for the radar plugin. The context menu is usually accessed by clicking the right mouse button on the chart window.

These are:

* Hide/show radar windows.
* Show control menu(s). Shows the menus of all visible radars and overlay.




