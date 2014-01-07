# Requirements
- Ubuntu 12.10 up to 13.04 (because of ROS Debian Package)

## Needed packages
- libqt4-core/dev/gui
- qt4-dev-tools 
- build-essential
- git
- qtcreator
- python3.3-dev
- python3.3-dbg

## Needed packages
- OpenCV: http://www.raben.com/book/export/html/3 
- ROS (hydro): http://wiki.ros.org/hydro/Installation/Ubuntu
 * We recommend the Installation via the Debian package
 * The Debian Package of ROS currently supports Ubuntu up to 13.04  
 * Nevertheless you can build ROS for newer Versions of Ubuntu (http://wiki.ros.org/hydro/Installation/Source). Attention: This requires a lot of UNIX skills.

# Adjustments in QT Creator
- Add _GIT_LOCATION/bin/debug/plugins_ zu _LD_LIBRARY_PATH_ in _Projects/Target/Desktop/Run_ in QTCreator (Replace _GIT_Location_ with the path to your OFFIS Automation Framework Repository)
- Add _/opt/ros/hydro/lib_ zu _LD_LIBRARY_PATH_ in _Projects/Target/Desktop/Run_ in QTCreator (Replace 
- Add step in Run Settings / Deployment: Make, Make install

# ROS-Integration
- To use the ROS image filters the _roscore_ needs to run.
- You have to run _export ROS_MASTER_URI=http://localhost:11311_ before starting the OFFIS Automation Framework