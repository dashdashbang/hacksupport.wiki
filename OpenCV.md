# Compiling OpenCV 3.1.0 with extra modules

I did this in order to use SIFT/SURF in combination with OpenCV 3.

* Run `mkdir ~/opencv`.
* Run `cd ~/opencv`.
* Download [OpenCV 3.1.0 sources](https://github.com/Itseez/opencv/archive/3.1.0.zip).
* Download [extra modules 3.1.0](https://github.com/opencv/opencv_contrib/releases/tag/3.1.0).
* Extract both archives to `~/opencv`.
* Run `mkdir ~/opencv/build`.
* Run `cd ~/opencv/build`.
* Run the following CMake command. It excludes all extra modules [listed here](http://docs.opencv.org/3.1.0/), except _xfeatures2d_. To save disk space, you may be able to exclude some of the main modules as well. This command also includes the following options: `-Wno-dev -D WITH_IPP=OFF -D WITH_CUDA=OFF`.

```
cmake -DOPENCV_EXTRA_MODULES_PATH=../opencv_contrib-3.1.0/modules -Wno-dev -D WITH_IPP=OFF -D WITH_CUDA=OFF -D BUILD_opencv_aruco=OFF -D BUILD_opencv_bgsegm=OFF -D BUILD_opencv_bioinspired=OFF -D BUILD_opencv_ccalib=OFF -D BUILD_opencv_cvv=OFF -D BUILD_opencv_datasets=OFF -D BUILD_opencv_dnn=OFF -D BUILD_opencv_dpm=OFF -D BUILD_opencv_face=OFF -D BUILD_opencv_fuzzy=OFF -D BUILD_opencv_hdf=OFF -D BUILD_opencv_line_descriptor=OFF -D BUILD_opencv_matlab=OFF -D BUILD_opencv_optflow=OFF -D BUILD_opencv_plot=OFF -D BUILD_opencv_reg=OFF -D BUILD_opencv_rgbd=OFF -D BUILD_opencv_sfm=OFF -D BUILD_opencv_stereo=OFF -D BUILD_opencv_structured_light=OFF -D BUILD_opencv_surface_matching=OFF -D BUILD_opencv_text=OFF -D BUILD_opencv_tracking=OFF -D BUILD_opencv_ximgproc=OFF -D BUILD_opencv_xobjdetect=OFF -D BUILD_opencv_xphoto=OFF ../opencv-3.1.0
```

## On an x86 machine

Below commands were tested on a PC with Intel graphics (HD 4400). Building the opencv_python2 module causes errors, but it the build seems to work anyway. I did not perform the command `sudo make install` though, and I am not 100% sure that the build is actually being used now.

```

cmake -DOPENCV_EXTRA_MODULES_PATH=../opencv_contrib-master/modules -D WITH_CUDA=OFF -D BUILD_opencv_aruco=OFF ../opencv-3.1.0/

make -j7

sudo make install

```

## On an NVidia Jetson TK1

```

cmake -DOPENCV_EXTRA_MODULES_PATH=../opencv_contrib-master/modules -D CUDA_ARCH_BIN=3.2 -D CUDA_ARCH_PTX=3.2 ../opencv-3.0.0/

make -j3

sudo make install

```

## To use the installation from your C++ program

```

export OpenCV_DIR=/home/ddb/opencv/build

```

Add the equivalent of this to your .bashrc.

## To use Python bindings

```

export PYTHONPATH=$PYTHONPATH:~/opencv3_with_extra_modules/build/lib

```

Add the equivalent of this to your .bashrc or to the Python code itself.
