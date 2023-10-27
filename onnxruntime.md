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

- Operator-oriented (QOperator). All the quantized operators have their own ONNX definitions, like QLinearConv, MatMulInteger and etc.
- 面向张量（QDQ;量化和去量化）。这种格式在原始算子之间插入去量化线性（量化线性（张量）），以模拟量化和去量化过程。在静态量化中，QuantizeLinear 和 DeQuantizeLinear 运算符也带有量化参数。在动态量化中，插入了计算量化参数函数原型以动态计算量化参数。通过以下方式生成的模型采用 QDQ 格式
  - Models quantized by quantize_static or quantize_dynamic API, explained below, with `quant_format=QuantFormat.QDQ`.
  - 从PyTorch导出的量化感知训练（QAT）模型。？？？（对于后两种情况，无需使用量化工具量化模型。ONNX 运行时可以直接将它们作为量化模型运行。）

> 模型优化执行某些算子融合，使量化工具的工作更容易。例如，在优化过程中，可以将卷积运算符后跟 BatchNormalization 融合为一个，可以非常有效地量化。

预处理API在Python模块 `onnxruntime.quantization.shape_inference` 、函数 `quant_pre_process()` 中。请参阅 `shape_inference.py` 。若要了解可用于预处理的其他选项和更精细的控件，请运行以下命令：
```bash
python -m onnxruntime.quantization.shape_inference --help
```

> 量化模型有两种方法：动态和静态。

- 动态量化动态计算激活的量化参数（刻度和零点）。这些计算增加了推理的成本，而与静态计算相比，通常可以实现更高的准确性。
> 用于动态量化的Python API在模块 `onnxruntime.quantization.quantize` ，函数 `quantize_dynamic()` 中

- 静态量化方法首先使用一组称为校准数据的输入运行模型。在这些运行期间，我们计算每次激活的量化参数。这些量化参数作为常量写入量化模型，并用于所有输入。我们的量化工具支持三种校准方法：最小最大值、熵和百分位数。详情请参阅 `calibrate.py` 。

动态量化和静态量化之间的主要区别在于如何计算激活的规模和零点。对于静态量化，它们是使用校准数据集预先（离线）计算的。因此，激活在每次正向传递期间具有相同的刻度和零点。对于动态量化，它们是动态计算的（在线），并且特定于每个正向传递。因此，它们更准确，但引入了额外的计算开销。

> **通常，建议对 RNN 和基于变压器的模型使用动态量化，对 CNN 模型使用静态量化。**

[NOT_IMPLEMENTED : Could not find an implementation for ConvInteger(10) node with name 'Conv_0_quant'](https://github.com/microsoft/onnxruntime/issues/15888)

但是天有不测风云，onnxruntime的dynamic的量化是专门为transeformer设计的！！！conv跑不通！！！

> 如果训练后量化方法都无法达到准确性目标，则可以尝试使用量化感知训练 （QAT） 重新训练模型。ONNX 运行时目前不提供重新训练，但可以使用原始框架重新训练模型，并将其转换回 ONNX。

量化值的宽度为 8 位，可以是有符号 （int8） 或无符号 （uint8）。我们可以分别选择激活的符号性和权重，因此数据格式可以是（激活：uint8，权重：uint8），（激活：uint8，权重：int8）等。让我们使用 U8U8 作为 （激活： uint8， weights： uint8）， U8S8 for （激活： uint8， weights： int8） 的简写，以及类似 S8U8 和 S8S8 用于其余两种格式。

> CPU 上的 ONNX 运行时量化可以运行 U8U8、U8S8 和 S8S8。带 QDQ 的 S8S8 是默认设置，可在性能和准确性之间取得平衡。它应该是首选。只有在精度下降很多的情况下，您才能尝试U8U8。请注意，带有 QOperator 的 S8S8 在 x86-64 CPU 上会很慢，一般应避免使用。GPU 上的 ONNX 运行时量化仅支持 S8S8。

### Transformer-based models

There are specific optimizations for transformer-based models, such as QAttention for quantization of attention layers. In order to leverage these optimizations, you need to optimize your models using the [Transformer Model Optimization Tool](https://github.com/microsoft/onnxruntime/tree/main/onnxruntime/python/tools/transformers) before quantizing the model.

This [notebook](https://github.com/microsoft/onnxruntime-inference-examples/tree/main/quantization/notebooks/bert) demonstrates the process.

### misc

- [What are Qualcomm QNN HTP/DSP Delegates?](https://ai-benchmark.net/index.php?threads/what-are-qualcomm-qnn-htp-dsp-delegates.44/)

> How do I enable the QNN delegate in Tensorflow Lite? Googling "tensorflow lite QNN delegate" yields nothing.

> QNN is a new delegate developed by Qualcomm, it is targeted at the TFLite Hexagon replacement. There obviously exists some connection between the QNN and SNPE, but we cannot say much more than that now.
