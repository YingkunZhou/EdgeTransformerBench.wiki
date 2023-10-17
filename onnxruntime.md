# how to get onnxruntime

```bash
git clone https://github.com/microsoft/onnxruntime.git --depth=1
cd onnxruntime
git submodule update --init --recursive
```


# [Build ONNX Runtime for inferencing](https://onnxruntime.ai/docs/build/inferencing.html)

need to modify some cmake link config
```diff
diff --git a/cmake/onnxruntime.cmake b/cmake/onnxruntime.cmake
index 59ebf8e..8c3dcd8 100644
--- a/cmake/onnxruntime.cmake
+++ b/cmake/onnxruntime.cmake
@@ -240,6 +240,7 @@ endif()
 target_link_libraries(onnxruntime PRIVATE
     ${onnxruntime_INTERNAL_LIBRARIES}
     ${onnxruntime_EXTERNAL_LIBRARIES}
+    -liconv
 )
 
 set_property(TARGET onnxruntime APPEND_STRING PROPERTY LINK_FLAGS ${ONNXRUNTIME_SO_LINK_FLAG} ${onnxruntime_DELAYLOAD_FLAGS})
diff --git a/cmake/onnxruntime_unittests.cmake b/cmake/onnxruntime_unittests.cmake
index ec83eb2..9ed6ba6 100644
--- a/cmake/onnxruntime_unittests.cmake
+++ b/cmake/onnxruntime_unittests.cmake
@@ -829,6 +829,7 @@ AddTest(
   LIBS
     onnx_test_runner_common ${onnxruntime_test_providers_libs} ${onnxruntime_test_common_libs}
     onnx_test_data_proto
+    -liconv
   DEPENDS ${all_dependencies}
   TEST_ARGS ${test_all_args}
 )
@@ -1050,7 +1051,7 @@ if (CMAKE_SYSTEM_NAME STREQUAL "Emscripten")
   endif()
 endif()
 
-target_link_libraries(onnx_test_runner PRIVATE onnx_test_runner_common ${GETOPT_LIB_WIDE} ${onnx_test_libs} nlohmann_json::nlohmann_json)
+target_link_libraries(onnx_test_runner PRIVATE onnx_test_runner_common ${GETOPT_LIB_WIDE} ${onnx_test_libs} nlohmann_json::nlohmann_json -liconv)
 target_include_directories(onnx_test_runner PRIVATE ${ONNXRUNTIME_ROOT})
 if (onnxruntime_USE_ROCM)
   target_include_directories(onnx_test_runner PRIVATE ${CMAKE_CURRENT_BINARY_DIR}/amdgpu/onnxruntime ${CMAKE_CURRENT_BINARY_DIR}/amdgpu/orttraining)
@@ -1210,7 +1211,7 @@ if (NOT onnxruntime_ENABLE_TRAINING_TORCH_INTEROP)
     if (CMAKE_SYSTEM_NAME STREQUAL "Android")
       list(APPEND onnxruntime_perf_test_libs ${android_shared_libs})
     endif()
-    target_link_libraries(onnxruntime_perf_test PRIVATE ${onnxruntime_perf_test_libs} Threads::Threads)
+    target_link_libraries(onnxruntime_perf_test PRIVATE ${onnxruntime_perf_test_libs} Threads::Threads -liconv)
     if(WIN32)
       target_link_libraries(onnxruntime_perf_test PRIVATE debug dbghelp advapi32)
     endif()
```

well, I prefer to use clang to build

```bash
export CC=clang
export CXX=clang++
export CPLUS_INCLUDE_PATH=$HOME/miniforge3/include # for zlib.h header file
export LIBRARY_PATH=$HOME/miniforge3/lib # for libiconv.so
# simple build for cpu without python
./build.sh --config RelWithDebInfo --build_shared_lib --parallel --compile_no_warning_as_error --skip_submodule_sync --skip_tests
# DESTDIR=../install make install -j32 # to get include dir
```

## [cross build for android](https://onnxruntime.ai/docs/build/android.html)

```bash
./build.sh --android --android_sdk_path ../android-sdk --android_ndk_path $ANDROID_NDK --android_abi arm64-v8a --android_api 30 --use_nnapi  --config RelWithDebInfo --build_shared_lib --parallel --compile_no_warning_as_error --skip_submodule_sync --skip_tests
```

### [with nnapi](https://onnxruntime.ai/docs/build/eps.html#nnapi)

- [Build a custom ONNX Runtime package](https://onnxruntime.ai/docs/build/custom.html)
- [NNAPI Execution Provider](https://onnxruntime.ai/docs/execution-providers/NNAPI-ExecutionProvider)

> 注意：这里需要将`include/onnxruntime/core/providers/nnapi/nnapi_provider_factory.h`复制到目标的onnuxruntime include目录下

### [with qnn]()

- [Qualcomm® Innovators Development Kit - QIDK](https://github.com/quic/qidk)
- [Qualcomm AI Engine Direct SDK（1） 下载](https://zhuanlan.zhihu.com/p/641013796)
- [how to build](https://onnxruntime.ai/docs/build/eps.html#qnn)
Qualcomm AI Engine Direct SDK (Qualcomm Neural Network SDK) [Linux/Android/Windows](https://qpm.qualcomm.com/#/main/tools/details/qualcomm_ai_engine_direct)
- [QNN Execution Provider](https://onnxruntime.ai/docs/execution-providers/QNN-ExecutionProvider.html)

<img width="1319" alt="image" src="https://github.com/YingkunZhou/EdgeTransformerPerf/assets/43129850/5ca1f7cf-20fe-4515-af48-44592315b6d4">

<img width="371" alt="image" src="https://github.com/YingkunZhou/EdgeTransformerPerf/assets/43129850/dff41251-4892-42f3-b706-2b4ea53d58ee">

```bash
qpm-cli --login zhouyingkun15@mails.ucas.ac.cn
# https://developer.qualcomm.com/forum/qdn-forums/software/hexagon-dsp-sdk/toolsinstallation/70818
qpm-cli --license-activate qualcomm_ai_engine_direct
qpm-cli --extract qualcomm_ai_engine_direct
export ANDROID_NDK=$HOME/work/android-ndk-r22b
./build.sh --build_shared_lib --skip_submodule_sync --android --config Release --use_qnn --qnn_home /opt/qcom --android_sdk_path ../android-sdk --android_ndk_path $ANDROID_NDK --android_abi arm64-v8a --android_api 30 --cmake_generator Ninja --build_dir build/Android
```

> 需要 `/opt/qcom/aistack/qnn/2.14.2.230905/lib/aarch64-android/libQnnHtp.so` 和 `/opt/qcom/aistack/qnn/2.14.2.230905/lib/aarch64-android/libQnnCpu.so`

- compile command

```bash
g++ -O3 -o onnxruntime-perf-qnn onnxruntime_perf.cpp -I/data/data/com.termux/files/home/work/onnxruntime-qnn/include  -L/data/data/com.termux/files/home/work/onnxruntime-qnn/lib utils.cpp  -std=c++17 `pkg-config --cflags --libs opencv4` -lonnxruntime -DQNN -DNNAPI
```

- execute command demo

```bash
LD_LIBRARY_PATH=$HOME/work/onnxruntime-qnn/lib ./onnxruntime-perf-qnn --only-test=res --backend=q # run on qnn
LD_LIBRARY_PATH=$HOME/work/onnxruntime-qnn/lib ./onnxruntime-perf-qnn --only-test=res # run on cpu
LD_LIBRARY_PATH=$HOME/work/onnxruntime-qnn/lib ./onnxruntime-perf-qnn --only-test=res --backend=n # run on nnapi
```

另外在xiaomi MI8中，无论是qnn还是cpu，都会报非法指令错误：
` 0x0000007f7725f310  MLAS_PLATFORM::MLAS_PLATFORM()+20 mrs      x12, id_aa64isar0_el1`
`Thread 1 "onnxruntime-per" received signal SIGILL, Illegal instruction.`

不知道为什么在8gen2上，采用qnn后端，无论是`libQnnCpu.so`还是`libQnnHtp.so`都是死用CPU，一点都没有用GPU和NPU的打算？！

# precision

## reference

This tool can be used to quantize select ONNX models. Support is based on operators in the model. Please refer to https://onnxruntime.ai/docs/performance/quantization.html for usage details and https://github.com/microsoft/onnxruntime-inference-examples/tree/main/quantization for examples.

- [Quantize ONNX Models](https://onnxruntime.ai/docs/performance/model-optimizations/quantization.html)
- [quantize.py](https://github.com/microsoft/onnxruntime/blob/main/onnxruntime/python/tools/quantization/quantize.py)

### misc

- [What are Qualcomm QNN HTP/DSP Delegates?](https://ai-benchmark.net/index.php?threads/what-are-qualcomm-qnn-htp-dsp-delegates.44/)

> How do I enable the QNN delegate in Tensorflow Lite? Googling "tensorflow lite QNN delegate" yields nothing.

> QNN is a new delegate developed by Qualcomm, it is targeted at the TFLite Hexagon replacement. There obviously exists some connection between the QNN and SNPE, but we cannot say much more than that now.
