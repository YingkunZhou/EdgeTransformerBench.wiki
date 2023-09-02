# [TNN repo](https://github.com/Tencent/TNN)

```bash
git clone --depth=1 https://github.com/Tencent/TNN.git
# 0afdc3b3ad1f5b3bea205ed3426ed2235481a3a7
```

# [how to build](https://qengineering.eu/install-tnn-on-raspberry-pi-4.html)

modify the CMakeLists.txt first
```diff

```

for linux:

```bash
cmake -D CMAKE_BUILD_TYPE=Release \
-D CMAKE_SYSTEM_NAME=Linux \
-D CMAKE_C_COMPILER=gcc \
-D CMAKE_CXX_COMPILER=g++ \
-D TNN_ARM_ENABLE=ON \
-D TNN_TEST_ENABLE=ON \
-D TNN_CPU_ENABLE=ON \
-D TNN_RK_NPU_ENABLE=OFF \
-D TNN_OPENMP_ENABLE=ON \
-D TNN_OPENCL_ENABLE=OFF \
-D CMAKE_SYSTEM_PROCESSOR=aarch64 \
-D TNN_BUILD_SHARED=ON .. -D TNN_CONVERTER_ENABLE=ON
```