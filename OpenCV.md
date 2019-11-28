Install
---
https://docs.opencv.org/trunk/d7/d9f/tutorial_linux_install.html \
https://www.teknotut.com/en/install-opencv-4-on-ubuntu-18-04-bionic-beaver/


My build.sh for OpenCV:
```bash
#!/usr/bin/env bash
  
cmake -D CMAKE_BUILD_TYPE=RELEASE \
        -D OPENCV_GENERATE_PKGCONFIG=YES \
        -D WITH_FFMPEG=ON \
        -D WITH_V4L=ON \
        -D WITH_OPENGL=ON \
        -D CMAKE_INSTALL_PREFIX=/usr/local \
        -D INSTALL_PYTHON_EXAMPLES=OFF \
        -D INSTALL_C_EXAMPLES=OFF \
        -D OPENCV_ENABLE_NONFREE=ON \
        -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib-4.1.0/modules \
        -D BUILD_EXAMPLES=OFF ..
```
