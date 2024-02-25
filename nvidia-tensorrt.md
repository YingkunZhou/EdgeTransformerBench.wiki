
# [Torch-TensorRT 1.4](https://github.com/pytorch/TensorRT/tree/release/1.4)

[Installation — Torch-TensorRT documentation (pytorch.org)](https://pytorch.org/TensorRT/getting_started/installation.html)

github的repo和pytorch的网页都有编译命令，选了一个靠谱的就行，主要是修改WORKSPACE的内容。


# onnxruntime

```bash
export CC=/usr/bin/gcc
export CXX=/usr/bin/g++
./build.sh --config Release --build_shared_lib --parallel --skip_tests --use_cuda --cuda_home /usr/local/cuda --cudnn_home /usr/local/cuda --use_tensorrt --tensorrt_home /usr/local/cuda --cmake_extra_defines onnxruntime_DISABLE_FLOAT8_TYPES=ON
```