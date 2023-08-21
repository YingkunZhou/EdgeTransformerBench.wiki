```bash
git clone --depth=10 https://github.com/alibaba/MNN.git
git checkout d8266f9697650d4a90cccea337c2ae3ee070c373
```

## opengl backend in linux

```diff
diff --git a/source/backend/opengl/CMakeLists.txt b/source/backend/opengl/CMakeLists.txt
index 32d8043..cb45e75 100644
--- a/source/backend/opengl/CMakeLists.txt
+++ b/source/backend/opengl/CMakeLists.txt
@@ -5,7 +5,7 @@ IF(MNN_SEP_BUILD)
         set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "../../../")
     endif()
     add_library(MNN_GL SHARED ${MNN_OpenGL_SRC} "${CMAKE_CURRENT_LIST_DIR}/AllShader.cpp")
-    target_link_libraries(MNN_GL MNN GLESv3 EGL)
+    target_link_libraries(MNN_GL MNN GLESv3 GLEW EGL)
 ELSE()
     add_library(MNN_GL OBJECT ${MNN_OpenGL_SRC} "${CMAKE_CURRENT_LIST_DIR}/AllShader.cpp")
 ENDIF()
```

```bash
export CPLUS_INCLUDE_PATH=$HOME/miniforge3/envs/py3.8/include
export LD_LIBRARY_PATH=${HOME}/miniforge3/envs/py3.8/lib:${HOME}/miniforge3/envs/py3.8/lib/aarch64-linux-gnu
export LIBRARY_PATH=$LD_LIBRARY_PATH
cmake -D CMAKE_BUILD_TYPE=Release -D MNN_OPENGL=ON .. -D CMAKE_INSTALL_PREFIX=../install-opengl
make install -j10
```

---

```bash
export OPENCV_LIB=$HOME/miniforge3/envs/py3.8/lib
export OPENCV_INC=$HOME/miniforge3/envs/py3.8/include/opencv4
export MNN_LIB=$HOME/work/MNN/install-opengl/lib
export MNN_INC=$HOME/work/MNN/install-opengl/include

g++ -O3 -o mnn_perf mnn_perf.cpp utils.cpp  -std=c++17 \
    -I$MNN_INC -I$OPENCV_INC -L$MNN_LIB -L$OPENCV_LIB \
    -lMNN_GL -lMNN -lopencv_imgproc -lopencv_imgcodecs -lopencv_core -lopencv_dnn

export LD_LIBRARY_PATH=$OPENCV_LIB:$MNN_LIB
```

seems cannot run!!

```bash
$ ./mnn_perf --only-test res --backend g
Creating MNN Interpreter: resnet50
The device support i8sdot:1, support fp16:1, support i8mm: 0
eglChooseConfig error !!! 
mContext error !!! 
terminate called after throwing an instance of 'std::logic_error'
  what():  basic_string: construction from null is not valid
[1]    174026 abort      ./mnn_perf --only-test res --backend g
```

- [如何评价阿里开源的移动端深度学习推理框架mnn？](https://www.zhihu.com/question/323117048/answer/692155927)
