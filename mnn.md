
```bash
export OPENCV_LIB=$HOME/miniforge3/envs/py3.8/lib
export OPENCV_INC=$HOME/miniforge3/envs/py3.8/include/opencv4
export MNN_LIB=$HOME/work/MNN/install-opencl/lib
export MNN_INC=$HOME/work/MNN/install-opencl/include

g++ -O3 -o mnn_perf mnn_perf.cpp utils.cpp  -std=c++17 \
    -I$MNN_INC -I$OPENCV_INC -L$MNN_LIB -L$OPENCV_LIB \  
    -lMNN_GL -lMNN -lopencv_imgproc -lopencv_imgcodecs -lopencv_core -lopencv_dnn

export LD_LIBRARY_PATH=$OPENCV_LIB:$MNN_LIB
```