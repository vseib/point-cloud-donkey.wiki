# Installation Instructions for Ubuntu 18.04 LTS

Note: You need to have OpenCV 3.2 or higher installed to be able to use this code with Ubuntu 18. If you have different versions installed, make sure that `cmake` finds the OpenCV version 3.2 (I recommend using `ccmake` to configure paths).

#### Clone

```
    git clone git@github.com:vseib/point-cloud-donkey.git 
```

#### Install Dependencies

    sudo apt install cmake build-essential cmake-curses-gui libeigen3-dev libflann-dev libboost-all-dev \
         libvtk6-dev qtbase5-dev libproj-dev libopencv-dev zlib1g-dev libjsoncpp-dev libgomp1 \
         liblog4cxx-dev 

#### Install PCL
point-cloud-donkey requires at least PCL version 1.8.0. PCL Version 1.8.1 is available in Ubuntu packages for 18.04. 

    sudo apt install libpcl-dev

If you want to use all features available in point-cloud-donkey (which is absolutely optional) you must install PCL 1.9.1 from source.
See the [official PCL instructions](http://www.pointclouds.org/documentation/tutorials/compiling_pcl_posix.php) or follow the steps below:
* Download PCL release 1.9.1 from [GitHub](https://github.com/PointCloudLibrary/pcl/releases)
* unpack the archive
```
    tar xvfj pcl-pcl-1.9.1.tar.gz
```
* execute the following commands:
``` 
    cd pcl-pcl-1.9.1 && mkdir build && cd build
    cmake -DCMAKE_BUILD_TYPE=Release ..
    make -j4
    sudo make -j4 install
```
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
