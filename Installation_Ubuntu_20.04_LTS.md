# Installation Instructions for Ubuntu 20.04 LTS

#### Clone

```
    git clone git@github.com:vseib/point-cloud-donkey.git 
```

#### Install Dependencies

    sudo apt install cmake build-essential cmake-curses-gui libeigen3-dev libflann-dev libboost-all-dev \
         libvtk7-dev qtbase5-dev libproj-dev libopencv-dev zlib1g-dev libjsoncpp-dev libgomp1 \
         liblog4cxx-dev libpcl-dev

#### Optionally: Install VCG Library
You can find instructions for installation on the [VCG Library webpage](http://vcg.isti.cnr.it/vcglib/). To include VCG in the compilation process
* open the file `point-cloud-donkey/src/implicit_shape_model/CMakeLists.txt`
* go to line 8 and set the `USE_VCG` flag to `true`
#### Compiling
Execute the following commands to compile the framework:
``` 
    cd point-cloud-donkey && mkdir build && cd build
    cmake ../src
    make -j4
```
The binaries will be placed in the folder `point-cloud-donkey/build/bin`.
