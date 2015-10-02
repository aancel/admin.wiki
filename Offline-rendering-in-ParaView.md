ParaView allows to use offline rendering when using mesa (see [this link](http://www.paraview.org/Wiki/ParaView/ParaView_And_Mesa_3D)).

To do so, first build mesa:
```
# Download mesa from: ftp://ftp.freedesktop.org/pub/mesa/ (as of today 11.0.2)
# Extract
# Configure with:
autoreconf -fi
./configure \
    CXXFLAGS="-O2 -g -DDEFAULT_SOFTWARE_DEPTH_BITS=31" \
    CFLAGS="-O2 -g -DDEFAULT_SOFTWARE_DEPTH_BITS=31" \
    --disable-xvmc \
    --disable-glx \
    --disable-dri \
    --with-dri-drivers="" \
    --with-gallium-drivers="swrast" \
    --enable-texture-float \
    --disable-shared-glapi \
    --disable-egl \
    --with-egl-platforms="" \
    --enable-gallium-osmesa \
    --enable-gallium-llvm=yes \
    --with-llvm-shared-libs \
    --enable-shared-glapi \
    --prefix=/data/software/install/mesa/11.0.2/gcc-4.9.0

make -j 32 install
```

Then build ParaView: