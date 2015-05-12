Welcome to the Python4OpenNI2 wiki!

This an example for the official OpenNI2 python wrappers on WINDOWS. It displays the RGB, Depth, and the overlayed RGB-D streams and it requires the following libraries:
1.  OpenNI-Windows-x64-2.2.0.32 <Librariy & Drivers>
2.  NiTE-Windows-x64-2.0.0 <middleware>
3.  Primesense-2.2.0.30 <python bindings>
Library Summary: openNI2.2, NiTE2.0, and pythonbinings2.2.0.30

History:
* Created: 03 Sep 2014.
* Revised: 08 May 2015.

1.    Binding Installation.
    * Pip, from terminal: pip install primensense
    or 
    * Manual, download from [python wrapper](https://pypi.python.org/pypi/primesense/2.2.0.30-5)
          + On an administrator terminal (i.e., right click "run as administrator").
          + Go to where the bindings were downloaded (e.g., cd C:\downloads\primensense)
          + python setup.py install

2.    Troubleshooting [initialization](http://stackoverflow.com/questions/24287004/crash-on-nite-initialisation-in-python-program-written-using-primesense2-2-0-30)

Current Features.
    1.    Convert primensense oni -> numpy
    2.    Stream and display depth (press esc to exit)
    3.    Sync and registered depth & rgb streams

NOTE:
On device streams:  IR and RGB streams do not work together.
   1.    Depth & IR  = OK
   2.    Depth & RGB = OK
   3.    RGB & IR    = NOT OK