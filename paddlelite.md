# paddlelite repo

TODO:
- try to use arm82
- int8 量化？fp16?
- openmp vs thread pool

```bash
git clone --depth=1 https://github.com/PaddlePaddle/Paddle-Lite.git
# e241420f813bd91f5164f0d9ee0bc44166c0a172
```

# [how to build](https://qengineering.eu/install-paddle-lite-on-raspberry-pi-4.html)

```bash
# use conda gcc
export CC=$HOME/miniforge3/bin/gcc
export CXX=$HOME/miniforge3/bin/g++
./lite/tools/build_linux.sh \                                                                                    
 --arch=armv8 \
 --with_extra=ON \
 --toolchain=gcc
```

```bash
export PDLITE_INC=$HOME/work/Paddle-Lite/build.lite.linux.armv8.gcc/inference_lite_lib.armlinux.armv8/cxx/include
export PDLITE_LIB=$HOME/work/Paddle-Lite/build.lite.linux.armv8.gcc/inference_lite_lib.armlinux.armv8/cxx/lib
g++ -O3 -o pdlite_perf pdlite_perf.cpp utils.cpp  -std=c++17 -I$PDLITE_INC  -L$PDLITE_LIB -lpaddle_light_api_shared `pkg-config --cflags --libs opencv4`
LD_LIBRARY_PATH=$PDLITE_LIB ./pdlite_perf --only-test=efficientformerv2_s0 #2>/dev/null
```

## [cross build for android](https://www.paddlepaddle.org.cn/lite/v2.12/source_compile/linux_x86_compile_android.html)

- https://www.paddlepaddle.org.cn/lite/v2.12/demo_guides/opencl.html
- 详见[ ./lite/demo/cxx/mobile_light/mobilenetv1_light_api.cc ](https://github.com/PaddlePaddle/Paddle-Lite/blob/release/v2.12/lite/demo/cxx/mobile_light/mobilenetv1_light_api.cc)。

- 部署时需考虑不支持 OpenCL 的情况，可预先使用 API bool ::IsOpenCLBackendValid() 判断，对于不支持的情况加载 CPU 模型
- 对性能不满足需求的场景，可以考虑使用调优 API config.set_opencl_tune(CL_TUNE_NORMAL)，首次会有一定的初始化耗时
- 对精度要求较高的场景，可以考虑通过 API config.set_opencl_precision(CL_PRECISION_FP32) 强制使用 FP32 精度
- 对首次加载耗时慢的问题，可以考虑使用 API config.set_opencl_binary_path_name(bin_path, bin_name)，提高首次推理时

```bash
./lite/tools/build_android.sh --with_extra=ON --with_opencl=ON --toolchain=clang
```

## [how to convert model](https://www.paddlepaddle.org.cn/documentation/docs/zh/develop/guides/model_convert/convert_with_x2paddle_cn.html)

- efficientformerv2 ✅
- SwiftFormer ❌runtime error!
```log
[F  9/ 4  0: 3:25. 51 ...e-Lite/lite/kernels/host/cast_compute.cc:164 Run] other has not been implemented transform with dtype3 X, dtype0 Out
```
- EMO ❌conversion error!
```bash
# the same as tf_efficientnetv2
Exception: The padding value is wrong!
Exception: convert failed node:_stage3_1_Pad_output_0, op_type is Pad
```
- edgenext ✅
- mobilevitv2 ❌conversion error!
```log
[F  9/ 3  1:42:33.691 ...rk/work/Paddle-Lite/lite/core/op_lite.cc:176 AttachOutput] Check failed: is_dispensable || is_have_output:
FatalError: `Process abort signal` is detected by the operating system.
  [TimeInfo: *** Aborted at 1693676553 (unix time) try "date -d @1693676553" if you are using GNU date ***]
  [SignalInfo: *** SIGABRT (@0x3e800001a20) received by PID 6688 (TID 0x7fd501eaf740) from PID 6688 ***]
```
- mobilevit ❌runtime error!
```log
[F  9/ 4  0:23:55.496 ...p/Paddle-Lite/lite/operators/slice_op.cc:47 InferShapeImpl] Check failed: (param_.axes[i] < in_dims.size()): -1!<3 The index of dimension in axes must be less than the size of input shape.
```
- LeViT ✅
  - use fuse option
  - by adding HardSwish in x2paddle
```python
#/home/albert/miniforge3/envs/py3.8/lib/python3.8/site-packages/x2paddle/op_mapper/onnx2paddle/opset_legacy.py:179
            'HardSwish': ['paddle.nn.Hardswish'],
```

### pytorch -> onnx -> pdlite ❓

use a x86-64 machine to convert the model, in order to avoid building paddlepaddle...
- [x2paddle](https://pypi.org/project/x2paddle/#description): `pip install x2paddle`
- [paddlepaddle](https://pypi.org/project/paddlepaddle/#description): `pip install paddlepaddle`
  - https://github.com/PaddlePaddle/X2Paddle
- paddlelite (attention: 必须和运行的库的版本一致！，不然edgenext模型跑不过)
```bash
conda install patchelf
git clone --depth=1 https://github.com/PaddlePaddle/Paddle-Lite.git
# conda gcc/g++ 12.3.0 doesn't work!
export CC=/usr/bin/gcc
export CXX=/usr/bin/g++ 
export CXXFLAGS="-Wno-error=array-bounds -Wno-error=pessimizing-move"
# $HOME/miniforge3/envs/py3.8/lib/python3.8/site-packages/setuptools/_vendor/packaging/version.py:196
# version = '0.0+e241420'
cd Paddle-Lite
./lite/tools/build_linux.sh --arch=x86 --with_python=ON --with_extra=ON
# cd build*
# make publish_inference
```


### pytorch -> pdlite ❌

