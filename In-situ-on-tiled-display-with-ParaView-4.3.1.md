Test setup with pvserver:
* Tiled display machine launching `pvserver`
* Client launching `paraview` (main brain) : hostname 
* Cluster running In-situ simulation

Tiled-display setup:
* Enable tiled-display, e.g. for Ubuntu 10.04:
  * System -> Preferences -> Monitors: Untick `Same image in all monitors`
* Install ParaView 4.3.1
* Launch `pvserver` with the following options:
  * --tile-dimensions-x=<nb_displays_in_x>
  * --tile-dimensions-y=<nb_displays_in_y>
  * (optional) Specify the X server with -display <host:X.Y>

Client:
* FIRST and IMPORTANT: Check that you can access to the machine hosting the pvserver(s) 
* Launch ParaView 4.3.1
* Connect to the tiled-display `pvserver`
* Enable Catalyst (via Connect and Pause Simulation in Catalyst Menu)

Cluster:
* Launch simulation with the following options:
  * --exporter.format vtk
  * --exporter.vtk.insitu.enable 1
  * --exporter.vtk.insitu.hostname <tile_display_pc>

Cluster