```bash
sudo apt install libvulkan-dev 

git clone --depth=50 https://github.com/Tencent/ncnn.git
cd ncnn
# 14b000d2b739bd0f169a9ccfeb042da06fa0a84a
git submodule update --init
mkdir build && cd build
cmake -D NCNN_SHARED_LIB=ON -D NCNN_VULKAN=ON .. -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=../install-vulkan

#export OPENCV_LIB=$HOME/miniforge3/envs/py3.8/lib
#export OPENCV_INC=$HOME/miniforge3/envs/py3.8/include/opencv4
export NCNN_LIB=$HOME/work/ncnn/install-vulkan/lib
export NCNN_INC=$HOME/work/ncnn/install-vulkan/include/ncnn

#g++ -O3 -o ncnn_perf ncnn_perf.cpp utils.cpp  -std=c++17 \
#    -I$NCNN_INC -I$OPENCV_INC -L$NCNN_LIB -L$OPENCV_LIB \
#    -lncnn -lopencv_imgproc -lopencv_imgcodecs -lopencv_core -lopencv_dnn

sudo apt -y install libopencv-dev
g++ -O3 -o ncnn_perf ncnn_perf.cpp utils.cpp  -std=c++17 -I$NCNN_INC -L$NCNN_LIB -lncnn `pkg-config --cflags --libs opencv4`
g++ -O3 -DTEST -o ncnn_perf-test ncnn_perf.cpp utils.cpp  -std=c++17 -I$NCNN_INC -L$NCNN_LIB -lncnn `pkg-config --cflags --libs opencv4`
g++ -g -DDEBUG -o ncnn_perf-debug ncnn_perf.cpp utils.cpp  -std=c++17 -I$NCNN_INC -L$NCNN_LIB -lncnn `pkg-config --cflags --libs opencv4`


export LD_LIBRARY_PATH=$OPENCV_LIB:$NCNN_LIB

./ncnn_perf [--only-test xxx] [--backend=?]
```

## 编译模型转化工具

```bash
cd tools/pnnx
# pip install torch
# remove protobuf & libprotobuf package
cmake ..
make -j32
```

整个框架是递归调用的！