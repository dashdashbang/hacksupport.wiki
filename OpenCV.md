# Compiling OpenCV 3.1.0 with extra modules

I did this in order to use SIFT/SURF in combination with OpenCV 3.

* Run `mkdir ~/opencv`.
* Run `cd ~/opencv`.
* Download [OpenCV 3.1.0 sources](https://github.com/Itseez/opencv/archive/3.1.0.zip).
* Download [extra modules 3.1.0](https://github.com/opencv/opencv_contrib/releases/tag/3.1.0).
* Extract both archives to `~/opencv`.
* Run `mkdir ~/opencv/build`.
* Run `cd ~/opencv/build`.
* Run the following CMake command.
    * It excludes all extra modules [listed here](http://docs.opencv.org/3.1.0/), except _xfeatures2d_. To save disk space, you can try to exclude some of the main modules listed there as well.
    * Below command also includes the following options: `-Wno-dev -D WITH_IPP=OFF -D WITH_CUDA=OFF`.
    * On an __NVidia Jetson TK1__, include: `-D CUDA_ARCH_BIN=3.2 -D CUDA_ARCH_PTX=3.2`

```
cmake -DOPENCV_EXTRA_MODULES_PATH=../opencv_contrib-3.1.0/modules -Wno-dev -D WITH_IPP=OFF -D WITH_CUDA=OFF -D BUILD_opencv_aruco=OFF -D BUILD_opencv_bgsegm=OFF -D BUILD_opencv_bioinspired=OFF -D BUILD_opencv_ccalib=OFF -D BUILD_opencv_cvv=OFF -D BUILD_opencv_datasets=OFF -D BUILD_opencv_dnn=OFF -D BUILD_opencv_dpm=OFF -D BUILD_opencv_face=OFF -D BUILD_opencv_fuzzy=OFF -D BUILD_opencv_hdf=OFF -D BUILD_opencv_line_descriptor=OFF -D BUILD_opencv_matlab=OFF -D BUILD_opencv_optflow=OFF -D BUILD_opencv_plot=OFF -D BUILD_opencv_reg=OFF -D BUILD_opencv_rgbd=OFF -D BUILD_opencv_sfm=OFF -D BUILD_opencv_stereo=OFF -D BUILD_opencv_structured_light=OFF -D BUILD_opencv_surface_matching=OFF -D BUILD_opencv_text=OFF -D BUILD_opencv_tracking=OFF -D BUILD_opencv_ximgproc=OFF -D BUILD_opencv_xobjdetect=OFF -D BUILD_opencv_xphoto=OFF ../opencv-3.1.0
```

* Run `make -j3`.
* Run `sudo make install`.
* To use the installation from your C++ program, run `export OpenCV_DIR=~/opencv/build` or add this option to your _.bashrc_.
* To use the Python bindings, run `export PYTHONPATH=$PYTHONPATH:~/opencv/build/lib` or add this option to your _.bashrc_.
* It may be necessary to deactivate the path to your previous OpenCV installation. I used `sudo apt-get remove python-opencv` to uninstall it completely.
* Here is a minimal Python example, to see if your installation worked.

``` python
import cv2
help(cv2.xfeatures2d)
```
