# Compiling OpenCV 3.1 with extra modules

There are many ways to install OpenCV. This one is not necessarily the easiest one for your purpose.

Using one and the same folder as working directory, perform the steps below.

Download and extract OpenCV sources, [from here](https://github.com/Itseez/opencv/archive/3.1.0.zip) at time of writing.

Download and extract [extra modules](https://github.com/itseez/opencv_contrib)

```

$> mkdir build

$> cd build

```

If you want to save diskspace (this is quite a beefy install), you can exclude specific OpenCV modules (not included in this guide).

## On an x86 machine

```

$> cmake -DOPENCV_EXTRA_MODULES_PATH=../opencv_contrib-master/modules ../opencv-3.0.0/

$> make -j3

$> sudo make install

```

## On an NVidia Jetson TK1

```

$> cmake -DOPENCV_EXTRA_MODULES_PATH=../opencv_contrib-master/modules -D CUDA_ARCH_BIN=3.2 -D CUDA_ARCH_PTX=3.2 ../opencv-3.0.0/

$> make -j3

$> sudo make install

```

## To use Python bindings

```

$> export PYTHONPATH=$PYTHONPATH:~/opencv3_with_extra_modules/build/lib

```

Add the PYTHONPATH addition above to your .bashrc or the Python code itself
