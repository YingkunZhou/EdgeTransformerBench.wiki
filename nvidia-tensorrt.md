
# [Torch-TensorRT 1.4](https://github.com/pytorch/TensorRT/tree/release/1.4)

[Installation — Torch-TensorRT documentation (pytorch.org)](https://pytorch.org/TensorRT/getting_started/installation.html)

github的repo和pytorch的网页都有编译命令，选了一个靠谱的就行，主要是修改WORKSPACE的内容。


# onnxruntime

```bash
export CC=/usr/bin/gcc
export CXX=/usr/bin/g++
./build.sh --config Release --build_shared_lib --parallel --skip_tests --use_cuda --cuda_home /usr/local/cuda --cudnn_home /usr/local/cuda --use_tensorrt --tensorrt_home /usr/local/cuda --cmake_extra_defines onnxruntime_DISABLE_FLOAT8_TYPES=ON
```

```bash
/media/loongson/phd19/home/zhou/graduate9/work/update/onnxruntime/onnxruntime/contrib_ops/cuda/quantization/matmul_bnb4.cu(78): error: dynamic initialization is not supported for a function-scope static __shared__ variable within a __device__/__global__ function
# 什么贵嘛
```