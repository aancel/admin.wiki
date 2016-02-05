(Rough notes ahead)

If you are using the old system drivers (352)
Compile libglvnd (https://github.com/NVIDIA/libglvnd) 
- integrated since driver 355
- install xserver-xorg-dev: sudo apt-get install xserver-xorg-dev-lts-trusty
- ./autogen.sh && ./configure --prefix=<install_dir> && make && make install


Download & install recent drivers:
https://help.ubuntu.com/community/NvidiaManual