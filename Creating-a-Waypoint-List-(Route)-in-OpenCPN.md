## VSF/VS:NG and OpenCPN
With ever more sceneries for VSF (Virtual Sailor) and VS:NG (Virtual Sailor:New Generation) providing spot-on and complete navigational devices, like Buouys, lighthouses and more, navigation and route-planning with real-world navigational charts becomes increasingly possible.
OpenCPN is a OpenSource navigational chart plotter. The software comes with a set of free raster charts of popular seafaring areas, eg. North Sea, Baltic Sea, parts of the Atlantic Ocean, etc. More detailed vector charts can be purchased for individual national waters. OpenCPN allows to import a NMEA string as stream. Since VS:NG (and also VSF, on request to the developer) provides such a NMEA stream, OpenCPN is a perfect companion for those in the VSF/VS:NG community who want to use the simulator "as real as it gets". This is even more true, since OpenCPN even allows to import live real-world AIS-data (e.g. available from the Android app ["BoatBeacon"](https://play.google.com/store/apps/details?id=com.electricpocket.boatbeacon&hl=en_US&gl=US), which suddenly places the vessel, steered in VSF or VS:NG, amidst the real-world live marine traffic.
## Create and export a Route in OpenCPN
OpenCPN provides a route-creation tool through it's left side-bar. A new route is created by simply "clicking together" the waypoints on the navigational chart screen. Once a route is finished, it can be right-clicked, which provides a context menu. From this menu, the settings dialog for the route is available.
![Naming the Route in OpenCPN](https://github.com/srothe-oslo/VSF-Routing/blob/main/Manual_Images/OPenCPN_Route_naming.JPG)<br/>
_Naming the route in OpenCPN must always contain the keyword **OpenCPN**._

The name of the route must always contain **"OpenCPN"**, since this string will be used by vsfrouter in order to generate the correct translation into VSF/VS:NG format. If you do not assign a name to the route, the "Name" field in the settings dialog will be empty and "OpenCPN Route" will be the (valid) default name. If you decide to assign a custom name (e.g. enter something into the name field, it is up to you to ensure it contains the keyword "OpenCPN".

**Examples:**
* "OpenCPN Route" --> **Valid** this is the default for unnamed routes.
* "OpenCPN Route Rostock--Helsinki" --> **Valid**
* "Rostock--Helsinki from OpenCPN" --> **Valid**
* "Open CPN Route" --> **NOT Valid!** (space in Keyword pattern)
* "Opencpn Rostock--Helsinki" --> **NOT Valid!** (smallcaps for "CPN" in Keyword pattern)

Once the name for the new route has been set, it needs to be exported. This is accomplished through a right-click on the route, by using the "Copy to KML" command. Choose **KML Standard** as export format when the dialog pops up. 

Make sure your route consists of a **maximum of 64 waypoints**. This is the maximum, VSF and VS:NG can digest.

![Exporting the Route from OpenCPN](https://github.com/srothe-oslo/VSF-Routing/blob/main/Manual_Images/OpenCPN-Export.JPG)<br/>
_Exporting the route from OpenCPN_

Use KML Standard as export format, since it is the only one supported by vsfroute. This copies the entire waypoint list in KML format into the clipboard. 

## Create the .KML file in a texteditor
Paste the content of the clipboard into a texteditor (e.g. Notepad) of your choice and save as .KML file. This file is ready to be imported into vsfroute. It is ok to rename the file to something meaningful.


![Create a .KML file in a text editor](https://github.com/srothe-oslo/VSF-Routing/blob/main/Manual_Images/Textpad_KML.JPG)<br/>
_Create a .KML file in a text editor of choice._