# Installation

## Obtaining Blender
from a command line as user to download and extract blender

```
$ cd ~/
$ mkdir Apps
$ cd Apps
$ wget https://ftp.nluug.nl/pub/graphics/blender/release/Blender2.82/blender-2.82a-linux64.tar.xz
$ tar xf blender-2.82a-linux64.tar.xz
$ cd blender-2.82a-linux64/2.82/python/bin
$ ./python3.7m -m ensurepip
$ ./pip3 install shapely
$ ./pip3 install vtk
```

## Obtaining OpenCamLib
get the latest aewallin opencamlib sources

```
$ cd ~/Apps
$ git clone https://github.com/aewallin/opencamlib.git
$ cd opencamlib
$ mkdir build
$ cd build
$ cmake -DBUILD_PY_LIB=ON -DBUILD_CXX_LIB=OFF -DUSE_PY_3=ON ..
$ make
```
at this point opencamlib is compiled

## Installing OpenCamLib in Blender

now we need to copy some files to the blender python interpreter

```
$ cd ~/Apps/opencamlib/build
$ cp src/ocl.so ~/Apps/blender-2.82a-linux64/2.82/python/lib/python3.7/site-packages
$ cd ..
$ cp src/lib/STLTools.py ~/Apps/blender-2.82a-linux64/2.82/python/lib/python3.7/site-packages
$ cp src/lib/procmemory.py ~/Apps/blender-2.82a-linux64/2.82/python/lib/python3.7/site-packages
$ cp src/lib/camvtk.py ~/Apps/blender-2.82a-linux64/2.82/python/lib/python3.7/site-packages
$ cp src/lib/pyocl.py ~/Apps/blender-2.82a-linux64/2.82/python/lib/python3.7/site-packages
```


now
https://github.com/vilemduha/blendercam/wiki/Using-Blendercam-from-github

## Tips
### OpenSuSE 15.1
I got an python error, because print was used without () in the cmake file. I changed in the file ~/Apps/opencamlib/src/pythonlib/pythonlib.cmake in line 51 and 57 the python print command:
* old line 51 and 57

```
COMMAND ${PYTHON_EXECUTABLE} -c "from distutils.sysconfig import get_python_lib; print get_python_lib(0,0,\"/usr/local\")"
..
COMMAND ${PYTHON_EXECUTABLE} -c "from distutils.sysconfig import get_python_lib; print get_python_lib(plat_specific=1,standard_lib=0,prefix=\"/usr/local\")"
```

* new

```
COMMAND ${PYTHON_EXECUTABLE} -c "from distutils.sysconfig import get_python_lib; print( get_python_lib(0,0,\"/usr/local\"))"
..
COMMAND ${PYTHON_EXECUTABLE} -c "from distutils.sysconfig import get_python_lib; print( get_python_lib(plat_specific=1,standard_lib=0,prefix=\"/usr/local\"))"
```
