(Rough notes ahead)

If you are using the old system drivers (352)
Compile libglvnd (https://github.com/NVIDIA/libglvnd) 
- integrated since driver 355
- install xserver-xorg-dev: sudo apt-get install xserver-xorg-dev-lts-trusty
- ./autogen.sh && ./configure --prefix=<install_dir> && make && make install


Download & install recent drivers:
https://help.ubuntu.com/community/NvidiaManual

Tested with: 358.16

Get and install the EGL includes: (from https://www.khronos.org/registry/egl/)
```
# In <egl_install_dir>/include/EGL, put:
wget https://www.khronos.org/registry/egl/api/EGL/egl.h
wget https://www.khronos.org/registry/egl/api/EGL/eglext.h
wget https://www.khronos.org/registry/egl/api/EGL/eglplatform.h
# In <egl_install_dir>/include/KHR, put:
wget https://www.khronos.org/registry/egl/api/KHR/khrplatform.h
```