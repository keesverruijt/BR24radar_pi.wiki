This page, as written now, documents how I want the radar controls to behave in the 'radarwindow' branch. Once this is accomplished this may grow into the documentation or it may no longer be needed.

## General principle

The controls used to manipulate the radar should be:
* Easy to use. This implies that the actions that you make most often are done with as little work as needed.
* Easy to find (discoverable). No hidden meanings like double clicking on an icon, no right mouse click needed.
* Similar to how the chart plotter works.

For instance, on a chart plotter if you open the 'radar controls' menu from the chart overlay menu and your radar is not transmitting you get a ''Back'', ''Transmit'' and ''Off'' button only.

In the earlier version of the radar plugin there were several UI control elements which were hard to follow, and/or didn't work like the plotter:
* The radar icon could be pressed to stop/start the radar, but it would also call up the dialog and the error feedback dialog. This means it is unclear what the button does actually.
* The radar icon has three colours (red/yellow/green). What does this mean? Historically it has meant several things, I can't even remember what. This should be single in function. IMO the best indication is that red means that the radar is not on and cannot be switched on, yellow means it is available but not transmitting (standby) and green means it is transmitting (even if it is not shown in a window or overlay.)
* Choosing the guard zones could be done using right mouse clicks on the chart and selecting an extra option available only then. This was overlooked by most users, was hard to program correctly (i.e. it had bugs) and it doesn't work like the plotter.

My current thinking is that:

* There will be at most one visible radar control "menubar" with horizontal buttons visible.
* This control will auto-hide when the top level buttons are visible (i.e. the user is not manipulating the image) and no button is accessed for a while, f.i. 20 s. Autohide timeout can be controlled from the settings page.
* The control can be summoned by clicking on the radar icon in the OpenCPN icon bar.
* The control may also be summoned by clicking anywhere in the separate radar window(s).

Additionally I found that the radar-only windows which have been made dockable (can be merged with the chart display in one window) are sometimes hard to 'dock' and 'undock', especially when used with a tablet. Maybe we should have a 'layout' button that allows you to choose between three layouts:

1. No radar windows, overlay only.
1. Radar window(s), docked on right above each other or side by side depending on the layout of the OpenCPN window.
1. Radar window(s) visible, floating.

This would also be a good place to choose whether to use radar A and/or B.