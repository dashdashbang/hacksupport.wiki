# Compiling OpenCV 3.1 with extra modules

There are many ways to install OpenCV. This one is not necessarily the easiest one for your purpose.

From within one and the same empty folder, perform the steps below.

Download and extract OpenCV sources, [from here](https://github.com/Itseez/opencv/archive/3.1.0.zip) at time of writing.

Download and extract [extra modules](https://github.com/itseez/opencv_contrib).

```

$> mkdir build

$> cd build

```

If you want to save diskspace (this can be quite a beefy install), you can exclude specific OpenCV modules.

## On an x86 machine

Below commands were tested on a PC with Intel graphics (HD 4400). Building the opencv_python2 module causes errors, but it the build seems to work anyway. I did not perform the command `sudo make install` though, and I am not 100% sure that the build is actually being used now.

```

$> cmake -DOPENCV_EXTRA_MODULES_PATH=../opencv_contrib-master/modules -D WITH_CUDA=OFF -D BUILD_opencv_aruco=OFF ../opencv-3.1.0/

$> make -j7

$> sudo make install

```

## On an NVidia Jetson TK1

```

$> cmake -DOPENCV_EXTRA_MODULES_PATH=../opencv_contrib-master/modules -D CUDA_ARCH_BIN=3.2 -D CUDA_ARCH_PTX=3.2 ../opencv-3.0.0/

$> make -j3

$> sudo make install

```

## To use the installation from your C++ program

```

export OpenCV_DIR=/home/ddb/opencv/build

```

Add the equivalent of this to your .bashrc.

## To use Python bindings

```

$> export PYTHONPATH=$PYTHONPATH:~/opencv3_with_extra_modules/build/lib

```

Add the equivalent of this to your .bashrc or to the Python code itself.
