# Compilation and Installation Instructions
* Build OpenNI2 installer for PandaBoard ES 
* Install OpenNI2 and Primensense Python Bindings on PandaBoard ES running Ubuntu 12.04.

## Dependencies:

`sudo apt-get install gcc-multilib libusb-1.0.0-dev git-core build-essential`

`sudo apt-get install doxygen graphviz default-jdk freeglut3-dev`


### Python Environment

`sudo apt-get -y install python-dev python-numpy `

`sudo apt-get -y install python-scipy python-setuptools`

`sudo apt-get -y install ipython python-pip`

`sudo apt-get -y install libboost-python-dev`

## Compile and Install OpenNI2
Open a terminal (ctrl+alt+t). 

NOTE: root or ~ are used to represent home/yourname/

`mkdir Install/kinect`

`cd Install/kinect`

### Clone from occipital github

`git clone https://github.com/occipital/OpenNI2`

`cd OpenNI2`

### Compile
Remove the floating point operation flag

`gedit ThirdParty/PSCommon/BuildSystem/Platform.ARM`

Remove/delete "-mfloat-abi=softfp" (save & close)

`PLATFORM=Arm make # This steps took about 20 minutes`

### Create ARM installer
`cd Packing/`

`python ReleaseVersion.py Arm`

If no errors, the compressed installer will be created in "Final" folder (i.e., OpenNI-Linux-Arm-2.2.tar.bz2).

`cd Final && cp OpenNI-Linux-Arm-2.2.tar.bz2 ~/Install/kinect`

Extract the contents to OpenNI-Linux-Arm-2.2 and rename the folder (helps with multiple installations/versions)

`mv ~/Install/kinect/OpenNI-Linux-Arm-2.2 ~/Install/kinect/OpenNI2-Arm`

`cd ~/Install/kinect/OpenNI2-Arm`

### Install

`sudo ./install.sh`

## Install Python bindings "primesense 2.2.0.30-5" (Two options)
* Option 1. via pip -- not preferred

`pip install primensense`

* Option 2. Manual Installation -- preferred

Download from: https://pypi.python.org/pypi/primesense/primesense-2.2.0.30-5.tar.gz and save in system Downloads

Copy the download to known location

`cd ~/Downloads && mv primesense-2.2.0.30-5.tar.gz ~/Install/kinect`

Extract

`tar -xvzf primesense-2.2.0.30-5.tar.gz`

`cd primesense-2.2.0.30-5`

`sudo python setup.py install`

### Direct the system to the location of libOpenNI2.so (Two methods)
* Method 1. Create a symbolic link to OpenNI2/Redist/OpenNI2.so or copy the library to /usr/local/lib/

`sudo cp root/Install/kinect/OpenNI2-Arm/libOpenNI2.so /usr/local/lib # repeat for libNiTE2.so if available`

`sudo ldconfig`

* Method 2. For mulitple OpenNI installations. Direct the code to library location using:

`openni2.initialize(root+"/Install/kinect/OpenNI2-Arm/Redist/")`

## Test
Test the bindings using the the openni2 methods initialize and is_initialize
### Verify installation
`python`

`from primesense import openni2`

`openni2.initialize(root+"/Install/kinect/OpenNI2-Arm/Redist/")`

`if (openni2.is_initialized()):`

<tab>`print "OpenNI2 initialized"`

`else:`

<tab>`raise ValueError("OpenNI2 failed to initialize!!")`