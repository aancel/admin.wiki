Install ocl-icd:
```
module load tools/AMD-APP-SDK/3.0
CFLAGS="-I$AMDAPPSDKROOT/include" CPPFLAGS="-I$AMDAPPSDKROOT/include" ./configure --prefix=/data/software/install/StarPU/1.1.5
```

Install StarPU:
```
module load tools/AMD-APP-SDK/3.0
export SOCL_OCL_LIB_OPENCL=$AMDAPPSDKROOT/lib/x86_64/libOpenCL.so
./configure --enable-socl --with-opencl-dir=$AMDAPPSDKROOT --prefix=/data/software/install/StarPU/1.1.5
```

To use the libraries with OpenCL:
```
module load tools/AMD-APP-SDK/3.0
module load libs/StarPU/1.1.5
```