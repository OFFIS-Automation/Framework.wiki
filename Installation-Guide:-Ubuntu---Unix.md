# Requirements

- Ubuntu 12.10 or greater

## Needed packages

- libqt4-core/dev/gui
- qt4-dev-tools 
- build-essentials
- subversion
- qtcreator
- python3.2-dev
- python3.2-dbg

## Needed install
- OpenCV: http://www.raben.com/book/export/html/3
- libjoystick: http://libjoystick.sourceforge.net/

# Adjustments in QT Creator

- GIT_LOCATION/workgroups/workgrpQt/frontend/bin/debug/plugins zu LD_LIBRARY_PATH in Projects/Target in QTCreator (Replace GIT_Location with the path to your OFFIS Automation Framework Repository)
- Add step in Run Settings / Deployment: Make, Make install
