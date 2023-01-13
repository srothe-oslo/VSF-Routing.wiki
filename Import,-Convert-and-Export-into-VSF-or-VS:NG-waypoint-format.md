VSF and VS:NG use a proprietory waypoint format, which is also very different between the two simulators. vsfroute provides a conversion for both Sims. This page describes the functionality of vfsroute.

## Start of vsfroute
vsfroute is a Python3 script which needs a Python3 installation (available at [Python3.org](https://www.python3.org)). In order to start the script just doubleclick it and vsfroute will open in it's own window. You may need to make the script executable first.

![vsfroute Start-Screen](https://github.com/srothe-oslo/VSF-Routing/blob/main/Manual_Images/vfsroute_startscreen.JPG)<br/>
_The vsfroute start-screen_


## Import of the .KML file
After a route was exported in KML format from either OpenCPN or OpenSeaMap, the waypoint list can be loaded into vsfroute. Use "File-->Open KML File..." in the menubar, in order to open a standard file dialog.

![Standard dialog to open a KML file in vsfroute](https://github.com/srothe-oslo/VSF-Routing/blob/main/Manual_Images/vfsroute_openKMLfile.JPG)<br/>
_Standard dialog to open (import) a KML file._

## Konverting the format between VS:NG and VSF
After import, the imported KML is immediately converted to VS:NG waypoint list format and displayed in the main window. 

![After Import: The waypoint list, formatted for VS:NG](https://github.com/srothe-oslo/VSF-Routing/blob/main/Manual_Images/VSF_Routing.JPG)<br/>
_After Import: The waypoint list, formatted for VS:NG_

Using the buttons at the bottom of the window or commands in the _**Convert**_ menu, the displayed format can be toggled between VSF and VS:NG. Lines beginning with "//" represent comments. They contain information about the format of the waypoint list and the used KML file, including the path to it. The information in the comment lines can be edited using standard notepad commands and shortcut. The edit lines can be deleted or extra lines can be included. All edits are removed when converting to another format again, so a copy to clipboard before and paste after a conversion is recommended.

When the desired format of the waypoint list is achieved, it can be saved using the "Save Waypoints..." button at the bottom of the screen, or the command in the File menu. However, the waypoints (with or without the comments) can all the well be copied from the window and pasted into the desired situation file in VS:NG or VSF. The next time the respective situation file is loaded into VS:NG / VSF, the waypoints will appear in the GPS and the map, and the route can be travelled on autopilot.

To quit the program, use the "Exit button at the bottom of the window, or the Quit command in the File menu.
