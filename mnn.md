
## opengl backend in linux

```diff
diff --git a/CMakeLists.txt b/CMakeLists.txt
index 4f9bcc4..e5dd49b 100644
--- a/CMakeLists.txt
+++ b/CMakeLists.txt
@@ -481,7 +481,7 @@ endif()
 IF(MNN_COREML)
     add_definitions(-DMNN_COREML_ENABLED=1)
     add_subdirectory(${CMAKE_CURRENT_LIST_DIR}/source/backend/coreml/)

     IF(MNN_SEP_BUILD)
       list(APPEND MNN_DEPS MNNCoreML)
     ELSE()
@@ -561,7 +561,8 @@ IF(MNN_OPENGL)
   ELSE()
     list(APPEND MNN_TARGETS MNN_GL)
     list(APPEND MNN_OBJECTS_TO_LINK $<TARGET_OBJECTS:MNN_GL>)
-    list(APPEND MNN_EXTRA_DEPENDS GLESv3)
+    list(APPEND MNN_EXTRA_DEPENDS GLEW)
+    list(APPEND MNN_EXTRA_DEPENDS GL)
     list(APPEND MNN_EXTRA_DEPENDS EGL)
   ENDIF()
 ENDIF()
diff --git a/source/backend/opengl/CMakeLists.txt b/source/backend/opengl/CMakeLists.txt
index 32d8043..054de19 100644
--- a/source/backend/opengl/CMakeLists.txt
+++ b/source/backend/opengl/CMakeLists.txt
@@ -5,7 +5,7 @@ IF(MNN_SEP_BUILD)
         set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "../../../")
     endif()
     add_library(MNN_GL SHARED ${MNN_OpenGL_SRC} "${CMAKE_CURRENT_LIST_DIR}/AllShader.cpp")
-    target_link_libraries(MNN_GL MNN GLESv3 EGL)
+    target_link_libraries(MNN_GL MNN GL GLEW EGL)
 ELSE()
     add_library(MNN_GL OBJECT ${MNN_OpenGL_SRC} "${CMAKE_CURRENT_LIST_DIR}/AllShader.cpp")
 ENDIF()
```

```bash
export LD_LIBRARY_PATH=${HOME}/miniforge3/envs/py3.8/lib:${HOME}/miniforge3/envs/py3.8/lib/aarch64-linux-gnu
cmake -D CMAKE_BUILD_TYPE=Release -D MNN_OPENGL=ON .. -D CMAKE_INSTALL_PREFIX=../install-opengl -D CMAKE_CXX_FLAGS="-L${HOME}/miniforge3/envs/py3.8/lib -L${HOME}/miniforge3/envs/py3.8/lib/aarch64-linux-gnu"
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