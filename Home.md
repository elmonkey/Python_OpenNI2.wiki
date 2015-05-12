Welcome to the Python4OpenNI2 wiki!

This an example for the official OpenNI2 python wrappers displays the RGB, Depth, and the overlayed RGB-D streams. It requires the following libraries:
1. OpenNI-Windows-x64-2.2.0.32 <Librariy & Drivers>
2. NiTE-Windows-x64-2.0.0 <middleware>
3. primesense-2.2.0.30 <python bindings>
Library Summary: openNI2.2, NiTE2.0, and pythonbinings2.2.0.30

Created: 03 Sep 2014
Revised: 08 May 2015

1. Binding Installation
    a) direct 
       on terminal 
        pip install primensense
    or
    b) download from https://pypi.python.org/pypi/primesense/2.2.0.30-5
       on a terminal cd to location where it was downloaded
        cd C:\downloads\primensense
        python setup.py install
    
2. Troubleshooting
    http://stackoverflow.com/questions/19962339/creating-a-usertracker-crashes-in-nite2-python-bindings
    http://stackoverflow.com/questions/24287004/crash-on-nite-initialisation-in-python-program-written-using-primesense2-2-0-30

Current Features:
1. Convert primensense oni -> numpy
2. Stream and display depth
    press esc to exit
3. Sync and registered depth & rgb streams

NOTE: 
1. On device streams:  IR and RGB streams do not work together
   Depth & IR  = OK
   Depth & RGB = OK
   RGB & IR    = NOT OK