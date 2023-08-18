```bash
git clone --depth=50 https://github.com/Tencent/ncnn.git
git checkout 07b840087b57a671a1b0f6f7814e05be8a8d71ef 
git submodule update --init
mkdir build && cd build
cmake -D NCNN_SHARED_LIB=ON -D NCNN_VULKAN=ON .. -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=../install-vul
kan

export OPENCV_LIB=$HOME/miniforge3/envs/py3.8/lib                                              
export OPENCV_INC=$HOME/miniforge3/envs/py3.8/include/opencv4
export NCNN_LIB=$HOME/work/ncnn/install-vulkan/lib
export NCNN_INC=$HOME/work/ncnn/install-vulkan/include/ncnn          

g++ -O3 -o ncnn_perf ncnn_perf.cpp utils.cpp  -std=c++17 \
    -I$NCNN_INC -I$OPENCV_INC -L$NCNN_LIB -L$OPENCV_LIB \
    -lncnn -lopencv_imgproc -lopencv_imgcodecs -lopencv_core -lopencv_dnn

export LD_LIBRARY_PATH=$OPENCV_LIB:$NCNN_LIB

./ncnn_perf [--only-test xxx] [--backend=?]
```