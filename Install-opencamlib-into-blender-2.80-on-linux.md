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

now
https://github.com/vilemduha/blendercam/wiki/Using-Blendercam-from-github

## Obtaining OpenCamLib
get the latset aewallin opencamlib sources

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
$ cp STLTools.py ~/Apps/blender-2.82a-linux64/2.82/python/lib/python3.7/site-packages
$ cp procmemory.py ~/Apps/blender-2.82a-linux64/2.82/python/lib/python3.7/site-packages
$ cp camvtk.py ~/Apps/blender-2.82a-linux64/2.82/python/lib/python3.7/site-packages
$ cp pyocl.py ~/Apps/blender-2.82a-linux64/2.82/python/lib/python3.7/site-packages
```

